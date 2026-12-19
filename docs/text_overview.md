# JOB Core: Text

## Overview

The Text component of JobCore provides Unicode validation, encoding, decoding,
transcoding, and stream-buffer integration using C++26 concepts and the JOB
Lattice processing interfaces.

It supports three Unicode encoding families:

- UTF-8
- UTF-16
- UTF-32

The subsystem provides scalar implementations and SIMD-accelerated validation
paths, while maintaining a common interface for processing caller-owned buffers.

Text is designed around several principles:

- Unicode scalar values have an explicit validated representation.
- Encoding-specific implementations remain independent.
- Lattice defines the common compile-time processing contracts.
- Scalar implementations provide portable processing paths.
- SIMD implementations accelerate selected operations.
- Transcoding uses bounded intermediate storage.
- Input and output buffers remain under caller control.
- Compile-time codec selection avoids runtime registration and virtual dispatch.

Text is currently a pre-alpha subsystem. It provides working foundational
implementations without attempting to be a complete Unicode text-processing
framework.

All types reside in the `job::core::text` namespace.

---

## 1. Getting Started

Include the Text subsystem:

```cpp
#include <job_text.h>
```

The examples below assume the following namespace:

```cpp
using namespace job::core::text;
```

### Validate UTF-8

```cpp
#include <array>
#include <cstdint>

std::array<std::uint8_t, 5> input{
    'H', 'e', 'l', 'l', 'o'
};

auto result = Utf8::validate(input);

if (result.status == Utf8Status::Complete) {
    // The complete input is valid UTF-8.
}
```

Validation reports the number of input units consumed and the operation status.

No decoded output buffer is required.

### Decode UTF-8

```cpp
#include <array>
#include <cstdint>

std::array<std::uint8_t, 5> input{
    'H', 'e', 'l', 'l', 'o'
};

std::array<UnicodeScalar, 5> output{};

auto result = Utf8::decode(input, output);

if (result.status == Utf8Status::Complete) {
    // Five Unicode scalars were decoded.
}
```

The result provides:

```cpp
result.inputConsumed;
result.outputProduced;
result.status;
```

The output buffer is supplied by the caller.

### Encode UTF-8

```cpp
std::array<UnicodeScalar, 1> input{
    *UnicodeScalar::from(U'A')
};

std::array<std::uint8_t, 4> output{};

auto result = Utf8::encode(input, output);
```

The encoder writes the UTF-8 representation into the supplied buffer.

The result reports the number of output bytes produced.

---

## 2. UnicodeScalar

**Header:** `text/job_unicode_scalar.h`

`UnicodeScalar` represents a Unicode scalar value.

It is a small value type wrapping `char32_t`, with explicit construction
rules for maintaining Unicode scalar validity.

A valid Unicode scalar is a code point in the range:

```text
U+0000 .. U+10FFFF
```

excluding the UTF-16 surrogate range:

```text
U+D800 .. U+DFFF
```

### Validated Construction

Use `UnicodeScalar::from()` when constructing a scalar from an arbitrary
`char32_t` value.

```cpp
auto scalar = UnicodeScalar::from(U'A');

if (scalar) {
    char32_t value = scalar->value();
}
```

The factory returns:

```cpp
std::optional<UnicodeScalar>
```

Invalid values produce `std::nullopt`.

The validity check is also available directly:

```cpp
static_assert(UnicodeScalar::isValid(U'A'));
static_assert(!UnicodeScalar::isValid(0xD800));
static_assert(!UnicodeScalar::isValid(0x110000));
```

### Unchecked Construction

The type also provides an explicitly tagged constructor:

```cpp
UnicodeScalar scalar(
    U'A',
    UnicodeScalar::unchecked
);
```

This bypasses validation.

It is intended for processing code that has already established the validity
of a decoded scalar.

Callers using unchecked construction are responsible for preserving the
Unicode scalar invariant.

### Representation

`UnicodeScalar` guarantees:

| Property | Guarantee |
|----------|-----------|
| Storage | `char32_t` |
| Size | Same as `char32_t` |
| Alignment | Same as `char32_t` |
| Copying | Trivially copyable |
| Layout | Standard layout |
| Equality | Supported |
| Default construction | Zero-valued scalar |

These properties are enforced through compile-time assertions.

The representation allows decoded scalars to be stored in ordinary contiguous
buffers without requiring polymorphic objects or dynamic allocation.

---

## 3. Encoding Families

Text provides three codec families.

| Codec | Encoded Unit | Unicode Representation |
|-------|--------------|------------------------|
| `Utf8` | `std::uint8_t` | `UnicodeScalar` |
| `Utf16` | `char16_t` | `UnicodeScalar` |
| `Utf32` | `char32_t` | `UnicodeScalar` |

Each family follows the same general organization.

```text
Status
   |
Scalar Kernel
   |
Buffer Kernel
   |
SIMD Tile / SIMD Kernel
   |
Public Codec
```

The implementations differ according to their respective Unicode encoding
rules.

### UTF-8

UTF-8 uses variable-length sequences of one to four bytes.

Its validation handles:

- ASCII characters.
- UTF-8 continuation bytes.
- Multibyte sequence lengths.
- Overlong encodings.
- Encoded surrogate code points.
- Values outside the Unicode scalar range.
- Incomplete input sequences.

### UTF-16

UTF-16 operates on 16-bit code units.

Its processing handles Unicode scalar representation through UTF-16 encoding
rules, including surrogate pairs.

### UTF-32

UTF-32 operates on 32-bit code units.

Its primary validation responsibility is ensuring that a code unit represents
a valid Unicode scalar value.

### Public Codec Interfaces

Each public codec exposes the same operations:

```cpp
Codec::decode(input, output);
Codec::encode(input, output);
Codec::validate(input);
```

The exact input and output types are defined by the codec.

This permits generic processing code to operate on different encodings
without introducing a common runtime base class.

---

## 4. UTF-8 Status and Results

**Header:** `text/job_utf8_status.h`

UTF-8 processing uses:

```cpp
enum class Utf8Status : std::uint8_t
{
    Complete,
    OutputFull,
    Incomplete,
    Invalid
};
```

| Status | Meaning |
|--------|---------|
| `Complete` | The supplied input was processed successfully |
| `OutputFull` | The destination cannot accommodate the next output |
| `Incomplete` | Additional input is needed to complete a sequence |
| `Invalid` | Malformed encoded input was encountered |

The result type comes from Lattice:

```cpp
using Result =
    lattice::LatticeTransformResult<Utf8Status>;
```

Its structure contains:

```cpp
std::size_t inputConsumed;
std::size_t outputProduced;
Utf8Status status;
```

These fields allow callers to determine where processing stopped.

Input consumption is reported in encoded code units.

Output production is reported in elements of the corresponding output
representation.

The UTF-16 and UTF-32 families provide their own encoding-specific
status types following the same processing model.

---

## 5. Scalar Processing

Text separates single-scalar processing from buffer-oriented kernels.

### Utf8ScalarKernel

**Header:** `text/job_utf8_scalar_kernel.h`

`Utf8ScalarKernel` operates on one Unicode scalar at a time.

Its interface includes:

```cpp
Utf8ScalarKernel::decode(input, scalar);
Utf8ScalarKernel::encode(scalar, output);
Utf8ScalarKernel::validate(input);
```

For decoding, the kernel examines the beginning of a UTF-8 input sequence
and produces one `UnicodeScalar`.

Example:

```cpp
std::array<std::uint8_t, 4> input{
    0xF0, 0x9F, 0x98, 0x80
};

UnicodeScalar scalar{};

auto result = Utf8ScalarKernel::decode(
    input,
    scalar
);
```

Successful decoding consumes four bytes and produces one scalar.

Encoding performs the reverse operation.

The scalar kernel checks the available output capacity before writing a
complete encoded sequence.

### Utf8Kernel

**Header:** `text/job_utf8_kernel.h`

`Utf8Kernel` provides buffer-oriented operations.

Its interface uses Lattice aliases:

```cpp
using Result =
    lattice::LatticeKernelResult<Utf8Status>;

using UnitInput =
    lattice::LatticeKernelInput<std::uint8_t>;

using UnitOutput =
    lattice::LatticeKernelOutput<std::uint8_t>;

using ScalarInput =
    lattice::LatticeKernelInput<UnicodeScalar>;

using ScalarOutput =
    lattice::LatticeKernelOutput<UnicodeScalar>;
```

The kernel processes as many complete scalars as the input and output
capacities permit.

For decoding:

```cpp
auto result = Utf8Kernel::decode(input, output);
```

For encoding:

```cpp
auto result = Utf8Kernel::encode(input, output);
```

For validation:

```cpp
auto result = Utf8Kernel::validate(input);
```

The buffer kernel contains direct decoding paths for ASCII and multibyte
UTF-8 sequences.

Validated sequences can construct `UnicodeScalar` using the unchecked
constructor, avoiding redundant scalar validity checks.

### Partial Processing

A buffer operation may stop before consuming all input.

For example, decoding can return `OutputFull` when there is insufficient
space for another Unicode scalar.

An incomplete trailing sequence returns `Incomplete`.

The caller can use `inputConsumed` and `outputProduced` to determine what
was processed and what remains.

The kernels do not automatically allocate additional output storage.

---

## 6. SIMD Processing

Text uses the JOB SIMD provider to accelerate selected validation operations.

The SIMD implementations remain separate from the scalar kernels.

This allows each implementation to retain its own processing strategy while
exposing compatible results.

### SIMD Tiles

A SIMD tile operates on a fixed number of SIMD registers.

For UTF-8, the supported tile sizes are:

```cpp
Utf8SimdTile<1>
Utf8SimdTile<2>
Utf8SimdTile<4>
```

The number of bytes per register is obtained from the SIMD provider:

```cpp
simd::SIMD::width_u8()
```

The total tile size is:

```cpp
kByteCount = kRegisterBytes * RegisterCount;
```

SIMD tiles operate on fixed-extent spans of encoded input.

### UTF-8 SIMD Validation

**Headers:**

```text
text/job_utf8_simd_tile.h
text/job_utf8_simd_kernel.h
```

`Utf8SimdTile` validates encoded byte structure using SIMD operations.

The implementation includes:

- SIMD byte classification.
- Continuation-byte masks.
- Invalid lead-byte detection.
- UTF-8 sequence-length validation.
- Special continuation-byte restrictions.
- State propagation between SIMD registers.

The SIMD implementation does not need to produce decoded Unicode scalars
to validate a byte sequence.

Instead, it determines whether the encoded structure is valid.

### Cross-Register State

UTF-8 sequences may cross SIMD register boundaries.

The validator tracks the state required to continue validation:

```cpp
struct Utf8SimdState
{
    std::uint8_t expectedContinuationMask{};
    std::uint8_t trailingSequenceBytes{};
    Utf8SimdFirstContinuationRule firstContinuationRule{
        Utf8SimdFirstContinuationRule::Any
    };
};
```

This state records outstanding continuation requirements and restrictions
for special UTF-8 lead bytes.

For example, an `E0` lead byte requires its first continuation byte to
fall within `A0..BF`.

If the lead byte occurs at a register boundary, the following register
must still enforce that restriction.

### SIMD Kernel

`Utf8SimdKernel` processes input using tile sizes in descending order:

```text
4 registers
2 registers
1 register
Scalar remainder
```

If a tile cannot be validated, the kernel falls back to scalar validation.

When the SIMD state contains an unfinished sequence, scalar processing
restarts from the beginning of that sequence.

This allows the scalar kernel to provide the final result without requiring
it to understand the SIMD state representation.

### SIMD Provider Constraints

The current UTF-8 SIMD tile implementation uses 32-bit continuation masks
and fixed 32-byte register-boundary calculations.

Although the tile size is derived from the SIMD provider, the current UTF-8
mask logic is specifically structured around 32-byte SIMD registers.

Other SIMD widths require verification or adaptation before equivalent
behavior can be assumed.

---

## 7. ASCII SIMD Processing

**Headers:**

```text
text/job_ascii_simd_tile.h
text/job_ascii_simd_kernel.h
```

ASCII processing has its own SIMD validation path.

The ASCII tile checks whether all bytes in one or more SIMD registers have
their high bit cleared.

ASCII bytes satisfy:

```cpp
byte <= 0x7F
```

The implementation supports:

```cpp
AsciiSimdTile<1>
AsciiSimdTile<2>
AsciiSimdTile<4>
```

### ASCII Prefix Detection

The operation:

```cpp
AsciiSimdTile<4>::asciiPrefixBytes(input);
```

returns the number of complete SIMD-register bytes that can be accepted
as ASCII from the beginning of the tile.

The result is register-granular rather than the exact position of the
first non-ASCII byte.

### ASCII SIMD Kernel

`AsciiSimdKernel::validate()` skips complete ASCII regions before passing
the remaining data to the scalar UTF-8 validator.

This provides an alternative to full SIMD UTF-8 structural validation.

Both SIMD validation strategies are available as independent codec-compatible
implementations.

The public `Utf8::validate()` currently selects the UTF-8 SIMD kernel,
not the separate ASCII SIMD kernel.

The UTF-8 SIMD tile already contains its own ASCII fast path.

---

## 8. Public UTF-8 Codec

**Header:** `text/job_utf8.h`

`Utf8` is the public UTF-8 codec.

It exposes:

```cpp
Utf8::decode(input, output);
Utf8::encode(input, output);
Utf8::validate(input);
```

The public codec satisfies the Lattice codec concept:

```cpp
static_assert(lattice::LatticeCodec<Utf8>);
```

The underlying UTF-8 kernels also satisfy that concept.

### Compile-Time and Runtime Validation

`Utf8::validate()` supports constant evaluation.

During constant evaluation, it uses the scalar kernel:

```cpp
if consteval {
    return Utf8Kernel::validate(input);
}
```

At runtime, the implementation can select SIMD validation when the input
size reaches the minimum SIMD tile size.

Otherwise, it uses scalar validation.

This separates compile-time compatibility from runtime acceleration.

### Encoding and Decoding

The public UTF-8 codec currently delegates decoding and encoding directly
to `Utf8Kernel`.

SIMD acceleration in this public interface is currently applied to
validation, not general scalar decoding or encoding.

---

## 9. TextEncoding and Codec Dispatch

**Headers:**

```text
text/job_text_encoding.h
text/job_text_dispatch.h
```

`TextEncoding` identifies the supported Unicode encoding families.

```cpp
enum class TextEncoding : std::uint8_t
{
    Utf8,
    Utf16,
    Utf32
};
```

`TextCodecDispatch` maps an encoding value to its corresponding codec type
at compile time.

```cpp
template <TextEncoding Encoding>
using TextCodec =
    typename TextCodecDispatch<Encoding>::Type;
```

Example:

```cpp
using Source =
    TextCodec<TextEncoding::Utf8>;

using Destination =
    TextCodec<TextEncoding::Utf16>;
```

These aliases resolve to:

```cpp
Utf8
Utf16
```

The dispatch mechanism uses template specialization.

It does not require runtime codec registration, virtual functions, or a
dynamic dispatch table.

`TextEncoding` identifies codec families, not byte order or byte-order-mark
policies.

---

## 10. Transcoding

**Headers:**

```text
text/job_text_transcode_status.h
text/job_text_transcoder.h
```

`TextTranscoder` converts encoded input from one codec representation into
another.

It operates through the shared `UnicodeScalar` representation.

### Example: UTF-8 to UTF-16

```cpp
std::array<std::uint8_t, 5> utf8{
    'H', 'e', 'l', 'l', 'o'
};

std::array<char16_t, 5> utf16{};

auto result =
    TextTranscoder::transcode<Utf8, Utf16>(
        utf8,
        utf16
    );

if (result.status == TextTranscodeStatus::Complete) {
    // The input was converted successfully.
}
```

### Example: UTF-16 to UTF-32

```cpp
std::array<char16_t, 3> utf16{
    u'A', u'B', u'C'
};

std::array<char32_t, 3> utf32{};

auto result =
    TextTranscoder::transcode<Utf16, Utf32>(
        utf16,
        utf32
    );
```

The destination buffer must have sufficient capacity for the generated
output units.

### Generic Codec Selection

The transcoder accepts codec types satisfying the Lattice codec concept.

```cpp
template <
    lattice::LatticeCodec FromCodec,
    lattice::LatticeCodec ToCodec
>
static constexpr Result transcode(
    typename FromCodec::UnitInput input,
    typename ToCodec::UnitOutput output
) noexcept;
```

The current implementation additionally relies on compatible scalar
representations and the common four-status codec model.

The JOB UTF-8, UTF-16, and UTF-32 codecs provide the intended combination.

### Processing Model

Transcoding follows this sequence:

```text
Encoded input
      |
      v
Source codec decode
      |
      v
UnicodeScalar
      |
      v
Destination codec encode
      |
      v
Encoded output
```

One Unicode scalar is decoded at a time.

The temporary storage is:

```cpp
std::array<UnicodeScalar, 1> scalar{};
```

This avoids allocating a complete intermediate Unicode scalar buffer.

### Progress Accounting

The transcoder tracks:

```cpp
inputConsumed
outputProduced
```

Input consumption advances only after the corresponding scalar has been
successfully encoded into the destination.

If the destination becomes full, the operation returns `OutputFull`
without consuming the scalar that could not be written.

The caller can resume conversion using the returned offsets.

### Transcoding Status

```cpp
enum class TextTranscodeStatus : std::uint8_t
{
    Complete,
    OutputFull,
    Incomplete,
    Invalid
};
```

The result type is:

```cpp
lattice::LatticeKernelResult<TextTranscodeStatus>
```

The transcoder maps encoding-specific status values into this common
status representation.

It performs no dynamic allocation during its conversion loop.

---

## 11. Stream Codec Concept

**Header:** `text/job_utf_stream_concept.h`

`UtfStreamCodec<T>` defines the requirements for codecs used with the
stream-buffer adapter.

It builds on:

```cpp
lattice::LatticeCodec<T>
```

and adds Unicode-specific requirements.

A compatible stream codec must:

- Use `UnicodeScalar` for scalar input and output.
- Use a supported encoded code-unit type.
- Use the same code-unit type for encoding input and output.

Supported unit types are:

```cpp
std::uint8_t
char16_t
char32_t
```

This concept provides a compile-time contract for the stream-buffer
template without requiring runtime inheritance from a codec interface.

---

## 12. Unicode Stream Buffers

**Headers:**

```text
text/job_utf_streambuf.h
text/job_utf_streambuf.cpp
```

`UtfStreamBuf<Codec>` integrates encoding-specific code-unit storage with
the C++ standard stream-buffer interface.

It derives from:

```cpp
std::basic_streambuf<CharType>
```

The character type is selected from the codec.

For UTF-8, `std::uint8_t` is adapted to `char` for standard narrow streams.

For UTF-16 and UTF-32, the stream character types are `char16_t` and
`char32_t`.

### Stream Buffer Aliases

```cpp
using Utf8StreamBuf  = UtfStreamBuf<Utf8>;
using Utf16StreamBuf = UtfStreamBuf<Utf16>;
using Utf32StreamBuf = UtfStreamBuf<Utf32>;
```

The three versions share one template implementation.

Explicit template instantiations are provided in
`job_utf_streambuf.cpp`.

### Input Example

```cpp
#include <istream>
#include <string_view>

Utf8StreamBuf buffer;
std::istream stream(&buffer);

std::string_view input = "Hello";

buffer.feed(input.data(), input.size());

char value{};

stream.get(value);
```

The buffer receives input through:

```cpp
feed(data, count);
feed(span);
```

The supplied data is copied into an internal input buffer.

As data is consumed, subsequent feed operations preserve unread data
while removing the consumed prefix.

### Input Buffer Management

The stream buffer provides:

```cpp
buffer.empty();
buffer.size();
buffer.clear();
```

`empty()` reports whether the current get area is exhausted.

`size()` reports the number of unread code units.

`clear()` discards buffered input and resets the get area.

### Output Example

```cpp
#include <ostream>
#include <string>

Utf8StreamBuf buffer;

std::string output;

buffer.setWriteCallback(
    [&output](const char *data, std::streamsize count) {
        output.append(
            data,
            static_cast<std::size_t>(count)
        );

        return count;
    }
);

std::ostream stream(&buffer);

stream << "Hello";
```

Output is forwarded through a callback:

```cpp
using WriteCallback =
    std::function<
        std::streamsize(
            const CharType *,
            std::streamsize
        )
    >;
```

The callback reports how many character units it accepted.

### Stream Operations

The implementation overrides standard stream-buffer operations:

```cpp
underflow()
overflow()
xsputn()
xsgetn()
showmanyc()
sync()
```

Input uses internal vector storage and the standard get-area pointers.

Output is delivered directly to the configured write callback.

The stream buffer does not maintain a separate pending-output queue.

### Stream Semantics

`UtfStreamBuf` transports encoded code units.

It does not automatically validate, decode, or transcode the data passing
through the stream.

Those operations remain the responsibility of the codec APIs and higher-level
consumers.

When the current input buffer is exhausted, `underflow()` reports EOF.

Feeding more data does not automatically clear EOF or failure flags on an
associated `std::basic_istream`.

Callers reusing an exhausted stream may need to clear its stream state.

The current `sync()` implementation reports success without invoking a
separate flush operation on the output callback.

### Ownership

The stream buffer provides the standard JOB pointer aliases:

```cpp
Ptr
WPtr
UPtr
```

and factories:

```cpp
createShared()
createUniq()
```

Copying and moving are disabled.

The class owns its input buffer but does not own external storage referenced
by the output callback.

Concurrent reading, feeding, and writing require synchronization by the
caller.

---

## 13. Relationship to Lattice

Text uses Lattice as its compile-time processing foundation.

Lattice provides:

```cpp
LatticeCodec<T>
LatticeKernelInput<T>
LatticeKernelOutput<T>
LatticeTransformResult<Status>
```

Text supplies Unicode-specific implementations.

The separation can be represented as:

```text
JOB Core
   |
   +-- Lattice
   |      |
   |      +-- Codec concepts
   |      +-- Input/output views
   |      +-- Transformation results
   |
   +-- SIMD Provider
   |      |
   |      +-- Vector operations
   |      +-- Register operations
   |      +-- Byte classification primitives
   |
   +-- Text
          |
          +-- UnicodeScalar
          |
          +-- UTF-8
          |      +-- Scalar processing
          |      +-- Buffer processing
          |      +-- SIMD validation
          |
          +-- UTF-16
          |      +-- Scalar processing
          |      +-- Buffer processing
          |      +-- SIMD processing
          |
          +-- UTF-32
          |      +-- Scalar processing
          |      +-- Buffer processing
          |      +-- SIMD processing
          |
          +-- TextTranscoder
          |
          +-- TextCodecDispatch
          |
          +-- UtfStreamBuf
```

Lattice remains independent of Unicode.

Text uses the Lattice interfaces to establish consistent processing behavior
without introducing a common runtime codec base class.

The SIMD provider supplies machine-oriented operations while the public
Text APIs retain encoding-specific types.

---

## 14. Architecture and Design

### Unicode Scalar Representation

`UnicodeScalar` establishes the common representation used between the
encoding families.

The type distinguishes valid Unicode scalar values from arbitrary
32-bit integer values.

This allows encoding-specific decoders to produce a common representation.

### Separate Encoding Implementations

UTF-8, UTF-16, and UTF-32 retain separate kernels.

Each implementation is responsible for its own encoding rules and validation
requirements.

The shared interface comes from Lattice concepts rather than inheritance.

### Scalar and SIMD Processing

Scalar kernels provide portable, direct implementations.

SIMD kernels accelerate selected operations using the JOB SIMD provider.

The public codec interface determines which implementation is used.

For UTF-8, compile-time validation uses the scalar kernel, while runtime
validation may use SIMD.

### Caller-Owned Buffers

Codec and transcoder operations use `std::span`-based interfaces.

The processing algorithms do not allocate or resize destination buffers.

Callers control storage capacity and use result values to determine
processing progress.

### Bounded Transcoding

`TextTranscoder` converts through one `UnicodeScalar` at a time.

This keeps its intermediate storage independent of the input size.

A destination buffer can fill without requiring the source data to be
reprocessed from the beginning.

### Compile-Time Dispatch

Codec selection uses C++ templates and concepts.

The compiler resolves codec types and operation calls.

No runtime codec registry is required for the implemented encoding families.

### Stream Integration

`UtfStreamBuf` provides standard C++ stream compatibility for the supported
code-unit types.

It deliberately separates stream transport from Unicode conversion.

Applications can use the codec and transcoder APIs when validation or
conversion is required.

---

## 15. Current Development Status

**Pre Alpha**

The Text subsystem currently establishes:

- Validated Unicode scalar representation.
- UTF-8, UTF-16, and UTF-32 codec families.
- Scalar encoding, decoding, and validation kernels.
- SIMD-oriented validation implementations.
- Common progress and status reporting through Lattice.
- Compile-time codec selection.
- Incremental buffer-oriented transcoding.
- Standard C++ stream-buffer integration.

The current implementation is intended as a foundation for further
development.

Areas requiring additional validation and development include SIMD backend
portability, scalar/SIMD behavioral equivalence, stream lifecycle handling,
and broader Unicode text-processing functionality.

Text does not currently attempt to provide a complete Unicode ecosystem
covering normalization, grapheme segmentation, locale-sensitive collation,
or higher-level text layout.

Its current responsibility is the correct representation and transformation
of encoded Unicode data.

The core design remains:

**Lattice defines the processing contract. UnicodeScalar defines the scalar
representation. Text implements the encoding behavior. SIMD accelerates
selected operations.**