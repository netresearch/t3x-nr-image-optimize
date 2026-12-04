.. SPDX-License-Identifier: GPL-3.0-or-later
.. SPDX-FileCopyrightText: Lufox Digital GmbH

..  |release| image:: https://img.shields.io/github/v/release/lufox-digital/t3x-nr-image-optimize?sort=semver
    :target: https://github.com/lufox-digital/t3x-nr-image-optimize/releases/latest
..  |license| image:: https://img.shields.io/github/license/lufox-digital/t3x-nr-image-optimize
    :target: https://github.com/lufox-digital/t3x-nr-image-optimize/blob/main/LICENSE
..  |ci| image:: https://github.com/lufox-digital/t3x-nr-image-optimize/actions/workflows/ci.yml/badge.svg
    :target: https://github.com/lufox-digital/t3x-nr-image-optimize/actions/workflows/ci.yml
..  |codecov| image:: https://codecov.io/gh/netresearch/t3x-nr-image-optimize/branch/main/graph/badge.svg
    :target: https://app.codecov.io/gh/netresearch/t3x-nr-image-optimize
..  |php| image:: https://img.shields.io/badge/PHP-8.2%20|%208.3%20|%208.4%20|%208.5%20|%208.6-blue.svg
    :target: https://www.php.net/
..  |typo3| image:: https://img.shields.io/badge/TYPO3-13.4%20|%2014-orange.svg
    :target: https://typo3.org/

|php| |typo3| |license| |ci| |codecov| |release|

================================
Image Optimization for TYPO3
================================

The ``nr_image_optimize`` extension provides image optimization
for TYPO3 on three layers:

-   **On upload.** Lossless optimization runs automatically when
    images are added to, or replaced in, a FAL storage (via
    ``optipng``, ``gifsicle``, ``jpegoptim``).
-   **On demand in the frontend.** Variants are processed lazily
    when first requested through the ``/processed/`` URL, with
    support for modern formats (WebP, AVIF), responsive
    ``srcset`` generation, and automatic format negotiation.
-   **In bulk from the CLI.** Two console commands iterate the
    FAL index to optimize or report optimization potential on
    the entire installation.

Why it is fast
==============

TYPO3 core's ``f:image`` processes every image *while the page
renders*, so a cold page cache makes the visitor wait for all of
them -- hidden sliders and below-the-fold content included -- before
the first byte of HTML arrives. This extension only emits
``/processed/...`` URLs while rendering; each variant is produced in
its own request, when a browser actually asks for it, in parallel
across PHP-FPM workers, and served as a static file from then on.

..  figure:: Documentation/Images/Benchmark/ttfb.svg
    :alt: Bar chart: time to first byte of the HTML document per scenario, TYPO3 core f:image versus nrio:sourceSet

..  figure:: Documentation/Images/Benchmark/load.svg
    :alt: Bar chart: time until the page is fully loaded per scenario, TYPO3 core f:image versus nrio:sourceSet

Measured with the benchmark that ships in ``Tests/E2E``
(24 photos of 3000×2000 px, TYPO3 14.3, medians of three visits):
first byte of HTML on a cold cache in **0.12 s instead of 8.4 s**,
complete page in **3.0 s instead of 8.4 s**, and with lazy loading
only the 7 images the viewport needed were processed instead of all
24. The "Page cache warm, variants purged" row in the load chart
looks like a regression (2.9 s for the extension against 0.8 s for
core) -- it is not: core is serving 24 cheap 404s for images whose
variants are not regenerated, while the extension actually re-encodes
them. Charts,
raw data and the remaining caveats (by default the extension encodes
three formats per image, so a fully viewed cold page costs more CPU --
13.5 s against 8.3 s; for the same single format it costs less, 6.9 s
against 9.2 s) are in the `Performance model
<https://docs.typo3.org/p/netresearch/nr-image-optimize/main/en-us/Introduction/Index.html#introduction-performance>`_
chapter; ``make benchmark`` re-measures them.

Features
========

-   **Automatic optimization on upload.** PSR-14 event listener
    compresses newly added or replaced images in place without
    re-encoding. Storages, offline drivers, and unsupported
    extensions are handled transparently.
-   **Bulk CLI commands.** ``nr:image:optimize`` walks the FAL
    index and compresses eligible images. ``nr:image:analyze``
    reports optimization potential without modifying files
    (heuristic, no binaries invoked).
-   **No image processing during page render.** Rendering only
    emits ``/processed/`` URLs; variants are created in their own
    requests when first fetched by a browser, and served as static
    files from then on.
-   **Modern format support.** Automatic WebP and AVIF
    conversion with fallback to original formats.
-   **Responsive images.** Built-in ``SourceSetViewHelper``
    for ``srcset`` and ``sizes`` generation.
-   **Render modes.** Choose between ``cover`` and ``fit``
    resize strategies.
-   **Width-based srcset.** Optional responsive ``srcset``
    with configurable width variants and ``sizes`` attribute.
-   **Fetch priority.** Native ``fetchpriority`` attribute
    support for Core Web Vitals optimization.
-   **Middleware-based processing.** Lightweight frontend
    middleware intercepts ``/processed/`` requests.
-   **Backend maintenance module.** View statistics, check
    system requirements, and clear processed images.

Requirements
============

-   PHP 8.2, 8.3, 8.4, 8.5, or 8.6.
-   TYPO3 13.4 LTS or 14.3 LTS.
-   Intervention Image library (installed via Composer
    automatically).

Optional (for on-upload and CLI optimization)
---------------------------------------------

Install one or more of the following binaries and make them
available in ``$PATH`` to enable lossless compression:

-   ``optipng`` -- for PNG files.
-   ``gifsicle`` -- for GIF files.
-   ``jpegoptim`` -- for JPEG files.

Paths can be overridden per binary via the ``OPTIPNG_BIN``,
``GIFSICLE_BIN``, and ``JPEGOPTIM_BIN`` environment variables.
A set-but-invalid override is treated as authoritative (tool
reported unavailable); there is no silent fallback to ``$PATH``.

Installation
============

Via Composer (recommended)
--------------------------

..  code-block:: bash

    composer require netresearch/nr-image-optimize

Manual installation
-------------------

1.  Download the extension from the
    `TYPO3 Extension Repository
    <https://extensions.typo3.org/extension/nr_image_optimize>`__.
2.  Upload to ``typo3conf/ext/``.
3.  Activate the extension in the Extension Manager.

Automatic optimization on upload
================================

After installation the PSR-14 event listener is active out of
the box. Whenever an image is added or replaced on an online
storage (for example via the backend file module or the
REST API) the extension:

1.  Normalizes the file extension (case-insensitive).
2.  Checks whether an optimizer binary for that extension is
    installed.
3.  Runs the tool in place via the ``ImageOptimizer`` service.
4.  Restores the storage's permission-evaluation state and
    clears its re-entrancy guard before returning.

No configuration is required. If no optimizer binary is
available the listener silently skips the file.

CLI commands
============

Bulk optimize existing images
-----------------------------

..  code-block:: bash

    # Dry-run: report what would be processed.
    vendor/bin/typo3 nr:image:optimize --dry-run

    # Optimize all eligible images in storage 1 with lossy JPEG
    # quality 85 and EXIF stripping.
    vendor/bin/typo3 nr:image:optimize \
        --storages=1 \
        --jpeg-quality=85 \
        --strip-metadata

Supported options:

``--dry-run``
    Analyze only, do not modify files.

``--storages``
    Restrict to specific storage UIDs (comma-separated or
    repeated).

``--jpeg-quality``
    Lossy JPEG quality 0--100. Omit for lossless optimization.

``--strip-metadata``
    Remove EXIF and comments when the tool supports it.

Analyze optimization potential
------------------------------

..  code-block:: bash

    vendor/bin/typo3 nr:image:analyze \
        --storages=1 \
        --max-width=2560 \
        --max-height=1440 \
        --min-size=512000

The analyzer never invokes an external tool. It estimates
savings from file size and resolution and reports how much
disk space could be recovered by running
``nr:image:optimize``.

Supported options:

``--storages``
    Restrict to specific storage UIDs.

``--max-width`` / ``--max-height``
    Target display box. Images larger than this box are
    assumed to be downscaled by ``nr:image:optimize`` and
    the estimate factors in the area reduction.

``--min-size``
    Skip files smaller than this many bytes (default
    512000). Prevents reporting on already-tiny images.

Configuration
=============

The extension works out of the box with sensible defaults.
Images accessed via the ``/processed/`` path are automatically
optimized by the frontend middleware; uploaded images are
compressed by the event listener.

The following settings, configured via Extension Configuration
(*Admin Tools > Settings > Extension Configuration >
nr_image_optimize*) or ``config/system/additional.php``, tweak
this behavior:

* ``qualityWebp`` (default ``75``) / ``qualityAvif``
  (default ``60``) -- output quality for the generated WebP/AVIF
  sidecar variants.
* ``additionalTrustedStorageSymlinks`` -- comma-separated
  directory names to trust when found as a symlink inside a
  Local FAL storage's base path (for example a relocated
  ``_processed_``).
* ``additionalTrustedRoots`` -- comma-separated absolute
  filesystem paths to add to the processor's allow-list.

See `Documentation/Configuration
<https://docs.typo3.org/p/netresearch/nr-image-optimize/main/en-us/Configuration/Index.html>`_
for details, defaults, and security notes on each setting.

ViewHelper usage
----------------

..  code-block:: html

    {namespace nr=Netresearch\NrImageOptimize\ViewHelpers}

    <nr:sourceSet path="{f:uri.image(image: image)}"
                  width="1200"
                  height="800"
                  alt="{image.properties.alternative}"
                  sizes="(max-width: 768px) 100vw, 50vw"
                  responsiveSrcset="1"
    />

Supported parameters
--------------------

``path`` (required)
    Public path to the source image (e.g. ``/fileadmin/foo.jpg``).
    Typically generated via ``f:uri.image()``.

    The ``/processed/`` pipeline handles **public files only**.
    Absolute URLs (``http://``, ``https://``, ``//``), ``data:`` URIs,
    and URLs with a query string — e.g. the tokenized eID URLs
    fal_securedownload generates for files in non-public storages —
    are passed through unchanged and rendered as a plain ``<img>``
    tag: no ``srcset``/``sizes``, no WebP/AVIF variants, but the
    URL's own access control stays intact.

``width`` / ``height``
    Base width/height in px for the rendered ``<img>``.
    Defaults to ``0`` (auto from file / preserve aspect ratio).

``set``
    Responsive set in the form
    ``{maxWidth: {width: int, height: int}}`` — emits per-breakpoint
    ``<source>`` tags wrapped in a ``<picture>``.

``alt`` / ``title``
    HTML-escaped ``alt`` and ``title`` attributes.

``class``
    CSS classes for the ``<img>`` tag. Include ``lazyload`` to
    switch to JS-based lazy loading (``data-src``/``data-srcset``).

``mode``
    Render mode: ``cover`` (default, crop/fill) or ``fit``
    (scale inside the box).

``lazyload``
    Add ``loading="lazy"`` (native lazy loading).

``responsiveSrcset``
    Enable width-based responsive ``srcset`` instead of
    density-based 2x. Default: ``false``.

``widthVariants``
    Width variants for responsive ``srcset`` (comma-separated
    string or array). Default:
    ``480, 576, 640, 768, 992, 1200, 1800``.

``sizes``
    Responsive ``sizes`` attribute. Default:
    ``auto, (min-width: 992px) 991px, 100vw``.

``fetchpriority``
    Native HTML ``fetchpriority`` attribute (``high``,
    ``low``, or ``auto``).

``skipWebP`` / ``skipAvif``
    Add ``skipWebP=1`` / ``skipAvif=1`` to every rendered URL, so the
    processor writes no WebP / AVIF sidecar for these variants.
    Default: ``false``.

``attributes``
    Extra HTML attributes merged into the rendered tag.

..  note::

    Quality and output format are not exposed as ViewHelper
    arguments; they are baked into the ``/processed/`` URL
    (``q<n>`` segment, source extension). Only the WebP/AVIF
    sidecar generation can be switched off per call
    (``skipWebP`` / ``skipAvif``). Use
    ``f:uri.image(image: image, additionalConfiguration: ...)``
    to influence the generated path if needed.

Variant URL format
==================

Processed variants are served from
``/processed/<path>.<mode-config>.<ext>?sig=<signature>``. The mode
config is a concatenation of any of ``w<n>``, ``h<n>``, ``q<n>``,
``m<n>`` (width, height, quality 1--100, mode ``0`` = cover / ``1`` =
fit). ``<ext>`` is one of ``jpg``, ``jpeg``, ``png``, ``gif``,
``webp``, ``avif``, ``bmp``, ``tif``, ``tiff``.
The processor decides at response time whether to serve the
original, the ``.webp`` sidecar, or the ``.avif`` sidecar: it serves
the first of AVIF, WebP, original that exists on disk and does not
inspect the ``Accept`` header. The ``skipWebP`` / ``skipAvif`` query
flags suppress generation of the respective sidecar. Path traversal sequences are rejected; ``w`` / ``h`` are
clamped to 1--8192 and ``q`` to 1--100.

A variant that does not exist yet is created only for a URL with a
valid ``sig`` parameter, an HMAC of the URL-decoded path keyed with
the installation's ``encryptionKey``. The ``sourceSet`` ViewHelper
signs every URL it renders; build URLs in PHP with
``SourceSetViewHelper::getResourcePath()`` or sign a path with the
``VariantUrlSigner`` service. Variants already on disk are served
without a signature. Sources in non-public FAL storages are not
processed, and only files whose content is a supported image type
are decoded.

Example: ``/processed/fileadmin/hero.w1200h800m0q85.jpg?sig=…``.

Extension points
================

Two PSR-14 events let integrators observe the on-demand
pipeline:

``ImageProcessedEvent``
    Dispatched after a new variant has been written to disk.
    Exposes source path, variant path, extension, dimensions,
    quality, mode, and whether WebP / AVIF sidecars were
    produced.

``VariantServedEvent``
    Dispatched immediately before the response body is
    streamed. Reports whether the response was served from
    disk cache (``fromCache``).

Image driver selection is handled by ``ImageManagerFactory``:
Imagick is preferred when the PHP extension is loaded, GD is
used as a fallback. The version-agnostic ``ImageReaderInterface``
hides the Intervention Image v3/v4 API difference so integrators
can rely on a stable contract.

Documentation
=============

Full documentation is available in the ``Documentation/``
directory and is rendered on
`docs.typo3.org
<https://docs.typo3.org/p/netresearch/nr-image-optimize/main/en-us/>`__.

Development and testing
=======================

..  code-block:: bash

    # Run all tests
    composer ci:test

    # Run specific tests
    composer ci:test:php:cgl      # Code style
    composer ci:test:php:lint     # PHP syntax
    composer ci:test:php:phpstan  # Static analysis
    composer ci:test:php:unit     # PHPUnit tests
    composer ci:test:php:rector   # Code quality

    # Dockerized test runner (also used by CI)
    Build/Scripts/runTests.sh -s unit -p 8.4

License
=======

GPL-3.0-or-later. See the
`LICENSE file <LICENSE>`_ for details.

Support
=======

For issues and feature requests, please use the
`GitHub issue tracker
<https://github.com/lufox-digital/t3x-nr-image-optimize/issues>`_.

Credits
=======

Developed by
`Lufox Digital GmbH <https://www.lufox.de/>`_.
