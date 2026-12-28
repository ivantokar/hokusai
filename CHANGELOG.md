# Changelog

All notable changes to this project are documented in this file.

## [Unreleased]

## [2.2.4] - 2026-12-28

A macOS build fix; it includes everything listed under 2.2.3, which was tagged but has no GitHub
Release because its macOS CI job failed. The library API and behaviour are unchanged.

### Fixed

- Building on macOS with current Homebrew failed with `'vips/vips.h' file not found`: `vips.pc` requires
  `libarchive`, which is keg-only. The installation steps now set `PKG_CONFIG_PATH` for it, and so do
  the macOS CI and release binary jobs.

## [2.2.3] - 2026-12-28

Swift Package Index metadata and wider release testing (#187). The library API and behaviour are
unchanged.

### Added

- `.spi.yml`, which links the documentation site from the Swift Package Index page.
- Release and manual CI runs also build and test on Linux with Swift 6.2 and 6.3, next to 6.0 and 6.4.

### Known limitations

- Swift Package Index shows failed builds for Hokusai: its builders do not have the libvips and Cairo
  headers. This says nothing about compatibility with a platform or a Swift version; see
  "Swift Package Index" in the README.

## [2.2.2] - 2026-11-06

Fixes for vector PDF documents and spooled uploads (#158, #159, #160).

### Fixed

- Cancelling the task that writes a `VectorDocument` stops the work with `CancellationError`, as
  documented. The drawing ran on a dispatch queue that cannot see the calling task's cancellation, so
  a cancelled `data()` could return a finished PDF and a cancelled `write(to:)` could still replace the
  destination file. A shared cancellation signal now reaches the drawing, and a file is replaced only
  if the document was finished without cancellation (#158).
- A vector document no longer holds the decoded rasters of every page while it draws. Pages are drawn
  one at a time: the images of a page are evaluated just before it is drawn and released after it, so
  memory is that of one page. In a test with 30 pages of 9 MB images the peak growth fell from about
  350 MB to about 50 MB. `VectorDocument.write(to:)` also no longer assembles the whole PDF in memory:
  Cairo writes it to a temporary file next to the destination, which replaces the destination when the
  document is complete (#159).
- Blocking file I/O no longer runs on Swift's cooperative threads. The writes of a spooled upload
  (`Hokusai(spooling:)`) and the file output of `VectorDocument.write(to:)` run on background queues
  while the calling task is suspended, so a slow disk cannot delay unrelated async work (#160).

## [2.2.1] - 2026-11-05

### Added

- Each GitHub Release carries a prebuilt macOS arm64 `hokusai` archive with its sha256, for the
  Homebrew formula.

### Fixed

- `hokusai --version` prints the release version. The CLI had no version flag, and benchmark
  results recorded the stale `2.0.0-dev`.

## [2.2.0] - 2026-11-05

New API on top of 2.1: raw pixels, large uploads, advanced filters, a vector PDF product
and a command line that matches the API. It is a minor release: everything is added next
to the existing API, and the only behaviour changes are in the deprecated command-line
commands (their defaults now match the library; see "Changed (command line)"). The
adapters (`hokusai-hummingbird`, `hokusai-vapor`) need no release: they work with 2.2.0
unchanged and can adopt `Hokusai(spooling:)` later.

### Fixed
- `edges(.scharr)` returned no edges with libvips 8.16 (the supported baseline). It is now computed from two convolutions, so it gives the same result on every libvips version; a full black-to-white step is full white.

### Added (vector PDF, #13)
- A new product, `HokusaiPDF`, for vector PDF documents: `VectorDocument` of `VectorPage`s with ordered items (background, rectangle, line, image, text). Text is laid out by Pango and written as real text, so it can be selected and searched; a typed `VectorTextStyle` sets family, size, weight, italic, colour, alignment, wrapping and line spacing, and text can be plain or Pango markup. Fills can be a colour or a linear gradient. Images are Hokusai pipelines, embedded as rasters. `data()` and `write(to:)` (atomic) produce the PDF, with document metadata.
- `Hokusai.pdf()` is unchanged and stays a raster export. Pango 1.44 or later is needed by `HokusaiPDF` only; the `Hokusai` product does not depend on it.

### Added (advanced filters, #26)
- `convolve(_:)` with a validated `ConvolutionKernel` (size, coefficient count, finite values, scale, offset), `linear(multiply:add:)`, and `recombine(_:)` with a 3×3 `ColorMatrix` (`.sepia`, `.luminance`, `.swapRedBlue` or your own).
- `dilate(radius:)` and `erode(radius:)`, morphology on each channel with a square window.
- `edges(_:)` with `EdgeDetector` (`.sobel`, `.scharr`, `.prewitt`, `.canny(sigma:)`): the strength of change in luminance, as one channel.
- Named channels: `extractChannel(_:)` with `Channel` (`.red`, `.green`, `.blue`, `.alpha`, `.luminance`) and `withAlpha(from:)`, which uses another pipeline as the alpha channel.
- Alpha is left alone by every one of them and the sample type (8 or 16 bit) is kept. Eight matching `hokusai run` steps: `convolve`, `linear`, `recombine`, `dilate`, `erode`, `edges`, `extract-channel`, `with-alpha`.

### Added (large uploads, #112)
- `Hokusai(spooling:options:memoryLimit:spoolDirectory:)` (and the `ByteBuffer` form in `HokusaiNIO`) builds a pipeline from an upload that arrives in chunks. A small upload stays in memory; one past `memoryLimit` is spooled to a private temporary file, so the encoded body never has to fit in memory. `InputLimits.maxBytes` applies while the body is read and stops the read at the chunk that crosses it. The pipeline owns the file and removes it when the last copy is released; a failed, over-limit or cancelled read removes it at once.

### Added (raw pixels, #22)
- `Hokusai(raw:width:height:format:rowStride:premultiplied:limits:)` takes pixels you already hold, and `raw(_:premultiplied:background:)` returns them as a `RawImage` that states its dimensions, `RawPixelFormat` (`gray8`, `grayAlpha8`, `rgb8`, `rgba8` and their 16-bit forms), row stride and alpha convention. Raw and encoded pipelines share every transformation. Byte count, stride and dimensions are validated, with overflow detection, before any native call; `InputLimits` apply; the bytes are copied, never borrowed.

### Added (command line, #115)
- `hokusai run`: a pipeline written the way the library writes it. An input (a path, `-`
  for standard input, or `--text` / `--markup`), steps named after the API methods in the
  order they apply, and an output (`-o <path>`, or `-o -` for standard output). The image
  is decoded once and encoded once. There is one step for every public operation
  (`auto-orient`, `resize`, `rotate`, `extract`, `extend`, `affine`, `trim`, `smart-crop`,
  `blur`, `sharpen`, `tint`, `normalize`, `clahe`, `gamma`, `median`, `threshold`,
  `modulate`, `convert-to`, `flatten`, `composite`, `draw-text`, and so on), one per
  encoder (`jpeg`, `png`, `webp`, `avif`, `heif`, `tiff`, `gif`, `pdf`) and
  `metadata-policy`. Each takes the options of its method with the method's defaults, and
  an option is only accepted by the steps that have it. The input options are the fields
  of `InputOptions` and `InputLimits`.
- `--json` on `run` (the `OutputInfo` of the write) and on `inspect` (the source metadata)
  for scripts.

### Changed (command line, #115)
- The older commands `resize`, `thumbnail`, `convert`, `rotate`, `crop` and `text` print a
  deprecation notice on standard error and will be removed in the next major version; use
  `hokusai run`.
- Their defaults match the library: `resize` fits with `cover` (it was `inside`), and
  text is the library's size and colour (24 and black; it was 48 and white).
- `convert` refuses a flag its output format has no use for (`--quality` to PNG,
  `--lossless` to JPEG, `--effort` to PDF) instead of accepting it and doing nothing.

### Fixed (colour and alpha, #121)
- A background colour on a Lab, LabS, LCh, XYZ, scRGB, HSV or Yxy image (a TIFF written
  by libvips can carry these) is converted to that colour model. It used to be copied
  band by band, so `.white` filled a Lab image with yellow or near black. White is now
  white in `extend`, `rotate`, `affine` and `resize(fit: .contain)`.
- `resize` and `sharpen` premultiply alpha, as `blur` already did, so the colour of
  fully transparent pixels no longer bleeds into the visible pixels beside them (the
  hidden colour changed a neighbouring pixel by up to 128 levels in `resize`).

### Added (verification, #121)
- The 18-operation colour-model matrix now covers Lab, LabS, XYZ, scRGB (float), CMYK
  with alpha and palette images, the alpha operations on 16-bit RGBA against 8-bit, and
  hidden-colour checks for transparent pixels. Small TIFF fixtures in each model are in
  Tests/.../Fixtures (written with the vips command line).

### Changed (file output, #134)
- `write(to:)` writes through a temporary file in the destination's directory and
  renames it over the destination when the write finished, for every format
  including PDF. A write that fails or is cancelled at any moment leaves an
  existing file exactly as it was; before, it was truncated at the first byte and
  then removed. A replaced file keeps its permissions, a symbolic link stays a link
  and its target is replaced, and a hard link to the old file is not followed.
  Devices, pipes and files in a directory that cannot take a new file are written
  in place as before.

## [2.1.0] - 2026-11-04

The fixes from the post-release audit (#111) and the changes that followed it.
It is a minor release because it adds API (`RuntimeConfiguration.maxOutputPixels`,
`ResourceKind.outputPixels`) and changes the output of `clahe` on colour images.
Nothing was published as 2.0.1: those fixes are part of this release.

### Changed (clahe, #71)
- `clahe(width:height:maxSlope:)` equalises lightness (the L band of LAB) and keeps
  the colour, instead of equalising R, G and B separately, which shifted hues.
  Greyscale images are equalised directly and alpha is unchanged. The result on
  colour images is therefore different from before.
- `clahe` accepts 16-bit images (the lightness is brought to 8 bits for libvips'
  `hist_local` and scaled back). Float images still throw `unsupported`.

### Added (shrink-on-load for WebP, #72)
- A still WebP whose pipeline starts with a `resize` (optionally after
  `autoOrient`) is now scaled by the decoder, as a JPEG already was. The same
  rules apply, the output dimensions are identical to the normal path, and the
  loaded size is never below what the resize needs. Animated WebP keeps the
  normal path. On the 5760 x 3840 fixture, resizing to 200 pixels wide took about
  65 ms instead of 89 ms (debug build, best of six).

### Added (output size limit, #120)
- `RuntimeConfiguration.maxOutputPixels` (default 2^30 pixels, `nil` for no bound)
  limits every image a pipeline creates, final or intermediate, as width x height.
  It is checked while the pipeline is lowered, before any pixel is computed, and a
  pipeline over the limit fails with `HokusaiError.resource` of the new kind
  `ResourceKind.outputPixels`. Before, `resize(width: 10_000_000)` of a 64 x 48
  image was accepted and did not finish. Sizes up to the default work as before.

### Fixed (streaming, #121)
- `ChunkQueue`'s producer state (the chunk being filled and the byte count) is
  now guarded by a lock. A libvips encoder may call its write callback from a
  different worker thread each time, ordered only by libvips' own synchronisation;
  ThreadSanitizer reported those calls as data races in the nightly job. The
  behaviour is unchanged.

### Fixed (colour, #121)
- `modulate` on a 16-bit greyscale image came out as a three-band image labelled
  greyscale, so it was written as a mislabelled 16-bit file. It is now labelled RGB16
  like any other 16-bit colour result.

### Added (verification, #121)
- Tests feed damaged files (truncated, bit-flipped, header-scribbled, padded) of
  every decoder through every `failOn` level and require a typed error in bounded
  time. Tens of thousands of mutants found no trap and no untyped error.
- Documented: with `InputOptions.failOn = .none` a damaged file is decoded with
  the missing data padded, so a few hundred bytes that claim 130 million pixels
  cost a gigabyte and tens of seconds inside the default `maxPixels`. Services
  that use `.none` should also lower `maxPixels`; the default `.warning` fails fast.
- Further tests: `write(to:)` cancelled at 30 moments for six formats (no partial
  file; an existing file may be removed once the write began, see #134); output
  sizes of resize, extend, rotate and extract against a reference for random sizes and
  fits; affine entries together, extreme rotation angles and NaN colour components;
  greyscale, grey with alpha and 16-bit grey against the equivalent RGB picture for
  17 operations; CMYK sizes and white backgrounds.

### Fixed (streaming, #111)
- `writeChunks` no longer hangs when the scheduler rejects admission. With a full
  evaluation queue the call now fails with the typed `queuedEvaluations` resource
  error, promptly and without calling the consumer. The producer's failure ended
  the stream only when the work closure ran, which is after admission.
- Cancelling after the encoder finished, while chunks the consumer had not yet
  received were still queued, now throws `CancellationError` instead of returning
  the `OutputInfo` of a partial stream. `HokusaiNIO.writeByteBuffers` inherits both.

### Changed (file output, #111)
- `write(to:)` and the CLI refuse a destination that is a file the pipeline
  reads, including a source reached through a symbolic link or a hard link and
  the file of a composite layer. The write fails with `HokusaiError.invalidOption`
  (`output URL`) before it starts and the file is not touched. Before, a decode
  that was still reading (sequential access) failed and the source was removed
  with the failed write. Write to a different file and replace the original
  afterwards.

### Fixed (invalid arguments, #111)
- `extract(x:y:width:height:)` rejects coordinates above 10,000,000 (the native
  coordinate limit already used by `extend` and `affine`) with `invalidOption`.
  `x: Int.max` used to pass validation and trap in the native conversion.
- `affine(outputArea:)` compares its position by range instead of `abs`, so
  `Int.min` is a typed `invalidOption` instead of a trap during pipeline
  construction.

### Added (benchmarks, #111)
- `hokusai benchmark run` workloads `stream-ttfb` and `stream-slow-consumer`
  deliver a full-size uncompressed PNG through `writeChunks`. Results gain
  `delivery`, `firstByteMs` and `firstByteSamplesMs` (time from submission to the
  first encoded byte), and the table a "First byte p50" column. The slow
  consumer takes 5 ms per 64 KiB chunk, so peak resident memory shows whether it
  follows the output size. Older results without the new fields still decode.

### Changed (documentation, #111)
- The README no longer says PDF is built in memory first, scopes the streaming
  memory bound to the encoded-output hand-off (TIFF excepted; decode and
  transform memory is not bounded by `chunkSize`), states that the concurrency
  defaults are provisional, describes the separate AVIF read and write probes,
  and renames "1.0 ergonomics roadmap" to "Roadmap". `Tests/README.md` describes
  the streaming, benchmark and process layers as they are.
- CI also runs on pushes to `main` and on `v*` tags, so a release is verified on
  the exact commit it names; the benchmark comparison also runs for pull
  requests to `main`.

### Fixed (capabilities, #111)
- `RuntimeCapabilities` reports AVIF and HEIF reading and writing independently.
  Before, AVIF was added to both lists only after a tiny image had been encoded
  and decoded, so a runtime with an AV1 decoder and no AV1 encoder reported no
  AVIF input, and one with an encoder and no decoder reported no AVIF output.
  Encoding is now probed by encoding and decoding by decoding a small embedded
  AVIF. `heifCompressions` lists the codecs that can be *encoded*, which is
  what `canEncode(_:)` has always meant.

### Fixed (colour, #111)
- A background colour on a CMYK image is read as RGB and converted to CMYK. It
  used to be copied band by band, so `.white` filled with full ink (near black)
  and `.red` with an unrelated dark colour in `extend`, `rotate`, `affine` and
  `resize(fit: .contain)`. White is now white. The default `.transparent`
  background has no alpha to land in on a CMYK image and now fills black, as it
  does on an RGB image; it was white only because RGBA zeros are "no ink".
- `normalize()` on a 16-bit image stretched nothing: libvips returns the 8-bit
  luminance it measures the percentiles on, and that was rescaled a second time
  by the 16-bit range, so the image looked flat and was returned unchanged.

## [2.0.0] - 2026-11-03

Hokusai 2.0 is a redesigned library. `Hokusai` is the only image type: a
pipeline is an immutable value, built synchronously and evaluated by an async
terminal.

Requirements: Swift 6.0+ (tested with 6.0 and 6.4), libvips 8.16+, Cairo 1.16+.

### Added (streaming server output, #45, #46, #47)
- `Hokusai.writeChunks(chunkSize:...)`: bounded, backpressured encoded output.
  The consumer is an async closure, so a slow client slows encoding down
  instead of growing memory.
- `HokusaiNIO`: `writeByteBuffers` over the core chunk stream, and an
  allocator-aware `byteBuffer` terminal that chooses the transfer strategy.
- The selected output format is available before evaluation, so a server can
  set `Content-Type` before the first byte is produced.

### Fixed (text stroke, #102)
- A text stroke filled the whole canvas instead of outlining the glyphs, and
  could crash inside liborc 0.4.32 (Ubuntu 22.04). The dilation mask now uses a
  "don't care" surround.

### Added (benchmark harness, #50)
- `hokusai benchmark run` replaces `benchmark pipeline`. It sweeps
  `--evaluations` x `--vips-concurrency` and starts a fresh worker process for
  every cell, so each measurement has one frozen runtime configuration.
  Concurrent requests use separate copies of the input to keep libvips'
  operation cache out of the result. Profiles `quick` and `stable`; percentiles
  the sample count cannot support are omitted.
- Versioned JSON result (schema 1): commit, Swift, OS, CPU, libvips, Cairo,
  runtime settings, cache policy, input SHA-256, raw samples, p50/p90/p95/p99,
  throughput, encoded bytes, active/queued high-water and peak RSS.
- `hokusai benchmark compare` reports per-cell deltas, flags only changes that
  exceed both a relative and an absolute threshold, and warns when the native
  stacks differ. It is advisory.
- Workloads: `thumbnail-jpeg`, `cover-webp`, `blur-webp`, `resize-png`,
  `pdf-a4`.

### Changed (CLI as a thin client, #48)
- The command code moved from the executable into a `HokusaiCommandLine`
  target that depends only on the public `Hokusai` module. It is split into
  argument words, option groups, planning (format resolution, encoder
  construction, thumbnail), presentation (reporting, error translation) and
  commands; `HokusaiCLI` is only the entry point.
- Arguments are strict: unknown `--fit`, `--kernel`, `--align` and `--crop`
  words and malformed, non-finite or out-of-range colours fail instead of
  falling back to a default or being clamped.
- Ranges (dimensions, quality, effort) are validated by Hokusai, not repeated
  in the CLI.
- Routine commands no longer call `Hokusai.initialize()`; only `info` does, as
  a fail-fast diagnostic.
- `convert` builds the typed public encoders, so TIFF, GIF and HEIF are
  available, keeps the library default for omitted flags, refuses a `--format`
  that contradicts the output extension, and applies Hokusai's default
  metadata policy unless `--strip-metadata` is given.
- `text` separates `--font` (family) from `--font-file` and refuses options
  that would be silently ignored (a stroke colour without a width, one shadow
  offset, a shadow opacity outside 0...1). `--shadow-offset-*` are integers.
- Failures are worded from `HokusaiError` cases; `--verbose` adds the native
  diagnostic. Cancellation exits with 130.
- `hokusai benchmark pipeline` measures one frozen runtime configuration per
  process; JSON output keeps its field names.

### Changed (support baseline, #49)
- Package lower bounds follow what CI tests: swift-nio 2.90, ArgumentParser 1.7.
- `RuntimeCapabilities.cairoVersion`; `hokusai info` prints it.
- CI jobs declare the capabilities their native install must provide
  (`HOKUSAI_EXPECT_CAPABILITIES`), so a missing codec fails the job instead of
  skipping tests. README documents the support matrix and the distro libvips
  reality (Debian 13 / Ubuntu 25.10 or newer, or build libvips).

### Added (runtime, #28)
- `RuntimeConfiguration.blockUntrustedOperations` (startup only, default off)
  blocks the libvips loaders marked untrusted: PDF, SVG, ImageMagick and
  OpenSlide.
- `RuntimeCapabilities.blockedInputFormats` separates formats that are
  blocked from formats that are absent; `hokusai info` prints it.
- Documented decisions: libvips cache controls are not exposed (no benchmark
  supports a typed default), and font-file loading is not a capability because
  libvips only warns when it cannot load a font file.

### Changed (API surface, #51)
- `OutputFormat` is now the `Encoder` value type with static factories
  (`.jpeg(_:)`, `.webp(_:)`, ...), and `encode(as:)` is `encode(using:)`.
  Encoder identity (`ImageFormat`) and configuration are separate, and new
  encoders can be added without breaking exhaustive switches.
- `AccessMode` and `DecodeFailureLevel` are nested as
  `InputOptions.AccessMode` and `InputOptions.DecodeFailureLevel`.
- `autoOrient()`, `flip()` and `flop()` no longer `throw`: they take no
  arguments that can be invalid.
- Option and placement value types are `Hashable`.
- `Scripts/check-api.sh <ref>` reports public API changes against a git ref
  with `swift-api-digester`, for release preparation.

### Documented (multi-page and animation, #27)
- The 2.0 contract is one page in, one page out: `InputOptions.page` selects a
  frame or page (limits apply to it alone), page count is never animation, and
  every encoder writes a single image. Animated and multi-page output is a
  documented no-go for the core, with the memory and CPU reasoning in the
  README. Page selection is now fixture-tested for GIF, animated WebP and TIFF.

### Added (content-aware transforms, #36)
- `trim(_ options: TrimOptions)` with an explicit `TrimBackground` (`.topLeft`
  by default, or `.color(_)`), `lineArt` mode and a `margin` of background to
  keep, clamped to the image. An image that is all background is left
  unchanged instead of being cropped to nothing. `trim(threshold:)` is
  unchanged and now also uses the top-left pixel as the background (libvips
  alone assumes white).
- `smartCrop(width:height:strategy:)` crops to the most interesting region at
  the current resolution (`SmartCropStrategy`: `.attention`, `.entropy`);
  sizes larger than the image are clamped. `resize(... position: .attention /
  .entropy)` shares the same step.
- All pixel analysis still happens while the pipeline is evaluated, in
  written order, never while it is built.

### Added (encoders, #23)
- Typed `heif(...)` (explicit `HEIFCompression`: HEVC or AV1), `tiff(...)` and
  still `gif(...)` encoders, with `.heic`/`.heif`/`.tif`/`.tiff`/`.gif`
  extension inference in `write(to:)`. `Encoder` gains `.heif`, `.tiff`
  and `.gif`; SVG is rejected as an output.
- Curated options with typed values and no raw native integers: JPEG
  `chromaSubsampling` and `optimizeCoding`; PNG `palette` (`PNGPalette`);
  WebP `alphaQuality`, `nearLossless`, `smartSubsample` and `preset`; AVIF
  `bitDepth` and `chromaSubsampling`; TIFF compression, predictor, tiling,
  pyramid and BigTIFF; GIF dither, effort, bit depth and interlace.
  `jpeg(options:)`, `png(options:)`, `webp(options:)`, `avif(options:)`,
  `heif(options:)` and `tiff(options:)` take the full value, so the short
  convenience signatures stay short.
- `RuntimeCapabilities` reports TIFF, GIF and HEIF output, and
  `heifCompressions` / `canEncode(_: HEIFCompression)` say which HEIF codecs
  this build can encode and decode (HEVC is often missing). An unavailable
  format or codec is `unsupported`, not a native failure.
- `RuntimeCapabilities.pngPalette` is verified by writing a palette PNG: on a
  libvips without a quantiser the option would be silently ignored, so it is
  `unsupported` instead.
- The CLI `convert` command accepts `heif`, `tiff` and `gif`.

### Fixed
- Writing a TIFF to a file failed ("bad seek"): the file target could not seek
  or read back. It now supports both, so every encoder works on both sinks.

### Changed (public API surface, #51)
- **Breaking:** `Hokusai.rgba(red:green:blue:opacity:)` is removed. Colour
  belongs to `Color`: `Color.sRGB8(red:green:blue:alpha:)` takes `UInt8`
  components, so out-of-range byte values cannot be written.
- **Breaking:** `OutputInfo.size` is `OutputInfo.byteCount`; `width` and
  `height` remain pixels.
- **Breaking:** PNG `progressive` is `interlaced` (`png(compressionLevel:interlaced:)`,
  `PNGOptions.interlaced`). JPEG keeps `progressive`.
- **Breaking:** `Hokusai.vipsVersion` and `Hokusai.version` are removed; the
  libvips version is `Hokusai.capabilities().libvipsVersion`.
- `Encoder`, the four encoder option structs and `Output` are `Equatable`.

### Removed (legacy API, #32)
- **Breaking:** `HokusaiImage`, `ImageBackend`, `ImageData`, `BackendType` and
  `VipsBackend`. `Hokusai` is the only image model; native ownership stays in
  the internal `NativeImage`, which releases its `VipsImage*` on deinit.
- **Breaking:** the `HokusaiLegacy` product and target.
- **Breaking:** `Hokusai.image(from:)`, `loadFromFile`, `loadFromBuffer`,
  `Hokusai.thumbnail(from:)`, the synchronous `toBuffer`/`toFile`/`toFormat`
  terminals, `extendedMetadata()`, and `magickVersion`.
- **Breaking:** the legacy option types `ResizeOptions`, `CropOptions`,
  `SaveOptions`, `ThumbnailOptions`, `ThumbnailCrop`, `Position`, `Kernel`,
  `FlipDirection` and `RotationAngle`. Use the typed `resize`, `extract`,
  `rotate` and encoder methods on `Hokusai`.
- The `vips_thumbnail` shims; `resize` already shrinks JPEG sources in the decoder.
- The CLI `--kernel` option now also accepts `mks2013` and `mks2021`.

### Changed (text)
- **Breaking:** text is a generated pipeline source. `Hokusai.text(_:layout:style:)`
  returns an ordinary immutable pipeline; `drawText(_:placement:layout:style:)`
  is sugar that composites it with the shared `Placement`/`Gravity` model.
  `TextOptions`, `TextGravity` and `drawText(_:x:y:options:)` are removed.
- **Breaking:** `TextContent.plain` escapes Pango markup characters, so any
  string is safe; `.markup` is the explicit opt-in.
- **Breaking:** `TextLayout` separates `.natural`, `.width(_:wrap:)` and
  `.fit(width:height:)`. Fit mode no longer passes a DPI, so libvips really
  fits the text to the box (the old wrapper always set `dpi`, which disabled it).
- **Breaking:** colours are `Color`, font files are `URL` (`TextStyle.fontFile`),
  and a path-like `font` string is rejected.
- **Breaking:** `kerning` and `antialiasing` are removed; they never did anything.
- `lineHeight` is a multiple of the font's natural line pitch. The old
  `lineSpacing` converted to the wrong unit. Added `justify` and `TextWrap`.
- Stroke is one dilation and shadow one blur, blended with a single composite.
  The old outline composited the text once per neighbouring pixel.
- Rotation reuses the geometry transform. Text opacity is applied after
  rendering, so `opacity: 0` text is transparent (Pango drew it opaque) and
  shadows follow the glyph shape.

### Changed (composition)
- **Breaking:** `CompositeLayer` takes a typed `Placement` (`.at(x:y:)`,
  `.gravity(_:offsetX:offsetY:)`, `.tile(gravity:)`); `CompositeLayer(_:x:y:)`
  stays as a shorthand for exact coordinates. `CompositeLayer(data:)` is
  removed: build the layer with `Hokusai(data:)`.
- **Breaking:** `CanvasAnchor` is now `Gravity`, shared by `extend(to:)`, PDF
  page options and layer placement.
- `BlendMode` grows from three modes to the full libvips Porter-Duff and PDF
  set (25 modes, `CaseIterable`).
- `composite(_:space:)` blends every layer with one `vips_composite` call
  instead of a `vips_composite2` chain, and no longer forces inputs to 8-bit
  RGBA: libvips normalises colour and alpha, and opacity scales the alpha band
  in the layer's own bit depth. `space: .linear` blends in linear light.
- Gravity offsets are inward padding at edges and a signed shift on a centred
  axis; coordinates beyond ±10,000,000 are rejected when the layer is added.

### Changed (effects)
- **Breaking:** `normalize()` is now photographic contrast stretching,
  `normalize(lower: 1, upper: 99)`: the luminance range between two
  percentiles is stretched to the full range, with the same linear map on every
  colour band, alpha untouched. It previously called `vips_hist_norm`, which
  normalises a histogram image and is not an image operation.
- **Breaking:** `removeAlpha()` takes no argument and drops the alpha band
  without compositing. It used to flatten onto a background; that is still
  `flatten(background:)`.
- **Breaking:** `grayscale()` is a visual effect that keeps RGB(A) and alpha.
  The single-colour-channel result is `convert(to: .grayscale)`, which also
  keeps alpha as a second band.
- `tint(_:)` preserves alpha instead of returning an opaque RGB image.
- `blur` and `sharpen` run with alpha handled correctly: blur weights colour by
  alpha so transparent pixels do not bleed. `blur` gained `precision` and
  `minAmplitude`; `sharpen(_:)` takes a `SharpenOptions` (`sigma`, `flat`,
  `jagged`, `threshold`, `maxBrightening`, `maxDarkening`).
- `ensureAlpha(opacity:)` appends constant alpha of the given opacity.
- `flatten` is a no-op without alpha and works for grey+alpha images.
- `grayscale()`, `negate()` and `removeAlpha()` no longer throw.

### Fixed
- `resize(fit: .contain)` and `extend(to:)` failed with a transform error on
  images without an alpha channel (for example JPEG) because the RGBA fill was
  passed unchanged; the fill is now converted to the image's own bands, and
  16-bit images use the 16-bit range.
- `rotate(by:)` no longer traps on very large angles.
- `.avif().data()` returned HEVC-coded HEIC bytes because the buffer encoder
  used libvips' default codec; it now produces AV1 AVIF and honours `effort`
  and `lossless`. File output no longer depends on the `.avif` suffix to pick
  AV1.

### Added
- New effects: `gamma(_:)` (runs where written, never reordered around resize),
  `negate(alpha:)`, `median(size:)`, `threshold(_:grayscale:)`,
  `modulate(brightness:saturation:hue:)` (LCH), and `clahe(width:height:maxSlope:)`
  (adaptive contrast per colour band, 8-bit).
- Shrink-on-load behind the normal `resize`. When a JPEG file or `Data` source
  starts with `resize` (optionally after `autoOrient`) and the decoded image
  would still have at least the pixels the resize needs, the decoder shrinks it
  by 2, 4 or 8 before the remaining resample. Output dimensions are computed
  from the full-resolution header, so they are exactly those of a normal decode
  and resize; pixel values agree within codec tolerance. Any other operation
  first, any other codec, an explicit `InputOptions.page`, or a source already
  built for another consumer in the same evaluation keeps the normal path. No
  API change. Measured on a 6000×4000 JPEG resized to 400×400 WebP (including
  encoding, libvips cache bypassed): 31 ms to 14 ms for a smooth 0.7 MB file,
  102 ms to 82 ms for a noise-dense 14 MB file, whose entropy decoding the
  shrink cannot skip.
- Geometry on the evaluator: `extend(top:left:bottom:right:mode:)` and
  `extend(to:anchor:mode:)` with `ExtendMode` (`.background`, `.copy`,
  `.repeat`, `.mirror`); `rotate(by:background:interpolation:)` using
  `vips_rotate` with a typed `Interpolation`; `affine(_:inputOffset:outputOffset:outputArea:edges:interpolation:)`
  with `AffineMatrix`; and the `mks2013`/`mks2021` resize kernels (libvips
  8.17+, `unsupported` on older builds). `extract` rejects negative offsets
  when the step is added.
- `Hokusai.configure(_:)` with `RuntimeConfiguration`: process-wide
  `maxConcurrentEvaluations`, `maxQueuedEvaluations`, and `vipsConcurrency`,
  frozen at first runtime use.
- `Hokusai.capabilities()` reports decodable/encodable formats, the libvips
  version, and text rendering for the linked build; `hokusai info` prints it.
- `Hokusai.runtimeStatus` reports queued/active evaluations and effective
  limits without initializing libvips.
- `HokusaiError.resource(ResourceFailure)` for configured limits, starting
  with `maxQueuedEvaluations` (kind `.queuedEvaluations`).

### Changed (output metadata)
- **Breaking:** `preserveMetadata()` and `removeMetadata()` are replaced by
  `metadataPolicy(_:)` with a typed `MetadataPolicy` (`exif`, `icc`, `xmp`,
  `iptc`, `other`, `orientation`, `density`), plus `.default`, `.preserveAll`,
  and `.removeAll`. Modern encoders pass libvips' native `keep` flags instead
  of the legacy `strip` boolean.
- **Breaking (behavior):** the default no longer removes everything. EXIF, XMP,
  IPTC, and comments are still removed, but the ICC profile, orientation, and
  density are now kept, so outputs can be slightly larger and wide-gamut images
  keep their colours. Use `.removeAll` for the old output.
- Removing EXIF while keeping orientation keeps a minimal EXIF block holding
  the orientation. Removing orientation deletes the tag without rotating
  pixels.
- CLI: `convert` without `--strip-metadata` now applies the library default
  instead of preserving everything; `--strip-metadata` means `.removeAll`.

### Changed (PDF)
- **Breaking:** `PDFPageSize` is `.image(dpi:)`, `.a4(_:)`, `.letter(_:)`,
  `.points(width:height:)`. The global `dpi` argument of `pdf(pageSize:dpi:)`
  is gone: it only ever affected `.image`, and was silently ignored for A4,
  Letter, and custom pages. `PDFOptions` gains `margins`, `anchor`,
  `background`, `maxEffectiveDPI`, and `metadata`; `pdf(...)` takes them
  directly.
- **Breaking:** `OutputInfo` has a `pdf` property (page count and first-page
  size in points). For PDF, `width` and `height` are the embedded raster pixels.
- PDF is written through Cairo's stream surface into the same sink semantics
  as the other formats: `write(to:)` no longer builds the whole document as
  `Data`, write failures are `io(.write)`, a cancelled or failed write removes
  the partial file, and cancellation throws `CancellationError`.
- The raster is converted into a single buffer (libvips to 8-bit sRGB RGBA,
  then premultiplied in place) instead of two, lowering peak memory by one
  raster. Encoded bytes are no longer copied three times.
- Cairo failures carry Cairo's own status text as the diagnostic and no longer
  go through libvips' global error log. The Cairo bridge lives in `CCairo`, not
  `CVips`.
- Transparency is kept unless a `background` is given.

### Changed (metadata)
- **Breaking:** `Hokusai.metadata()` is `async` and describes the **root source**
  only, never the transformed pipeline. Composite pipelines report their base
  source. Inspection reads the header on Hokusai's evaluation scheduler and
  honours `InputOptions` (page, limits, access).
- **Breaking:** `ImageMetadata` is reshaped. Typed `ImageOrientation` (1...8)
  replaces the raw integer, with `orientedSize`; `PixelMetadata`
  (`channels`, `hasAlpha`, `interpretation`, `sampleFormat`, `bitsPerSample`,
  `isPalette`) replaces `channels`, `hasAlpha`, `space`, and `colorSpace`;
  one `density` in DPI with `densityUnit` replaces `density` and `densityXY`;
  `PageMetadata` and `AnimationMetadata` replace `pages`, `pageHeight`, and the
  page-count-based `isAnimated`; `sourceByteSize` replaces `size`; and `iptc`,
  `isProgressive`, and `chromaSubsampling` are new.
- Fixed: `isAnimated` was true for any multi-page source (TIFF, PDF); it now
  requires frame delays. `size` read libvips' `sizeof_header`, which is not the
  source's byte size. Format detection no longer strips `load` from the loader
  name, so AVIF is no longer reported as HEIF.
- `HokusaiImage.extendedMetadata()` stays only for the legacy handle and is
  removed with it (#32).

### Fixed (output)
- `data()` ignored `progressive` for JPEG and PNG, so the same configuration
  produced a baseline JPEG in memory but a progressive one in a file (and
  likewise a non-interlaced versus an interlaced PNG). Modern output no longer
  goes through the legacy save options: each encoder has one native lowering
  that serves the memory and file sinks, so options cannot reach one and miss
  the other.

### Changed (output)
- Raster formats are encoded through libvips targets: `data()` takes the
  encoded buffer without copying it, and `write(to:)` writes straight to the
  file.
- A failed `write(to:)` for JPEG, PNG, WebP, and AVIF now reports
  `HokusaiError.io` with a write operation and the system error when the
  destination cannot be opened or written, instead of a generic `encode`
  error. The file is created on the first write, and a regular file that was
  being written is removed if the write fails.
- `OutputInfo.size` for `write(to:)` is the number of bytes written.

### Changed (planning)
- Pipelines are lowered by a small planner that keeps every written operation
  in written order. Rotations by whole turns and empty composites are skipped
  as proven identities, and within one evaluation a source or composite layer
  shared by several consumers (a logo used twice, or a layer derived from the
  base image) is opened and built once. Sources opened with `.sequential`
  access are never shared. Output is unchanged; nothing is cached between
  evaluations.

### Changed (input)
- **Breaking:** `InputOptions` is the single encoded-input policy and is now
  applied: `access` (from the former `LoadOptions`), `failOn` (now with
  `.truncated`, passed to libvips and defaulting to `.warning`), `page`
  (one page), `limits` (`maxBytes`, `maxPixels`, `maxChannels`), and
  `revalidate`. Previously every non-default value was rejected.
- **Breaking:** `LoadOptions` is removed; the legacy static loaders take
  `InputOptions`. `InputOptions.pages` and `Hokusai(path:)` are removed.
- **Breaking (behavior):** the `.warning` default is now enforced, so inputs
  with decoder warnings (for example a PNG with a bad chunk checksum) fail
  with `HokusaiError.decode`. Use `failOn: .none` to restore the old leniency.
- `HokusaiError.resource` kinds `encodedBytes`, `decodedPixels`, `channels`.
- Decoder failures that only appear while pixels are read (truncated files)
  are reported as `decode`, labelled with the source, instead of `encode`.

### Changed (errors)
- **Breaking:** `HokusaiError` is one taxonomy: `invalidInput(reason:)`,
  `invalidOption`, `unsupported(feature:reason:)`, `decode`, `transform`,
  `encode`, `io`, `resource`, `runtime`. Each boundary classifies its own
  failures; nothing is inferred from native error text.
- **Breaking:** `FailureContext.message` is split into a Hokusai-owned
  `reason` and an optional, best-effort native `diagnostic`.
- Composite layer failures are labelled with their layer, for example
  `composite layer 2 / decode input data`.
- Legacy `HokusaiImage` APIs throw the same modern cases.

### Removed
- **Breaking:** legacy `HokusaiError` cases `initializationFailed`,
  `loadFailed`, `saveFailed`, `invalidOperation`, `invalidDimensions`,
  `unsupportedFormat`, `conversionFailed`, `textRenderingFailed`,
  `vipsError`, `magickError`, `memoryAllocationFailed`, `fileNotFound`,
  `invalidImageData`, and `notSupported`.
- **Breaking:** `Hokusai.vipsConcurrency`. Set
  `RuntimeConfiguration.vipsConcurrency` via `configure(_:)` at startup.
- **Breaking (CLI):** `hokusai benchmark pipeline --concurrency-sweep`. Run one
  process per `--vips-concurrency` value instead.
- **Breaking:** `HokusaiError.cancelled`. Cancelled terminals throw Swift's
  `CancellationError`.
- **Breaking:** `Hokusai.shutdown()`. libvips is now process-scoped: it is
  initialized at most once and stays available until the process exits.
  Remove calls to `shutdown()`; the operating system reclaims native resources
  at exit.

### Changed
- **Breaking (behavior):** pipelines are lazy. `Hokusai(data:)`, `Hokusai(url:)`
  and transforms only record intent; the source is opened and the libvips
  graph built inside `data()`/`write(to:)`. Decode failures, missing files, and
  pixel-dependent errors (e.g. `extend` to a smaller canvas) are now thrown by
  the terminal (or `metadata()`). Option validation is still immediate, and
  output pixels are unchanged.
- Terminal evaluations are admitted by an asynchronous FIFO scheduler: callers
  beyond the concurrency limit wait as suspended tasks instead of blocking
  threads. Cancelling the calling task now also stops running libvips work.
- Composite layers contribute only their image transformations; a layer's
  encoder and metadata settings are ignored.
- **Breaking:** the native baseline is now libvips 8.16+ and Cairo 1.16+.
  Older libraries are rejected at compile time instead of failing on missing
  symbols. The previously documented libvips 8.9 minimum was no longer true.
- Swift 6.4 is a supported, CI-tested toolchain; the minimum stays Swift 6.0.
- `HokusaiNIO` depends on `NIOFoundationCompat` for its `Data` conversions.
- CI pins and reports the exact Swift, libvips, and Cairo versions it tests.

## [1.0.0] - 2026-08-05

### Added
- Immutable `Hokusai` pipelines with typed `Data`, file-`URL`, and optional
  SwiftNIO `ByteBuffer` inputs.
- Async `data()` and `write(to:)` terminals, typed JPEG/PNG/WebP/AVIF encoders,
  typed composition, geometry, colour, alpha, and metadata APIs.
- Cairo-backed one-page PDF output via `.pdf(pageSize:dpi:)`, including file
  extension inference and `hokusai convert --output document.pdf`.
- `HokusaiLegacy` product for intentional, temporary 0.x adapter imports.

### Changed
- **Breaking:** the recommended API is now `Hokusai(data:)` or `Hokusai(url:)`.
  Processing returns immutable values; terminal encoding and file writes are
  asynchronous. See the README's 0.x-to-1.0 migration table.
- Output metadata is removed by default; use `preserveMetadata()` only when a
  downstream consumer needs embedded metadata.

### Compatibility
- The optimised `thumbnail` CLI command continues to use the intentionally
  retained legacy thumbnail loader while its public 1.0 pipeline counterpart is
  designed. All other primary CLI transforms use the 1.0 pipeline.

## [0.3.0] - 2026-07-15

### Added
- Thumbnail API backed by `vips_thumbnail`: `Hokusai.thumbnail(from:width:options:)` for file paths and buffers, and `HokusaiImage.thumbnail(width:options:)` for already-loaded images, with `ThumbnailOptions` (height bound, `centre`/`attention`/`entropy` crop, `noRotate`) and EXIF auto-rotation by default.
- `LoadOptions` with `AccessMode` (`random`/`sequential`) exposing the libvips access-pattern hint, plus the `.sequential` preset.
- `Hokusai.vipsConcurrency` for reading/setting the libvips thread pool size.
- `hokusai thumbnail` CLI command.
- `HokusaiError.invalidDimensions` for centralized dimension validation (positive, `Int32`-safe; crop strategies require an explicit height).
- GitHub Actions CI: build, tests, release CLI build, and CLI smoke tests on macOS and Linux (Swift 6.0/6.1).
- Realistic test fixtures and an expanded suite (62 tests): geometry, crop strategies, EXIF orientation, error semantics, lifecycle, and concurrency.

### Changed
- **Breaking:** `Hokusai.image(from:)` is no longer declared `async` — it always performed synchronous libvips work; the misleading marker was removed. Replace `try await Hokusai.image(...)` with `try Hokusai.image(...)`.
- `Hokusai.initialize()` is now idempotent and thread-safe, and is called automatically by loading entry points. `Hokusai.shutdown()` is documented as a final, advanced process-teardown operation; re-initialization after shutdown throws.
- Buffer loads copy their input bytes, so a `Data` passed to Hokusai no longer needs to outlive the returned image.
- Tests migrated from XCTest to swift-testing (swift-corelibs-xctest has an unresolved RunLoop deadlock on Linux with large test targets).

### Fixed
- Use-after-free when loading from buffers: libvips does not copy `vips_image_new_from_buffer` input, but pointers only valid inside `Data.withUnsafeBytes` were passed to a lazily decoded pipeline.
- Width-only thumbnails of portrait sources returned a width smaller than requested (`vips_thumbnail` defaults an unset height to `width`).
- libvips error messages were cleared before being read, losing diagnostics and racing other threads.
- Corrected access-mode and shrink-on-load documentation (plain `resize` never shrinks on load; WebP has shrink-on-load, PNG does not) and broken README examples.

### Requirements
- libvips 8.9 or newer.
- `prompt` 1.1.2 or newer (Linux build fix) for the CLI target.

## [0.2.1] - 2026-04-21

### Added
- Added first-party `hokusai` CLI target.
- Documented CLI usage (`hokusai ...`) and Homebrew installation flow.

### Notes
- This release builds on the native-backend migration introduced in `0.2.0`.
- ImageMagick is no longer required at runtime.

## [0.2.0] - 2026-04-20

### Changed
- Removed ImageMagick as a required dependency and moved to the libvips runtime/backend.
- Updated CI and release workflows to install only libvips + pkg-config.
- Updated README installation, architecture, and platform notes to describe the native image runtime.

### Compatibility
- Preserved public API shape for legacy `magickVersion` and `HokusaiError.magickError` as deprecated compatibility shims.
- No ImageMagick runtime/backend support remains.

## [0.1.2] - Previous

- Previous release.
