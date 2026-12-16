# platform_image_converter

[![pub package](https://img.shields.io/pub/v/platform_image_converter.svg)](https://pub.dev/packages/platform_image_converter) [![GitHub license](https://img.shields.io/github/license/koji-1009/platform_image_converter)](https://github.com/koji-1009/platform_image_converter/blob/main/LICENSE) [![Analyze](https://img.shields.io/github/actions/workflow/status/koji-1009/platform_image_converter/analyze.yml?branch=main&label=analyze)](https://github.com/koji-1009/platform_image_converter/actions/workflows/analyze.yml) [![Integration Test](https://img.shields.io/github/actions/workflow/status/koji-1009/platform_image_converter/integration_test.yml?branch=main&label=integration%20test)](https://github.com/koji-1009/platform_image_converter/actions/workflows/integration_test.yml)

A Flutter plugin that converts images between formats and resizes them with each platform's native imaging API, on iOS, macOS, Android, Windows, Linux, and Web.

- **Format conversion.** JPEG, PNG, WebP, HEIC, and AVIF output, as far as the platform can encode it ([Output formats](#output-formats)).
- **Resizing.** Fit within bounds keeping the aspect ratio, or resize to exact dimensions.
- **EXIF orientation.** Camera photos come out upright on every platform by default.
- **Native performance.** Platform-native imaging APIs called through FFI and JNI, in a background isolate.

## Install

```sh
flutter pub add platform_image_converter
```

| Platform | Minimum version | API used |
|----------|-----------------|----------|
| iOS      | 14.0            | ImageIO, Core Graphics |
| macOS    | 10.15           | ImageIO, Core Graphics |
| Android  | 7               | ImageDecoder, BitmapFactory, Bitmap, MediaCodec |
| Windows  | 10              | Windows Imaging Component (WIC) |
| Linux    | -               | GdkPixbuf |
| Web      | -               | Canvas API |

## Convert

```dart
import 'package:platform_image_converter/platform_image_converter.dart';

final jpegData = await ImageConverter.convert(
  inputData: heicImageData,
  format: OutputFormat.jpeg,
  quality: 90,
);
```

`format` defaults to JPEG. `quality` (1-100, default 100) applies to lossy formats; a value outside 1-100 throws `ArgumentError`. The output is 8-bit and carries no metadata.

Conversion runs in a background isolate. Pass `runInIsolate: false` only for very small images, where the isolate's overhead matters.

## Resize

```dart
final thumbnailData = await ImageConverter.convert(
  inputData: imageData,
  format: OutputFormat.png,
  resizeMode: const FitResizeMode(width: 200),
);
```

| `resizeMode` | Result |
|--------------|--------|
| `OriginalResizeMode()` (default) | Keeps the original dimensions. |
| `FitResizeMode({int? width, int? height})` | Fits within the given bounds, keeping the aspect ratio. Give at least one dimension; the other is scaled proportionally. Never scales up. |
| `ExactResizeMode({required int width, required int height})` | Resizes to exact dimensions, possibly changing the aspect ratio. |

## Orientation

By default (`orientation: ExifOrientationPolicy.apply`), the source's EXIF orientation is baked into the output pixels: a 90°/270° rotation swaps width and height, and `resizeMode` applies to the oriented dimensions. `ExifOrientationPolicy.ignore` encodes the decoded pixels as-is.

## Formats

### Input formats

- **iOS/macOS**: JPEG, PNG, HEIC, WebP, BMP, GIF, TIFF, and more
- **Android**: JPEG, PNG, WebP, GIF, BMP, HEIC (Android 9+)
- **Windows**: JPEG, PNG, GIF, BMP, TIFF, and HEIC, WebP (with the relevant OS codec)
- **Linux**: JPEG, PNG, GIF, BMP, and WebP, HEIC (with the relevant GdkPixbuf loader)
- **Web**: JPEG, PNG, WebP, GIF, BMP

### Output formats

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

An unavailable format throws `UnsupportedFormatException` ([Errors](#errors)). How each platform decodes, resizes, and encodes: [doc/implementation.md](https://github.com/koji-1009/platform_image_converter/blob/main/doc/implementation.md).

## Errors

```dart
Future<Uint8List> toAvifOrJpeg(Uint8List data) async {
  try {
    return await ImageConverter.convert(inputData: data, format: OutputFormat.avif);
  } on UnsupportedFormatException {
    return ImageConverter.convert(inputData: data, format: OutputFormat.jpeg);
  }
}
```

Every conversion failure is an `ImageConversionException`, and its subclass names the cause:

- `UnsupportedFormatException`: The output format is unavailable. Its `reason` is `platformUnsupported` for ❌ in [Output formats](#output-formats), and `codecUnavailable` when a ⚠️ condition is not met.
- `ImageDecodingException`: The input cannot be decoded.
- `ImageEncodingException`: The image cannot be encoded to the target format.
- `UnsupportedPlatformException`: The current platform has no conversion backend.

## License

[MIT](https://github.com/koji-1009/platform_image_converter/blob/main/LICENSE)
