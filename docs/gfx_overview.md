# JOB Core: Graphics Utilities

## Overview

The GFX subsystem exists to provide common definitions for independently developed JOB libraries.

Its responsibilities are:

- Describing rectangle geometry.
- Identifying color models and channels.
- Representing simple RGBA values.
- Providing reusable terminal color helpers.
- Defining common pixel-format identifiers.
- Describing format characteristics through compile-time metadata.

It does not implement:

- Window management or GUI widgets.
- Display or graphics device management.
- GPU command submission.
- Image compositing or drawing.
- Pixel-format conversion.
- Image buffer allocation.
- Backend-specific format negotiation.

Libraries such as `job_render` and `job_gui` are responsible for implementing those higher-level operations.

It is not a GUI framework, rendering engine, compositor, or graphics backend. Instead, it provides lightweight types and 
metadata that libraries such as `job_render` and `job_gui` can use without duplicating definitions or introducing 
unnecessary dependencies.

All types reside in the `job::core` namespace.

---

## 1. Geometry

### JobRect and JobRectF

**Header:** `gfx/job_rect.h`

Two rectangle structures provide a common representation of rectangular regions.

| Type | Coordinate representation |
|------|---------------------------|
| `JobRect` | `std::int32_t` |
| `JobRectF` | `float` |

Both structures use four coordinates:

- `x1`, `y1`: First corner.
- `x2`, `y2`: Second corner.

They provide:

- `width()`: Returns `x2 - x1`.
- `height()`: Returns `y2 - y1`.
- `valid()`: Returns true when both dimensions are positive.
- `operator==`: Memberwise equality comparison.

Example:

    JobRect rect{10, 20, 110, 70};

    const auto width = rect.width();   // 100
    const auto height = rect.height(); // 50
    const bool valid = rect.valid();   // true

The structures do not normalize coordinates, perform clipping, or define a particular coordinate system.

All operations are `constexpr` and `noexcept`.

These types are intended for sharing geometric information between JOB components rather than implementing geometry algorithms.

---

## 2. Color Types and Channels

### JobColorType

**Header:** `gfx/job_color_type.h`

`JobColorType` identifies a color representation using a `std::uint8_t` enumeration.

Supported identifiers include:

| Type | Description |
|------|-------------|
| `Rgba` | RGBA color |
| `Rgba16` | 16-bit RGBA representation |
| `Hsv` | Hue, Saturation, Value |
| `Hsl` | Hue, Saturation, Lightness |
| `Hwb` | Hue, Whiteness, Blackness |
| `Cmyk` | Cyan, Magenta, Yellow, Black |
| `Ncol` | NCol color representation |
| `Invalid` | Invalid or unspecified color type |

This enumeration identifies color representations without implementing their conversions or encoding rules.

### JobColorChannel

`JobColorChannel` identifies individual color components.

The available channels include:

- RGBA: Red, Green, Blue, Alpha.
- HSV/HSL: Hue, Saturation, Value, Lightness.
- CMYK: Cyan, Magenta, Yellow, Black.
- Additional components: Whiteness and Blackness.

`None` represents an unspecified channel.

### JobColorChannelInfo

`JobColorChannelInfo` describes the position and size of a channel within a packed representation.

    struct JobColorChannelInfo
    {
        JobColorChannel channel;
        std::uint8_t bits;
        std::uint8_t shift;
    };

The fields represent:

- `channel`: The semantic identity of the component.
- `bits`: Number of bits allocated to the component.
- `shift`: Bit position within the packed representation.

`valid()` returns true when the channel is not `None` and its bit width is nonzero.

---

## 3. RGBA Color Values

### JobRgb

`JobRgb` is intended to provide a four-channel RGBA value type.

Its components are:

    std::uint8_t r;
    std::uint8_t g;
    std::uint8_t b;
    std::uint8_t a{255};

The alpha channel defaults to full opacity.

The implementation includes methods for:

| Method | Purpose |
|--------|---------|
| `toARGB()` | Pack channels into ARGB integer representation |
| `toRGBA()` | Pack channels into RGBA integer representation |
| `fromARGB()` | Construct from packed ARGB |
| `fromRGBA()` | Construct from packed RGBA |
| `lighter()` | Move RGB components toward white |
| `darker()` | Scale RGB components toward black |
| `toHexString()` | Produce hexadecimal color strings |
| `fromHexString()` | Parse hexadecimal colors, throwing on invalid input |
| `tryFromHexString()` | Parse hexadecimal colors without throwing |
| `parseColorString()` | Currently delegates to hexadecimal parsing |

The hexadecimal interface uses:

- `#RRGGBB`
- `#RRGGBBAA`

The lightening and darkening operations preserve the alpha channel.

#### Implementation status

`JobRgb` is currently undergoing cleanup.

The reviewed implementation contains a namespace inconsistency, duplicate `toInt()` declarations, and references to 
outdated member names in `toHexString()`.

---

## 4. ANSI Terminal Colors

### JobAnsiColorUtils

**Header:** `gfx/job_ansi_color_utils.h`

`JobAnsiColorUtils` provides color utilities for terminal applications.

Although located in `gfx`, this class is concerned with terminal color representation rather than graphical rendering.

It contains static methods and cannot be instantiated.

### ANSI color tables

The implementation includes:

- Eight basic ANSI colors.
- Eight bright ANSI colors.
- Named color definitions.
- Conversion from the xterm 256-color palette.

Basic and bright colors can be obtained through methods such as:

    JobAnsiColorUtils::red();
    JobAnsiColorUtils::brightBlue();

### ANSI SGR codes

The class provides functions to interpret and construct Select Graphic Rendition (SGR) color sequences.

Important methods include:

| Method | Purpose |
|--------|---------|
| `sgrCodeToColor()` | Decode basic foreground/background SGR colors |
| `rgbToSGR()` | Find an SGR code matching a basic or bright RGB color |
| `sgr256Color()` | Produce a 256-color ANSI escape sequence |
| `sgrTrueColor()` | Produce a 24-bit true-color escape sequence |
| `sgrFromHex()` | Produce a true-color sequence from hexadecimal input |

`ParsedAnsiColor` contains an RGB color and a flag identifying foreground or background use.

### Xterm 256-color palette

The implementation supports:

- Basic colors, indices 0 through 15.
- A 6 × 6 × 6 RGB color cube, indices 16 through 231.
- A grayscale ramp, indices 232 through 255.

`findNearestXterm256()` searches the palette for the closest color using squared RGB component distance.

This is a numerical RGB comparison, not a perceptually uniform color-distance calculation.

---

## 5. Color Interface Concept

### JobColorConcept

`JobColorConcept` describes a common compile-time interface for more comprehensive color implementations.

A conforming type must expose:

- `Channel` and `Size` types.
- An unsigned integral channel representation.
- Maximum channel and size queries.
- Channel availability and value queries.
- Alpha and transparency queries.
- A `JobColorType` identifier.
- String conversion and parsing.
- Render-format support queries.
- A validity query.

The concept includes operations such as:

    color.hasChannel(channel);
    color.channel(channel);
    color.channelMaximum(channel);
    color.alpha();
    color.opaque();
    color.transparent();
    color.type();
    color.toString();
    color.supports(format);
    color.valid();

It also requires a static `fromString()` function.

The concept is intended to support multiple color representations through a common interface.

---

## 6. Pixel and Render Formats

### FormatType

`FormatType` defines a shared enumeration of pixel and buffer formats.

Its underlying representation is `std::uint16_t`.

The enumeration includes format families used across graphics, image processing, and video systems.

Examples include:

| Category | Example formats |
|----------|-----------------|
| Indexed | `C1`, `C4`, `C8` |
| Grayscale | `D8`, `Y8` |
| Single-channel | `R8`, `R16`, `R32F` |
| Packed RGB | `RGB565`, `RGB888`, `ARGB8888` |
| High-bit-depth RGB | `ARGB2101010`, `ARGB16161616` |
| Floating-point RGB | `R16F`, `ABGR16161616F` |
| Packed YUV | `YUYV`, `UYVY`, `AYUV` |
| Semiplanar YUV | `NV12`, `NV21`, `P010`, `P016` |
| Planar YUV | `YUV420`, `YVU422`, `YUV444` |
| Separate alpha planes | `RGB565_A8`, `XRGB8888_A8` |

`Unknown` represents an unspecified format.

These values provide a JOB-level format vocabulary. They are not directly interchangeable with DRM FourCC identifiers, Vulkan 
format enumerations, or other backend-specific constants though we try to stay close.

Translation between those representations belongs to the appropriate consuming library.

### JobRenderFormat

`JobRenderFormat` provides a centralized, compile-time metadata registry for `FormatType`.

The class is non-instantiable and exposes static `constexpr` operations.

Its principal method is:

    JobRenderFormat::info(format);

This returns a `JobRenderFormat::Info` structure.

### Format metadata

The `Info` structure contains:

| Field | Description |
|-------|-------------|
| `planeCount` | Number of image planes |
| `bitsPerPixel` | Format bit depth or effective bits per pixel |
| `horizontalSubsampling` | Horizontal chroma subsampling factor |
| `verticalSubsampling` | Vertical chroma subsampling factor |
| `alpha` | Presence of an alpha component |
| `greyscale` | Grayscale classification |
| `yuv` | YUV classification |
| `floatingPoint` | Floating-point component representation |
| `colorIndexed` | Indexed-color classification |
| `endianType` | Format endianness |
| `channels` | Packed-channel width and position metadata |

The `channels` array contains up to four `JobColorChannelInfo` entries.

### Metadata queries

Individual properties can be obtained without inspecting the entire `Info` structure.

Available functions include:

    JobRenderFormat::valid(format);
    JobRenderFormat::planeCount(format);
    JobRenderFormat::bitsPerPixel(format);
    JobRenderFormat::byteAligned(format);
    JobRenderFormat::bytesPerPixel(format);

    JobRenderFormat::alpha(format);
    JobRenderFormat::greyscale(format);
    JobRenderFormat::yuv(format);
    JobRenderFormat::floatingPoint(format);
    JobRenderFormat::colorIndexed(format);

    JobRenderFormat::horizontalSubsampling(format);
    JobRenderFormat::verticalSubsampling(format);
    JobRenderFormat::channels(format);

### Example: ARGB8888

    constexpr auto format = FormatType::ARGB8888;
    constexpr auto info = JobRenderFormat::info(format);

    static_assert(info.planeCount == 1);
    static_assert(info.bitsPerPixel == 32);
    static_assert(info.alpha);

The channel description for ARGB8888 is:

| Channel | Bits | Shift |
|---------|------|-------|
| Alpha | 8 | 24 |
| Red | 8 | 16 |
| Green | 8 | 8 |
| Blue | 8 | 0 |

### Multiplanar formats

For formats such as `NV12`, the metadata describes the overall format characteristics:

    constexpr auto info = JobRenderFormat::info(FormatType::NV12);

    static_assert(info.planeCount == 2);
    static_assert(info.bitsPerPixel == 12);
    static_assert(info.yuv);

The implementation records horizontal and vertical subsampling factors of 2 for NV12.

The registry does not provide complete per-plane stride, offset, alignment, or allocation calculations.

Those details must be handled by consuming libraries according to their memory layout and backend requirements.

### Byte-size queries

`bytesPerPixel()` returns a nonzero value only for single-plane formats whose recorded bits-per-pixel value is 
divisible by eight.

It is not intended to calculate image buffer sizes for arbitrary planar or subsampled formats.

---

## 7. Current Development Status

Pre-alpha