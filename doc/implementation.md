# Implementation Details

How each platform backend decodes, resizes and encodes images. For usage, see the [README](../README.md).

## iOS/macOS

The iOS/macOS implementation uses the [ImageIO](https://developer.apple.com/documentation/imageio) and [Core Graphics](https://developer.apple.com/documentation/coregraphics) frameworks via FFI bindings:

1. **Decoding**: `CGImageSourceCreateWithData` reads input data.
2. **Resizing**:
   - `CGBitmapContextCreate` creates a new bitmap context with the target dimensions.
   - `CGContextDrawImage` draws the original image into the context, scaling it in the process. `CGContextSetInterpolationQuality` is set to high for better quality.
   - `CGBitmapContextCreateImage` creates a new `CGImage` from the context.
3. **Encoding**: `CGImageDestinationCreateWithData` encodes the final `CGImage` to the target format.
4. **Quality**: Uses `kCGImageDestinationLossyCompressionQuality` for JPEG/HEIC/AVIF. ImageIO's AVIF encoder does not encode at a compression quality of 1.0, so AVIF at quality 100 is encoded at 0.99, the same as quality 99.

**Note:** Every conversion renders through a fixed 8-bit sRGB context — even when no resize is requested — so iOS/macOS output is always 8-bit sRGB. 16-bit and wide-gamut (e.g. Display P3) sources are not preserved, keeping output consistent with the Android and Web backends.

## Android

The Android implementation decodes with [ImageDecoder](https://developer.android.com/reference/android/graphics/ImageDecoder) or [BitmapFactory](https://developer.android.com/reference/android/graphics/BitmapFactory) and encodes with [Bitmap.compress](https://developer.android.com/reference/android/graphics/Bitmap#compress(android.graphics.Bitmap.CompressFormat,%20int,%20java.io.OutputStream)), or for AVIF with [MediaCodec](https://developer.android.com/reference/android/media/MediaCodec) and [MediaMuxer](https://developer.android.com/reference/android/media/MediaMuxer):

1. **Decoding**: On Android 9+ with `ExifOrientationPolicy.apply`, `ImageDecoder.decodeBitmap` decodes and — via `setTargetSize` in its header callback — resizes in a single pass, so the full-resolution bitmap is never materialized. `ImageDecoder` also bakes in the source's EXIF orientation itself. Otherwise `BitmapFactory.decodeByteArray` decodes, `ExifInterface` + `Matrix` apply the orientation, and `Bitmap.createScaledBitmap` resizes afterwards (filtering enabled). `ExifOrientationPolicy.ignore` always takes this second path, because `ImageDecoder` offers no way to skip the orientation.
2. **Compression**: `Bitmap.compress` encodes the final bitmap to the target format. WebP uses the explicit `WEBP_LOSSY`/`WEBP_LOSSLESS` formats on Android 11+ (quality 100 selects lossless, matching what the deprecated combined `WEBP` format did) and `WEBP` below that.
3. **AVIF**: `Bitmap.compress` has no AVIF format, so on Android 14+ (API 34) the bitmap is converted to 8-bit BT.601 full-range YUV 4:2:0, encoded with the platform's AV1 encoder (`MediaCodec`, constant-quality mode when the encoder offers it), and written by `MediaMuxer` as a HEIF grid of 512×512 AV1 tiles (one tile for smaller images) cropped to the image size. Below Android 14, which has neither the AV1 encoder nor AVIF muxing, and on Android 16 before QPR2 (SDK 36.0), whose `MediaMuxer` applies the HEVC minimum configuration size to AVIF tracks and so writes no image items, AVIF throws `UnsupportedFormatException` with reason `codecUnavailable`.
4. **Buffer Management**: `ByteArrayOutputStream` manages output data.

**Note:** AVIF has no alpha channel on Android: AVIF stores alpha as a separate monochrome AV1 image, which Android's AV1 encoders cannot produce (they only take YUV 4:2:0 input), so a source with alpha is composited onto black, as for JPEG. The encoder is whichever AV1 encoder the device provides — one with a constant-quality mode is preferred — so output size, quality and encoding time vary by device.

## Windows

The Windows implementation uses the [Windows Imaging Component](https://learn.microsoft.com/en-us/windows/win32/wic/-wic-lib) (WIC), a COM-based imaging stack in `windowscodecs.dll`, bound directly via `dart:ffi` (no native build step):

1. **Decoding**: `IWICImagingFactory::CreateDecoderFromStream` → `GetFrame` decodes the input.
2. **Normalization**: `IWICFormatConverter` re-renders the frame to a fixed 32bpp BGRA surface, so output is independent of the source's pixel format (8/16-bit, grayscale, indexed, CMYK).
3. **Resizing**: `IWICBitmapScaler` with high-quality cubic interpolation, when the target size differs.
4. **Encoding**: `CreateEncoder` (by container GUID) → `IWICBitmapFrameEncode::WriteSource` encodes into an in-memory `IStream`. Quality for JPEG/HEIC/AVIF is set via the encoder's `ImageQuality` property. AVIF is written by the HEIF encoder with its `HeifCompressionMethod` property set to AV1.

**Note:** As with the other backends, every conversion renders through the fixed 8-bit surface even when no resize is requested.

## Linux

The Linux implementation uses [GdkPixbuf](https://docs.gtk.org/gdk-pixbuf/), the imaging library in the GLib/GTK stack that the Flutter Linux embedder already links, bound directly via `dart:ffi` (no native build step):

1. **Decoding**: `GdkPixbufLoader` is fed the input bytes in memory and auto-detects the format via the installed loader modules.
2. **Resizing**: `gdk_pixbuf_scale_simple` with `GDK_INTERP_HYPER` (high-quality resampling) when the target size differs from the source. For JPEG output from a source with alpha, the resize happens in the same `gdk_pixbuf_composite` pass that flattens the alpha (see Encoding).
3. **Encoding**: `gdk_pixbuf_save_to_bufferv` writes the target format to an in-memory buffer. Quality for lossy formats (JPEG/WebP/HEIC/AVIF) is passed via the `quality` option when the loader module supports it (`gdk_pixbuf_format_is_save_option_supported`); otherwise it has no effect, as for PNG. JPEG has no alpha channel, so a source with alpha is composited onto opaque black before JPEG encoding (transparent pixels become black).

**Note:** Writable formats are detected at runtime via `gdk_pixbuf_get_formats`. AVIF is saved through GdkPixbuf's `avif` format: on a GdkPixbuf built with glycin, glycin encodes it with libheif, which needs a libheif AV1 encoder plugin (e.g. `libheif-plugin-aomenc`); otherwise a loader module such as `libavif-gdk-pixbuf` encodes it. GdkPixbuf decodes to an 8-bit RGB/RGBA surface (normalising bit depth like the other backends), but it performs no ICC colour management: unlike the iOS/macOS sRGB normalisation, non-sRGB or wide-gamut sources (e.g. Display P3, Adobe RGB) keep their original pixel values instead of being converted to sRGB. For the common case — sRGB or untagged JPEG/PNG, which is the bulk of real input — output matches the other backends; this caveat only affects colour-managed sources.

## Web

The Web implementation uses the [Canvas API](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API) for image conversion:

1. **Decoding**: `createImageBitmap` decodes the input Blob, applying the EXIF orientation (`imageOrientation: 'from-image'`) or ignoring it (`'none'`).
2. **Resizing & Rendering**: `CanvasRenderingContext2D.drawImage` renders the image to a canvas with the target dimensions, effectively resizing it.
3. **Encoding**: `HTMLCanvasElement.toBlob` encodes the canvas content to the target format.
4. **Quality**: Supports quality parameter for JPEG and WebP (0.0-1.0 scale).

**Note:** Output format depends on browser support (JPEG and PNG are universally supported, WebP is widely supported).
