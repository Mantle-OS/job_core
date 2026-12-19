# JOB Core: Core Utilities

## Overview

The Core utilities are the miscellaneous foundations of JobCore: small, useful components that do not need to belong to a larger subsystem. Some are header-only algorithms, some provide runtime services, and a few connect to newer JOB facilities such as SIMD, Text, and C++26 contracts.

They are a **mix of good misfits**, not a single framework. Each component should be understood and used on its own terms.

Core currently includes:

| Component | Header | Purpose |
|---|---|---|
| CRC32 | `crc32.h` | Table-driven CRC-32 checksum |
| Endianness | `endian_utils.h` | Integer byte swapping and little-endian conversion |
| Real types | `real_type.h` | Floating-point helpers and a scalar concept |
| Contracts | `job_contract.h` | C++26 contract-violation callback integration |
| Logger | `job_logger.h` | Synchronized, level-filtered console logging |
| Timer | `job_timer.h` | Timer state, expiration checks, and callbacks |
| Aligned allocator | `aligned_allocator.h` | Aligned allocation for standard containers |
| SplitMix64 | `split_mix64.h` | Deterministic noncryptographic pseudorandom generation |
| SipHash | `job_siphash.h` | Keyed SipHash-2-4 and SIMD-oriented operations |
| String utilities | `job_string_utils.h` | Parsing, manipulation, hexadecimal and Unicode helpers |

All the public utilities below reside in `job::core`, except that dependent Text and SIMD types retain their own namespaces. The implementations are covered by the project's tests; this document describes their behavior rather than presenting performance or portability claims beyond the code.

---

## 1. CRC32

**Header:** `crc32.h`  
**Implementation:** Header-only

`Crc32` computes a conventional reflected CRC-32 checksum using polynomial `0xEDB88320`, initial value `0xFFFFFFFF`, and final XOR `0xFFFFFFFF`.

```cpp
#include <crc32.h>
#include <array>
#include <cstdint>

constexpr std::array<std::uint8_t, 9> bytes{
    '1', '2', '3', '4', '5', '6', '7', '8', '9'
};

const auto checksum = job::core::Crc32::compute(bytes.data(), bytes.size());
// Standard CRC-32 check value: 0xCBF43926
```

A `consteval` helper generates the 256-entry lookup table during compilation. The resulting `kCrc32Table` is an inline constant, and checksum computation requires no allocation.

`compute()` consumes a pointer and length and returns a `std::uint32_t`. It assumes the pointer refers to at least `len` readable bytes; it does not validate the pointer or support incremental updates through a separate public state object.

CRC-32 is intended to detect accidental data corruption. **It is not a cryptographic hash, authentication code, or protection against deliberate modification.**

---

## 2. Endianness

**Header:** `endian_utils.h`  
**Implementation:** Header-only

The endianness helpers provide `constexpr` integer byte swapping and conversion between native and little-endian representations.

```cpp
#include <endian_utils.h>
#include <cstdint>

constexpr std::uint32_t native = 0x12345678u;
constexpr auto little = job::core::toLE32(native);
constexpr auto restored = job::core::fromLE32(little);
static_assert(restored == native);
```

Available conversion functions are `toLE16()` / `fromLE16()`, `toLE32()` / `fromLE32()`, and `toLE64()` / `fromLE64()`. They leave values unchanged on little-endian systems and byte-swap them on systems whose native byte order is not little-endian.

`byteswapInternal<T>()` supports integral types other than `bool`. It prefers `std::byteswap` when available, otherwise uses suitable compiler intrinsics or a portable fallback. The `EndianType` enum identifies `Native`, `Little`, and `Big`; the present helper set exposes explicit little-endian conversions, not a corresponding family of big-endian conversion functions.

These functions transform integer values. Writing or reading encoded bytes still requires the caller to choose an appropriate storage and I/O representation.

---

## 3. Real Types and Floating-Point Helpers

**Header:** `real_type.h`  
**Implementation:** Header-only

This small collection provides binary32-oriented helpers, a floating-point concept, and a named constant.

```cpp
#include <real_type.h>

static_assert(job::core::isSafeFinite(1.0f));
static_assert(!job::core::isSafeFinite(job::core::safeInfinity()));

constexpr float infinity = job::core::safeInfinity();
constexpr float nanValue = job::core::safeNaN();
constexpr float pi = job::core::piToTheFace;
```

`isSafeFinite(float)` checks the IEEE-754 binary32 exponent field, treating infinities and NaNs as nonfinite. `safeInfinity()` and `safeNaN()` construct their values using known binary32 bit patterns and `std::bit_cast`.

`FloatScalar<T>` is a concept defined in terms of `std::floating_point<T>`. `piToTheFace` is a `float` constant, despite the high-precision literal used to initialize it.

The bit-pattern functions assume the expected 32-bit floating-point representation. They do not replace a general-purpose floating-point mathematics library.

---

## 4. Contracts

**Headers:** `job_contract.h`, `job_contract.cpp`

The Contracts component connects C++26 contract violations to an optional application callback.

```cpp
#include <job_contract.h>

void onViolation(const job::core::ContractViolation &violation) noexcept
{
    // Inspect or report the violation without throwing.
}

job::core::setContractCallback(&onViolation);

// Later, restore the standard violation handler fallback:
job::core::clearContractCallback();
```

The public API includes:

- `setContractCallback(callback)` to register a handler.
- `clearContractCallback()` to remove it.
- `contractCallback()` to inspect the current handler.
- `dispatchContractViolation(violation)` to invoke the registered callback or the standard default handler.

`ContractState` stores the callback in an atomic function pointer with release/acquire ordering. The global `handle_contract_violation()` function forwards violations into JOB's dispatcher.

The logger can register its own handler and produce detailed contract reports. Since registration takes place when the `JobLogger` singleton is first constructed, callback selection is also affected by logger initialization order.

### Compiler assumption macros

Two additional macros are provided:

```cpp
JOB_ASSUME(condition);
JOB_UNREACHABLE();
```

On GCC and Clang, these use `__builtin_unreachable()`. They express optimizer assumptions, **not checked error handling**. Reaching an unreachable path, including through a false `JOB_ASSUME` condition, results in undefined behavior. They should be used only where the programmer can establish the relevant invariant.

This component provides a lightweight integration point, not an independent contract language or runtime validation framework.

---

## 5. Logger

**Headers:** `job_logger.h`, `job_logger.cpp`

`JobLogger` is a process-local singleton providing synchronized console logging with four severity levels.

```cpp
#include <job_logger.h>

job::core::JobLogger::instance().setLevel(job::core::LogLevel::Debug);

JOB_LOG_INFO("Starting module {}", "Text");
JOB_LOG_DEBUG("Processing {} items", 128);
JOB_LOG_WARN("Using fallback configuration");
JOB_LOG_ERROR("Operation failed: {}", "invalid input");
```

The levels, from most to least severe, are `Error`, `Warn`, `Info`, and `Debug`. The default threshold is `Info`, and messages above the configured threshold are filtered out.

Log lines include a local-time timestamp in `HH:MM:SS.mmm` form and the severity label. Error and warning messages go to `std::cerr`; informational and debug messages go to `std::cout`. A mutex serializes output from the logger, while the level is stored atomically.

The `JOB_LOG_*` macros use compile-time checked `std::format` format strings. Their arguments are evaluated and the message is formatted *before* the logger applies its severity filter, so expensive debug-only expressions should not be passed casually to disabled log levels.

### Contract logging

The logger also implements `contractViolation()` and `logContractViolation()`. A contract report can include the violation kind, evaluation semantic, detection mode, terminating flag, comment, and source location. Constructing the singleton installs the logger's contract callback through the Contracts component.

Logging functions are marked `noexcept`, although formatting and string construction may allocate; an allocation failure can therefore terminate the process. The logger does not implement file rotation, structured logging sinks, or asynchronous delivery.

---

## 6. Timer

**Headers:** `job_timer.h`, `job_timer.cpp`

`JobTimer` represents timer state using `std::chrono::steady_clock`. It stores a numeric identifier, next firing time, millisecond interval, repeating flag, active flag, and optional callback.

```cpp
#include <job_timer.h>
#include <chrono>

using job::core::JobTimer;
using namespace std::chrono_literals;

JobTimer timer{
    42,
    JobTimer::Clock::now() + 250ms,
    250ms,
    false,
    true,
    [] { /* Perform scheduled work. */ }
};

if (timer.expired())
    timer.fire();
```

The API includes `id()`, `next()`, `interval()`, `repeat()`, `isActive()`, corresponding setters, `expired()`, `fire()`, and `cancel()`.

`expired()` checks whether an active timer's deadline has passed. `fire()` invokes the callback when active, catches callback exceptions, and either deactivates a single-shot timer or schedules a repeating timer's next deadline relative to `Clock::now()`.

**JobTimer does not create a thread, run an event loop, or automatically monitor deadlines.** A caller or scheduler must check expiration and call `fire()`. The default constructor starts with the member's default active state, while the parameterized constructor has its own explicit `active` argument with a default of `false`.

---

## 7. Aligned Allocator

**Header:** `aligned_allocator.h`  
**Implementation:** Header-only

`AlignedAllocator<T, Alignment>` is a standard-container-compatible allocator using aligned `operator new` and `operator delete`. Its default alignment is 64 bytes.

```cpp
#include <aligned_allocator.h>
#include <vector>

using AlignedFloatAllocator = job::core::AlignedAllocator<float, 64>;
std::vector<float, AlignedFloatAllocator> samples(1024);
```

Compile-time assertions require the alignment to be a power of two and at least `alignof(T)`. Allocation checks for multiplication overflow before requesting `n * sizeof(T)` bytes. It throws `std::bad_alloc` if allocation cannot be completed.

The allocator guarantees the alignment of its allocated storage, not that every individual element starts at a 64-byte boundary. It is useful for SIMD-oriented containers and other buffers with explicit alignment requirements.

---

## 8. SplitMix64

**Header:** `split_mix64.h`  
**Implementation:** Header-only

`SplitMix64` is a compact deterministic, noncryptographic pseudorandom number generator. It stores a 64-bit state and advances it for each generated value.

```cpp
#include <split_mix64.h>
#include <cstdint>

job::core::SplitMix64 random{12345};

const std::uint64_t raw = random.next();
const float unitFloat = random.nextFloat();
const double unitDouble = random.nextDouble();
const std::uint64_t index = random.rangeIndex(100);
const std::uint64_t inclusive = random.range(std::uint64_t{10}, std::uint64_t{20});
```

`next()` returns a 64-bit pseudorandom value. `nextFloat()` and `nextDouble()` construct floating-point values in `[0, 1)` using bit manipulation. Floating-point `range(min, max)` methods scale those values into a requested interval.

`rangeIndex(maxExclusive)` selects an integer in `[0, maxExclusive)`, returning zero when the bound is zero. It uses a multiply-and-reject approach on compilers supporting 128-bit integers, with rejection sampling as a fallback. Inclusive integer `range(min, max)` handles the full 64-bit domain without overflowing the span calculation and returns `min` when `max < min`.

`seed()` resets the generator's state. The main operations are `constexpr`, allowing deterministic use during constant evaluation.

**Do not use SplitMix64 for cryptography, secrets, session tokens, or security-sensitive randomness.** It is useful for reproducible sequences, simulation, and initialization of other noncryptographic generators.

---

## 9. SipHash

**Headers:** `job_siphash.h`, `job_siphash.cpp`

`JobSipHash` implements keyed SipHash-2-4, producing 64-bit hash values. Unlike CRC32 and SplitMix64, SipHash is designed as a keyed hashing primitive, making it suitable for keyed hash-table use when properly seeded.

```cpp
#include <job_siphash.h>
#include <string_view>

job::core::JobSipHash hasher;

if (!hasher.seed()) {
    // Handle failure to obtain random key material.
}

const std::uint64_t value = hasher.hash(std::string_view{"example"});
```

The class stores two 64-bit key halves (`k0`, `k1`) and exposes `hash()` for a byte span or string view. Its `operator()` overloads accept `std::string_view` and `std::string`, returning `std::size_t` for use with compatible hash containers.

The scalar SipHash-2-4 implementation is `constexpr` and loads message words explicitly as little-endian values. `seed()` requests 128 bits of key material through Linux `getrandom()`, handles interrupted calls, and returns `false` when seeding fails. A default-constructed hasher has zero-valued keys until explicitly seeded or constructed with key values; zero keys are not suitable as secret keys.

### SIMD integration

The class also exposes `hashAvx4()` for a SIMD tile of inputs and `hash128()` for a specialized 16-byte input. These delegate to the JOB SIMD provider when the SIMD path is selected. `useAvx` controls that selection; it is not itself runtime CPU-feature discovery.

The normal constructor's default SIMD preference follows compile-time feature macros. The `createShared()` and `createUniq()` factory defaults currently select `true` independently. Callers using those factories should be aware of the distinction.

The SIMD and scalar paths should be expected to honor the same intended hash operation, but platform-specific equivalence and feature selection remain important test boundaries. SipHash produces a keyed hash, **not encryption**, and a 64-bit result is not a substitute for a general cryptographic authentication protocol.

---

## 10. String Utilities

**Header:** `job_string_utils.h`  
**Implementation:** Header-only

`JobStringUtils` collects practical operations for narrow strings, integers, hexadecimal data, trimming, splitting, replacement, and Unicode conversion. It is a convenience layer, not a replacement for the Text subsystem.

### Integer parsing

```cpp
#include <job_string_utils.h>
#include <string_view>

using job::core::JobStringUtils;

const auto id = JobStringUtils::toUInt64(std::string_view{"12345"});
const auto signedValue = JobStringUtils::toInteger<int>(std::string_view{"-17"});
```

`toUInt64()` and `toInteger<I>()` use `std::from_chars`, require complete input consumption, and return zero on parsing failure. Because zero can also be a valid parsed result, these convenience APIs do not distinguish failure from successful parsing of zero. `JobStringType` restricts inputs to `std::string` and `std::string_view`, while `JobIntegerType` restricts integer targets and excludes `bool`.

### Case conversion, hexadecimal and splitting

```cpp
using namespace std::string_view_literals;

const auto lower = JobStringUtils::toLower("ABC"sv);
const auto upper = JobStringUtils::toUpper("abc"sv);
const auto hex = JobStringUtils::toHex("Hi"sv);        // "0x4869"
const auto original = JobStringUtils::fromHex(hex);    // "Hi"
const auto parts = JobStringUtils::split("one,two"sv, ',');
```

`toLower()` and `toUpper()` use `<cctype>` on individual bytes. They are not Unicode case folding. Hexadecimal conversion uses uppercase digits; a separator can be supplied to encode and decode separated pairs. The replacement overloads and split helpers expose distinct first-match, positional, and delimiter-oriented operations.

`noHead()` and `noTail()` remove selected leading or trailing characters according to `JobStringCleanMode`: `Space`, `Esc`, `SpaceAndEsc`, `Tabs`, or `All`.

### Unicode convenience functions

`JobStringUtils` delegates Unicode encoding and decoding to the Text codecs rather than implementing separate UTF algorithms. Its public helpers include:

- `fromAscii()`, `fromUtf8()`, `fromUtf16()`, `fromUtf32()`, returning `std::vector<text::UnicodeScalar>`.
- `toAscii()`, `toUtf8()`, `toUtf16()`, `toUtf32()`, returning owning encoded strings.

```cpp
#include <array>
#include <cstdint>

std::array<std::uint8_t, 5> bytes{'H', 'e', 'l', 'l', 'o'};

auto scalars = JobStringUtils::fromUtf8(bytes);
auto utf16 = JobStringUtils::toUtf16(scalars);
```

These convenience functions return empty output on conversion failure. Empty input may also validly produce empty output, so callers who need precise errors, input-consumption counts, or incremental conversion should use the corresponding `job::core::text` codecs and `TextTranscoder` directly.

See [Text Overview](text_overview.md) for the encoding algorithms, status reporting, and SIMD validation paths.

---

## 11. Relationship to the Other JobCore Subsystems

The Core utilities are not intended to share a common inheritance hierarchy or processing contract. They are independent building blocks used where a specialized JOB library needs them.

```text
JobCore
  |
  +-- Core utilities
  |     +-- Checksums and byte order
  |     +-- Numeric helpers and pseudorandom generation
  |     +-- Contracts, logging, and timer state
  |     +-- Memory allocation and keyed hashing
  |     +-- String convenience operations
  |
  +-- SIMD
  +-- Containers
  +-- YAML / JSON / Binary
  +-- Lattice
  +-- Text
  +-- Objects
  +-- Graphics
```

There are deliberate points of integration. SipHash uses JOB SIMD operations; the logger can handle contract violations; string conversion delegates to Text. These connections do not make Core a single monolithic runtime framework.

For related documentation, see [SIMD Overview](simd_overview.md), [Text Overview](text_overview.md), [Object Overview](obj_overview.md), and [Containers Overview](containers_overview.md).

---

## 12. Development Status

**Pre-alpha.** These utilities are implemented and exercised by the project's tests. Their interfaces should nevertheless be treated as evolving along with JobCore.

The important boundaries are:

- CRC32 is for accidental corruption detection, not authentication.
- SplitMix64 is deterministic and noncryptographic.
- SipHash requires appropriately managed keys for security-sensitive keyed hashing.
- The floating-point bit helpers assume binary32 representation.
- Contract assumption macros must not be mistaken for runtime checks.
- `JobTimer` does not schedule itself or start a worker thread.
- `JobStringUtils` returns convenience values rather than detailed Unicode diagnostics.

Core's purpose is simple: **keep useful, well-scoped foundational code available to the rest of JOB without turning every utility into a framework.**
