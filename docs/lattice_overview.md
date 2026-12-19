# JOB Core: Lattice

## Overview

The Lattice component of JobCore provides a small collection of data structures, concepts, and processing interfaces for working with multidimensional coordinates and structured transformations.

It establishes common representations that other JOB libraries can reuse without introducing dependencies on a particular algorithm, encoding format, or processing backend.

Lattice is currently a foundational subsystem. It defines the structures and compile-time contracts needed to build more specialized implementations, rather than providing a complete mathematical or transformation framework.

All types reside in the `job::core::lattice` namespace.

The subsystem includes:

- Fixed-size, 16-byte-aligned coordinates and points.
- Compile-time concepts for coordinate and point representations.
- Non-owning views over contiguous data.
- Generic codec interfaces for encoding, decoding, and validation.
- Kernel input/output aliases.
- Transformation results containing progress and status information.
- A placeholder for future runtime contracts.

---

## 1. Coordinates

### LatticeComponent

`LatticeComponent` identifies the four components of a lattice coordinate.

| Component | Value |
|-----------|-------|
| `X` | 1 |
| `Y` | 2 |
| `Z` | 3 |
| `M` | 4 |

The enumeration uses `std::uint8_t` as its underlying type.

The meaning of individual components is determined by the consuming application.

In particular, `M` is intentionally not assigned a fixed physical meaning. 
It may represent mass, another gravity, or some other application-specific value.

### LatticeCoordinate

`LatticeCoordinate` stores four single-precision floating-point components.

    struct alignas(16) LatticeCoordinate
    {
        float x{};
        float y{};
        float z{};
        float m{};
    };

Each component is initialized to zero by default.

The structure has a fixed size and alignment:

| Property | Value |
|----------|-------|
| Component type | `float` |
| Component count | 4 |
| Size | 16 bytes |
| Alignment | 16 bytes |

These properties are enforced at compile time:

    static_assert(sizeof(LatticeCoordinate) == 16);
    static_assert(alignof(LatticeCoordinate) == 16);

The alignment and layout provide a predictable representation for consumers working 
with arrays, binary data, or SIMD-oriented implementations.

LatticeCoordinate does not perform normalization, coordinate conversion, or mathematical 
operations.

---

## 2. Points

### LatticePoint

`LatticePoint` wraps a `LatticeCoordinate`.

    struct alignas(16) LatticePoint
    {
        LatticeCoordinate coordinate{};
    };

Like `LatticeCoordinate`, it occupies 16 bytes and has 16-byte alignment.

Its purpose is to distinguish a point representation from the underlying coordinate data 
without changing the memory footprint.

Example:

    LatticePoint point{};

    point.coordinate.x = 1.0f;
    point.coordinate.y = 2.0f;
    point.coordinate.z = 3.0f;
    point.coordinate.m = 4.0f;

The current implementation does not define point arithmetic, distance calculations, or 
transformation methods.

Those operations may be supplied by higher-level implementations.

---

## 3. Coordinate and Point Concepts

Lattice uses C++ concepts to describe compatible data representations without requiring 
inheritance from a common base class.

### LatticeCoordinateType

`LatticeCoordinateType<T>` requires a type exposing four members:

- `x`
- `y`
- `z`
- `m`

Each member must have type `float` after removing cv-qualifiers and references.

Example:

    struct MyCoordinate
    {
        float x;
        float y;
        float z;
        float m;
    };

    static_assert(LatticeCoordinateType<MyCoordinate>);

The concept checks the member types, not the physical layout of the structure.

A type satisfying `LatticeCoordinateType` is not necessarily 16 bytes or 16-byte aligned.

Those guarantees apply specifically to `LatticeCoordinate`.

### LatticePointType

`LatticePointType<T>` requires a `coordinate` member whose type 
satisfies `LatticeCoordinateType`.

Example:

    struct MyPoint
    {
        MyCoordinate coordinate;
    };

    static_assert(LatticePointType<MyPoint>);

This allows other JOB components to define their own point structures while retaining a 
common compile-time interface.

---

## 4. Lattice Views

**Header:** `lattice/job_lattice_view.h`

Lattice provides two aliases for `std::span`.

    template <typename T>
    using LatticeView = std::span<T>;

    template <typename T>
    using ConstLatticeView = std::span<const T>;

These views reference contiguous sequences without owning their storage.

They are useful for passing coordinate, point, or scalar buffers between processing components.

Example:

    std::array<LatticeCoordinate, 4> coordinates{};

    LatticeView<LatticeCoordinate> view{coordinates};

    for (auto &coordinate : view)
        coordinate.x = 1.0f;

A lattice view does not allocate, resize, copy, or manage the lifetime of its underlying storage.

The caller must ensure that the referenced memory remains valid for the duration of its use.

---

## 5. Transformation Results

### LatticeTransformResult

**Header:** `lattice/job_lattice_transform_result.h`

`LatticeTransformResult<Status>` provides a common result structure for operations that consume input and produce output.

    template <typename Status>
    struct LatticeTransformResult
    {
        std::size_t inputConsumed{};
        std::size_t outputProduced{};
        Status status{};
    };

Its fields are:

| Field | Description |
|-------|-------------|
| `inputConsumed` | Number of input elements consumed |
| `outputProduced` | Number of output elements produced |
| `status` | Operation-specific result or status |

The status type is supplied by the concrete implementation.

The result structure does not define success, failure, incomplete input, or insufficient output conditions itself.

This allows different codecs and transformation kernels to use their own status representations while reporting progress consistently.

---

## 6. Codec Interface

### LatticeCodec

`LatticeCodec<T>` is a C++ concept that defines a common compile-time interface for encoding, decoding, and validating data.

A conforming codec must provide the following nested types:

| Type | Purpose |
|------|---------|
| `Result` | Result of a codec operation |
| `UnitInput` | Input representation for decoding |
| `UnitOutput` | Output representation for encoding |
| `ScalarInput` | Scalar input representation |
| `ScalarOutput` | Scalar output representation |

It must also provide three static methods:

    T::decode(unitInput, scalarOutput);
    T::encode(scalarInput, unitOutput);
    T::validate(unitInput);

Each operation must return exactly `T::Result`.

### Decode

`decode()` transforms encoded input units into the codec's scalar output representation.

### Encode

`encode()` transforms scalar input into encoded output units.

### Validate

`validate()` examines encoded input using the codec's validation rules.

The concept does not prescribe a particular encoding format, scalar representation, or error-reporting scheme.

It also does not enforce buffer ownership, memory layout, or lossless conversion.

Those properties are defined by the concrete codec.

### Implementation status

`LatticeCodec` is an interface constraint, not a codec implementation.

The reviewed header does not provide a concrete encoding or decoding algorithm.

---

## 7. Kernel Interfaces

The kernel header defines aliases for transformation inputs, outputs, and results.

### LatticeKernelInput

    template <typename T>
    using LatticeKernelInput = LatticeView<const T>;

Represents a read-only view of input elements.

### LatticeKernelOutput

    template <typename T>
    using LatticeKernelOutput = LatticeView<T>;

Represents a mutable view of output elements.

### LatticeKernelResult

    template <typename Status>
    using LatticeKernelResult = LatticeTransformResult<Status>;

Provides the common result representation for kernel operations.

Together, these aliases establish a consistent interface for processing data through caller-owned buffers.

A typical kernel can therefore accept immutable input, write into supplied output storage, and report how much data it consumed and produced.

The kernel header does not currently implement a processing algorithm or define a general kernel execution contract.

---

## 8. Runtime Contracts

The runtime contracts header is currently a placeholder.

Its purpose is to provide a future location for validating invariants that cannot be established through compile-time concepts.

No runtime contract operations are currently defined in the reviewed implementation.

Runtime validation will be introduced as concrete lattice operations establish additional requirements.

---

## 9. Architecture and Design

Lattice separates three concerns.

### Data representation

`LatticeCoordinate` and `LatticePoint` provide fixed-size structures with predictable memory alignment.

The four coordinate components are intentionally general-purpose and do not impose a particular physical or mathematical interpretation.

### Compile-time compatibility

`LatticeCoordinateType`, `LatticePointType`, and `LatticeCodec` describe structural requirements using C++ concepts.

These interfaces allow independently implemented types to participate in common operations without inheritance or virtual dispatch.

### Processing conventions

`LatticeView`, `LatticeKernelInput`, `LatticeKernelOutput`, and `LatticeTransformResult` provide consistent conventions for passing data and reporting progress.

They do not own memory or select a processing backend.

---

## 10. Current Development Status

Pre Alpha