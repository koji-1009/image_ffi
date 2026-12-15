# platform_image_converter

[![pub package](https://img.shields.io/pub/v/platform_image_converter.svg)](https://pub.dev/packages/platform_image_converter) [![GitHub license](https://img.shields.io/github/license/koji-1009/platform_image_converter)](https://github.com/koji-1009/platform_image_converter/blob/main/LICENSE) [![Analyze](https://img.shields.io/github/actions/workflow/status/koji-1009/platform_image_converter/analyze.yml?branch=main&label=analyze)](https://github.com/koji-1009/platform_image_converter/actions/workflows/analyze.yml) [![Integration Test](https://img.shields.io/github/actions/workflow/status/koji-1009/platform_image_converter/integration_test.yml?branch=main&label=integration%20test)](https://github.com/koji-1009/platform_image_converter/actions/workflows/integration_test.yml)

A high-performance Flutter plugin for cross-platform image format conversion and resizing using native APIs on iOS, macOS, Android, Windows, Linux, and Web.

## Features

- 🖼️ **Format Conversion**: Convert to JPEG, PNG, WebP, HEIC, and AVIF (availability varies by platform — see [Output Formats](#output-formats)).
- 📐 **Resizing**: Fit within bounds while keeping the aspect ratio, or resize to exact dimensions.
- 🧭 **EXIF Orientation**: Camera photos come out upright on every platform by default.
- ⚡ **Native Performance**: Uses platform-native imaging APIs through FFI and JNI.

## Platform Support

| Platform | Minimum Version | API Used |
|----------|-----------------|----------|
| iOS      | 14.0            | ImageIO, Core Graphics |
| macOS    | 10.15           | ImageIO, Core Graphics |
| Android  | 7               | ImageDecoder, BitmapFactory, Bitmap, MediaCodec |
| Windows  | 10              | Windows Imaging Component (WIC) |
| Linux    | -               | GdkPixbuf |
| Web      | -               | Canvas API |

## Usage

```dart
import 'package:platform_image_converter/platform_image_converter.dart';

// Convert HEIC image to JPEG
final jpegData = await ImageConverter.convert(
  inputData: heicImageData,
  format: OutputFormat.jpeg,
  quality: 90,
);

// Convert and resize an image to fit within a width of 200, scaling height proportionally
final resizedData = await ImageConverter.convert(
  inputData: imageData,
  format: OutputFormat.png,
  resizeMode: const FitResizeMode(width: 200),
);
```

## Supported Formats

### Input Formats

- **iOS/macOS**: JPEG, PNG, HEIC, WebP, BMP, GIF, TIFF, and more
- **Android**: JPEG, PNG, WebP, GIF, BMP, HEIC (Android 9+)
- **Windows**: JPEG, PNG, GIF, BMP, TIFF, and HEIC, WebP (with the relevant OS codec)
- **Linux**: JPEG, PNG, GIF, BMP, and WebP, HEIC (with the relevant GdkPixbuf loader)
- **Web**: JPEG, PNG, WebP, GIF, BMP

### Output Formats

|           | JPEG | PNG | WebP  | HEIC  | AVIF  |
|-----------|:----:|:---:|:-----:|:-----:|:-----:|
| iOS/macOS | ✅   | ✅  | ❌    | ✅    | ⚠️ ¹ |
| Android   | ✅   | ✅  | ✅    | ❌    | ⚠️ ² |
| Windows   | ✅   | ✅  | ❌    | ⚠️ ³ | ⚠️ ⁴ |
| Linux     | ✅   | ✅  | ⚠️ ⁵ | ⚠️ ⁵ | ⚠️ ⁶ |
| Web       | ✅   | ✅  | ✅ ⁷  | ❌    | ❌    |

✅ supported · ⚠️ supported when the condition below is met · ❌ not supported

1. Requires an AVIF encoder in ImageIO.
2. Requires Android 14+ (API 34), except Android 16 before QPR2 (SDK 36.0). No alpha channel: transparent pixels become black. Output size, quality, and encoding time vary by the device's AV1 encoder.
3. Requires the HEVC/HEIF codec: built into Windows 11 22H2+, otherwise the Microsoft Store "HEVC Video Extensions".
4. Requires the Microsoft Store "HEIF Image Extension" and a Media Foundation AV1 encoder. Windows ships none (the "AV1 Video Extension" only decodes); GPU drivers for hardware with AV1 encoding can provide one.
5. Requires a *writable* GdkPixbuf loader module (e.g. `webp-pixbuf-loader`). The libheif GdkPixbuf loader only decodes, so it does not enable HEIC output.
6. Requires a writable `avif` GdkPixbuf format: a GdkPixbuf built with glycin plus a libheif AV1 encoder plugin (e.g. `libheif-plugin-aomenc`), or a loader module such as `libavif-gdk-pixbuf`.
7. Depends on browser support.

An unavailable format throws `UnsupportedFormatException`. Its `reason` is `platformUnsupported` for ❌ and `codecUnavailable` when a ⚠️ condition is not met, so catch it and fall back to another format.

## API Reference

### `ImageConverter.convert()`

```dart
static Future<Uint8List> convert({
  required Uint8List inputData,
  OutputFormat format = OutputFormat.jpeg,
  int quality = 100,
  ResizeMode resizeMode = const OriginalResizeMode(),
  ExifOrientationPolicy orientation = ExifOrientationPolicy.apply,
  bool runInIsolate = true,
}) async
```

- `inputData`: Raw image data to convert.
- `format`: Target image format (default: JPEG).
- `quality`: Compression quality 1-100 for lossy formats (default: 100).
- `resizeMode`: How to resize (default: keep the original dimensions).
  - `OriginalResizeMode()`: Keeps the original dimensions.
  - `FitResizeMode({int? width, int? height})`: Fits within the given bounds, keeping the aspect ratio. Give at least one dimension; the other is scaled proportionally. Never scales up.
  - `ExactResizeMode({required int width, required int height})`: Resizes to exact dimensions, possibly changing the aspect ratio.
- `orientation`: How to handle the source's EXIF orientation tag.
  - `ExifOrientationPolicy.apply` (default): Bakes the orientation into the output pixels. A 90°/270° rotation swaps width and height, and the resize applies to the oriented dimensions.
  - `ExifOrientationPolicy.ignore`: Encodes the decoded pixels as-is.
- `runInIsolate`: Run in a background isolate (default: `true`). Set to `false` only for very small images where isolate overhead matters.

Output is 8-bit and carries no metadata.

**Throws** (all conversion failures extend `ImageConversionException`):

- `ArgumentError`: `quality` is outside 1-100.
- `UnsupportedPlatformException`: The current platform has no conversion backend.
- `UnsupportedFormatException`: The output format is unavailable (see [Output Formats](#output-formats)).
- `ImageDecodingException`: The input cannot be decoded.
- `ImageEncodingException`: The image cannot be encoded to the target format.
- `ImageConversionException`: Other conversion errors.

## Implementation Details

How each platform backend works is described in [doc/implementation.md](https://github.com/koji-1009/platform_image_converter/blob/main/doc/implementation.md).
