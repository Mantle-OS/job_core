# JOB Core: Binary Serialization

## Overview

The Binary subsystem of JobCore provides serialization and deserialization
of supported C++ values, containers, pointers, and reflected objects into
contiguous byte buffers.

It is built around the same principle used throughout the JOB object system **The compiler is the schema.**

C++26 reflection discovers the members of compatible objects directly from
their C++ declarations. The Binary serializer processes those members without
requiring separate serialization definitions, field registration, or generated
schema files.

The subsystem currently provides:

- Serialization into `std::vector<std::uint8_t>`.
- Deserialization from `std::span<const std::uint8_t>`.
- Recursive processing of supported C++ types.
- Serialization of reflected `BaseObject` types.
- Support for strings, optional values, and containers.
- Support for shared and unique ownership pointers.
- Compile-time rejection of unsupported pointer and container types.
- Integration with the JOB object persistence API.
- Failure reporting through boolean results.

Binary is currently a pre-alpha subsystem.

Its present implementation is intended primarily for persistence and data
exchange between compatible JOB builds. It does not yet define a portable,
versioned binary interchange format.

The implementation resides in the `job::binary` namespace.

---

## 1. Getting Started

**Header:** `binary/job_binary.h`

Include the serializer:

```cpp
#include <job_binary.h>
```

The primary interface is:

```cpp
job::binary::JobBinary
```

`JobBinary` is a non-instantiable class exposing static serialization and
deserialization operations.

### Serialize a Value

```cpp
#include <cstdint>
#include <vector>

std::uint32_t source = 12345;

std::vector<std::uint8_t> buffer;

const bool success =
    job::binary::JobBinary::toBytes(source, buffer);
```

When serialization succeeds, `buffer` contains the encoded representation.

The output buffer is cleared before serialization begins.

If an exception occurs during serialization, the buffer is cleared and
the operation returns `false`.

### Deserialize a Value

```cpp
std::uint32_t restored{};

const bool success =
    job::binary::JobBinary::fromBytes(buffer, restored);
```

On success, `restored` contains the decoded value.

The deserializer requires the entire input buffer to be consumed.

Trailing data causes `fromBytes()` to return `false`.

### Round Trip

```cpp
std::uint64_t source = 0x12345678;

std::vector<std::uint8_t> buffer;

if (!job::binary::JobBinary::toBytes(source, buffer))
    return false;

std::uint64_t restored{};

if (!job::binary::JobBinary::fromBytes(buffer, restored))
    return false;

return source == restored;
```

The serialized representation follows the native C++ representation of the
value and is not guaranteed to be portable between incompatible platforms
or compiler ABIs.

---

## 2. Serializing JOB Objects

Binary integrates directly with the JOB object system.

Objects derived from `job::core::BaseObject` can use the inherited binary
persistence interface.

For example:

```cpp
#include <job_obj.h>

JBaseObj(Settings, app,

    JRW(str, name, "Mantle OS")
    JRW(u32, version, 1)
    JRW(bool, enabled, true)

)
```

The class declaration supplies the object structure.

No additional serialization code is necessary.

### Serialize an Object

```cpp
app::Settings settings;

settings.set_name("Mantle OS");
settings.set_version(2);
settings.set_enabled(true);

std::vector<std::uint8_t> buffer;

if (settings.toBinary(buffer)) {
    // Binary serialization succeeded.
}
```

### Deserialize an Object

```cpp
app::Settings restored;

if (restored.fromBinary(buffer)) {
    // The object was reconstructed successfully.
}
```

The serializer discovers the object's members through C++26 reflection.

It serializes the supported members in the order provided by the JOB
reflection traversal.

The resulting binary representation contains member values, not their
C++ names.

### Ordinary C++ Classes

The JOB class macros are optional.

A manually declared class can also participate in binary persistence:

```cpp
class Configuration : public job::core::BaseObject
{
public:
    std::uint32_t version{1};
    std::string name{"Default"};
};
```

The compiler already knows the member types and their declarations.

JOB Binary uses that information without requiring a separate schema.

---

## 3. The Compiler Is the Schema

Binary serialization uses the reflection infrastructure defined by the
JOB object subsystem.

For compatible objects, the serializer obtains the reflected member list:

```cpp
job::core::reflectedDataMembersV<T>
```

Each member is evaluated using:

```cpp
job::core::isSerializableMember<member>()
```

Members eligible for serialization are processed recursively.

The reflection traversal includes inherited members.

This allows an object hierarchy to participate in persistence without
manually listing fields in every derived class.

### Reflection and Serialization

The relationship is:

```text
C++ Object Declaration
          |
          v
C++26 Reflection
          |
          v
Reflected Data Members
          |
          v
Serialization Member Selection
          |
          v
Recursive Binary Encoding
          |
          v
std::vector<std::uint8_t>
```

Deserialization follows the corresponding recursive structure in reverse.

### No Embedded Schema

The current binary representation does not include:

- C++ type names.
- Member names.
- Reflection metadata.
- Type identifiers.
- Object schema versions.
- Automatic field migration information.

The reader must know the compatible C++ type before decoding the data.

Consequently, changing a class's persistent member layout or types may
invalidate data produced using an earlier definition.

This is a direct consequence of using the compiled C++ structure as the
current binary schema.

---

## 4. Reflection Annotations

The Binary serializer respects the common JOB serialization annotations.

### NoSerialize

Members annotated with `NoSerialize` are excluded.

```cpp
class Configuration : public job::core::BaseObject
{
public:
    std::uint32_t version{1};

    [[=job::core::NoSerialize{}]]
    std::uint32_t runtimeCounter{};
};
```

Here, `version` participates in binary serialization.

`runtimeCounter` does not.

This selection is performed at compile time.

### Signals

Members whose types satisfy the JOB signal concept are also excluded from
serialization.

A class can therefore contain signal members without attempting to encode
their internal connection machinery.

### Other Annotations

`NoReset` and `Required` are defined by the JOB object system.

They do not independently change Binary's member-selection behavior.

`NoReset` concerns reset operations that inspect the annotation.

`Required` supplies metadata for consumers that enforce required-member
semantics.

Binary currently does not perform a separate required-field validation pass.

---

## 5. Supported Types

`JobBinary` uses recursive compile-time type classification to select an
encoding operation.

The current implementation supports the following categories.

| Category | Encoding |
|----------|----------|
| Trivially copyable values | Native object representation |
| `std::string` | Length followed by character bytes |
| `std::optional<T>` | Presence flag followed by optional value |
| `std::shared_ptr<T>` | Presence flag followed by pointed-to value |
| `std::unique_ptr<T>` | Presence flag followed by pointed-to value |
| Supported sequences | Element count followed by elements |
| Supported sets | Element count followed by elements |
| Supported maps | Entry count followed by key/value pairs |
| `BaseObject` types | Recursively reflected serializable members |

Unsupported types are rejected during template instantiation where no
applicable serialization branch exists.

Raw pointers and weak pointers are explicitly unsupported as persistent
values.

### Trivially Copyable Values

For a trivially copyable value, the current implementation copies its
object representation into the output buffer.

Conceptually:

```cpp
appendBytes(
    output,
    reinterpret_cast<const std::uint8_t *>(&value),
    sizeof(value)
);
```

Deserialization reconstructs the representation using `std::memcpy`.

This is efficient for compatible native representations.

However, trivially copyable does not necessarily mean portable or safe as
a general-purpose binary interchange representation.

Types may contain padding, embedded pointers, or implementation-specific
representations.

The current implementation does not distinguish these cases through a
separate wire-safe type concept.

---

## 6. Strings

`std::string` uses a length-prefixed representation.

The encoded structure is:

```text
+----------------------+
| Length: uint64_t     |
+----------------------+
| Character bytes      |
+----------------------+
```

The length indicates the number of bytes in the string.

The character data follows directly.

No null terminator is required in the encoded representation.

Example:

```cpp
std::string source = "Hello JOB";

std::vector<std::uint8_t> buffer;

job::binary::JobBinary::toBytes(source, buffer);
```

During deserialization, the decoder reads the length and verifies that
enough bytes remain before assigning the string.

The string bytes are copied without applying a separate Unicode
transformation.

String encoding and Unicode validation are responsibilities of the
appropriate text-processing subsystem.

The 64-bit length itself currently uses the native representation of
`std::uint64_t`.

---

## 7. Optional Values

`std::optional<T>` is represented using a presence flag.

```text
Optional value
    |
    +-- Present: false
    |
    +-- Present: true
            |
            +-- Encoded T
```

The implementation first writes a `bool` indicating whether the optional
contains a value.

When present, the contained value is serialized recursively.

Example:

```cpp
std::optional<std::uint32_t> source = 42;

std::vector<std::uint8_t> buffer;

job::binary::JobBinary::toBytes(source, buffer);
```

During deserialization:

- A present value is reconstructed using `emplace()`.
- An absent value causes the destination optional to be reset.

The contained type must support the operations required by the recursive
serializer and deserializer.

---

## 8. Smart Pointers

Binary supports owning smart pointers through the JOB object concepts.

Supported ownership categories include:

```cpp
std::shared_ptr<T>
std::unique_ptr<T>
```

### Representation

Owning pointers are encoded as:

```text
Presence flag
      |
      +-- False: no value
      |
      +-- True: encoded pointed-to object
```

The serializer does not encode the actual memory address.

Instead, it recursively serializes the object referenced by the pointer.

### Reconstruction

When deserializing a present pointer, JobBinary constructs a new object.

For shared pointers, it prefers:

```cpp
T::createShared()
```

when a compatible factory is available.

Otherwise, it uses:

```cpp
std::make_shared<T>()
```

For unique pointers, it prefers:

```cpp
T::createUniq()
```

and otherwise uses direct construction when the pointer type permits it.

The reconstructed object is then populated through recursive deserialization.

### Pointer Identity

The current format serializes pointed-to values rather than the identity
or topology of a pointer graph.

If two shared pointers reference the same object, serialization does not
preserve that shared identity.

Deserialization can therefore reconstruct separate objects with equivalent
values.

Cyclic ownership graphs are not supported by a reference-tracking mechanism.

Such graphs can cause unbounded recursive serialization.

### Unsupported Pointers

Raw pointers and weak pointers are explicitly rejected.

```cpp
T *
std::weak_ptr<T>
```

They do not represent independently owned persistent values.

When a reflected class contains a runtime-only pointer member, that member
should be excluded from persistence as appropriate.

---

## 9. Containers

Binary supports container categories recognized by the JOB object concepts
and implemented by the serializer.

### Sequence Containers

Supported sequence containers are encoded using:

```text
Element count: uint64_t
          |
          v
Element 0
Element 1
Element 2
   ...
```

Each element is processed recursively.

Example:

```cpp
std::vector<std::uint32_t> values{
    10, 20, 30, 40
};

std::vector<std::uint8_t> buffer;

job::binary::JobBinary::toBytes(values, buffer);
```

The element count is written before the values.

During deserialization, supported dynamically sized sequences are cleared
and reconstructed.

### Fixed-Size Arrays

Fixed-size arrays also use a serialized element count.

The decoder verifies that the encoded count matches the destination
array's size.

A mismatch causes deserialization to fail.

Example:

```cpp
std::array<float, 4> values{
    1.0f, 2.0f, 3.0f, 4.0f
};
```

The encoded count is four, followed by the four float representations.

### Sets

Supported set containers are encoded using a count followed by individual
elements.

During reconstruction, each decoded element is inserted into the
destination set.

### Maps

Map containers are serialized using an entry count, followed by pairs of
keys and values.

```text
Entry count
     |
     +-- Key 0
     +-- Value 0
     |
     +-- Key 1
     +-- Value 1
     |
     ...
```

Each key and mapped value is processed recursively.

### Container Compatibility

The serializer relies on the operations identified by the JOB container
concepts.

Not every container exposing iterators is necessarily supported for both
serialization and deserialization.

Unsupported container categories produce compile-time errors.

Container ordering follows the iteration order of the concrete C++
container.

For unordered containers, this means the generated binary representation
is not guaranteed to be deterministic across different container states,
implementations, or builds.

---

## 10. Recursive Serialization

`JobBinary` exposes two low-level recursive operations:

```cpp
JobBinary::write(output, value);
JobBinary::read(input, value);
```

The write operation accepts:

```cpp
std::vector<std::uint8_t> &
```

The read operation accepts a mutable reference to:

```cpp
std::span<const std::uint8_t>
```

### Writing

The writer selects the appropriate operation at compile time.

Conceptually:

```text
Value
  |
  +-- Optional
  +-- Owning smart pointer
  +-- String
  +-- Map
  +-- Supported container
  +-- Reflected BaseObject
  +-- Trivially copyable value
```

Nested values are processed recursively.

### Reading

The reader follows the corresponding structure.

For reflected objects, it reads each eligible member in the order provided
by the reflection traversal.

For dynamic containers, it reconstructs their contents.

For owning pointers, it constructs the referenced object before reading
its state.

For trivially copyable values, it copies the required bytes into the
destination representation.

### Byte Consumption

The reader advances its input span as bytes are successfully read.

The public `fromBytes()` operation checks whether the input span is empty
after decoding.

This rejects trailing bytes that do not belong to the requested value.

The implementation does not currently provide a separate schema-header
validation step.

---

## 11. Failure Behavior

The high-level Binary API uses boolean return values.

### Serialization Failure

```cpp
JobBinary::toBytes(value, output);
```

The operation clears the destination before writing.

Exceptions are caught internally.

On failure:

- The operation returns `false`.
- The destination byte vector is cleared.

This prevents callers from receiving a partially serialized output buffer
through the high-level API.

### Deserialization Failure

```cpp
JobBinary::fromBytes(input, value);
```

The operation returns `false` when:

- A decoding operation throws.
- The encoded input is truncated.
- A fixed-size array has an incompatible element count.
- Unconsumed bytes remain after decoding.

Deserialization is not transactional.

The destination object or container may already have been partially modified
when a failure occurs.

Callers requiring an unchanged destination on failure should deserialize
into a temporary compatible object and commit the result only after success.

This is particularly relevant for persistent configuration data and other
state that must not be partially updated.

### Error Reporting

`JobBinary` does not currently expose a structured diagnostic object.

Its high-level operations report success or failure through `bool`.

The inherited `BaseObject` binary interface can set `lastErrorString`
when deserialization fails.

---

## 12. BaseObject Integration

`BaseObject` exposes Binary through its persistence interface.

The principal operations include:

```cpp
object.toBinary(buffer);
object.fromBinary(buffer);
```

The class also provides file-oriented Binary save and load operations.

These methods use the same underlying `JobBinary` implementation.

### Compile-Time Derived Type Discovery

The `BaseObject` interface uses C++ explicit object parameters.

This allows an inherited persistence method to operate on the actual
derived object type.

For example:

```cpp
class Configuration : public job::core::BaseObject
{
public:
    std::uint32_t version{};
    std::string name{};
};
```

Calling:

```cpp
Configuration config;

std::vector<std::uint8_t> buffer;

config.toBinary(buffer);
```

allows the serializer to inspect `Configuration` through compile-time
reflection.

The inherited interface does not require a runtime virtual serialization
method for every derived class.

### Object Runtime State

The full `job::core::Object` type provides runtime facilities including
identity, signal blocking, and connection tracking.

Its runtime-only members are annotated with `NoSerialize`.

Consequently, those fields are excluded from the persistent representation.

The same reflection infrastructure is shared with JSON and YAML persistence.

---

## 13. Binary Representation and Portability

The current Binary implementation uses a native representation.

This is an important architectural boundary.

### Native Scalar Encoding

Trivially copyable values are written using their in-memory object
representations.

The format therefore depends on characteristics such as:

- Endianness.
- Integer and enumeration representation.
- Floating-point representation.
- Boolean representation.
- Type size and alignment.
- Padding within trivially copyable structures.
- Compiler and platform ABI decisions.

For compatible producer and consumer builds, this provides a simple
representation.

It is not sufficient to define a universal binary interchange format.

### Reflected Member Ordering

Reflected objects are serialized by visiting eligible members in their
compiler-discovered order.

Member names and identifiers are not embedded in the output.

The reader must use a compatible declaration and member traversal.

Adding, removing, reordering, or changing persistent member types can
change the expected binary representation.

### No Format Versioning

The current implementation does not define a universal file header,
magic value, schema identifier, or format version.

It also does not implement automatic migration between incompatible C++
object definitions.

Applications requiring long-term persistence should account for these
limitations until a versioning policy is established.

### Binary Is Not a Cross-Platform Wire Protocol

Binary should not currently be treated as a standardized network protocol
or platform-independent archival representation.

A future canonical binary format would require explicit rules for scalar
representations, byte order, schema evolution, and compatibility.

These are separate design decisions from the current reflection-driven
serialization mechanism.

---

## 14. Memory and Performance

The current Binary implementation writes into a dynamic byte vector.

```cpp
std::vector<std::uint8_t>
```

Byte sequences are appended using:

```cpp
output.append_range(
    std::span<const std::uint8_t>{data, size}
);
```

This avoids manually appending individual bytes in the helper.

### Recursive Container Processing

Container elements are currently processed recursively.

For example, a vector of 32-bit integers is represented by its element
count followed by the native representation of each integer.

The serializer does not yet implement a general bulk-copy optimization
for contiguous sequences of wire-safe scalar values.

### Allocation

The output vector manages its own capacity.

The serializer does not currently perform a general encoded-size preflight
or reserve the complete output size before encoding.

Deserialization may allocate storage when reconstructing strings,
containers, and owning pointers.

### Memory Limits

The decoder does not currently implement a comprehensive allocation or
element-count policy for untrusted input.

Encoded container counts use `std::uint64_t`.

A future hardened implementation should validate counts, conversions,
allocation limits, and remaining input capacity before attempting large
reconstruction operations.

---

## 15. Relationship to Other JOB Core Subsystems

Binary is part of the broader JOB Core persistence architecture.

```text
                 C++26 Object
                      |
                      v
                JOB Reflection
                      |
              Serializable Members
                      |
          +-----------+-----------+
          |           |           |
         JSON        YAML       Binary
          |           |           |
          v           v           v
       JSON Text   YAML Text   Byte Buffer
```

The Object subsystem supplies the common reflection machinery and
serialization annotations.

Binary supplies the encoded representation and recursive processing
algorithm.

### Objects

The Object subsystem provides:

- `BaseObject` persistence integration.
- C++26 reflected member traversal.
- Compile-time type classification.
- `NoSerialize` annotations.
- Exclusion of signal members.

See [Object Overview](obj_overview.md).

### JSON and YAML

JSON and YAML use the same underlying reflected object structure but
implement their own format-specific parsing and emission.

See:

- [JSON Overview](json_overview.md)
- [YAML Overview](yaml_overview.md)

The three formats serve different purposes.

JSON and YAML provide human-readable structured representations.

Binary provides a compact, native representation for compatible C++
types and object definitions.

---

## 16. Architecture and Design

### Compile-Time Type Classification

Binary uses C++ concepts and `if constexpr` to select serialization
operations according to the C++ type.

Unsupported categories fail during compilation where the relevant
template is instantiated.

### Reflection-Driven Persistence

Compatible object members are discovered through C++26 reflection.

The object declaration remains authoritative.

There is no separately maintained binary field-registration table.

### Recursive Processing

Nested values, containers, optional values, and owning pointers are
processed recursively.

Each type category contributes its own representation.

### Explicit Ownership

Owning pointers serialize their referenced values.

Raw and weak pointers do not participate in the current persistence
model.

Pointer graph identity is not preserved.

### Caller-Visible Progress Boundary

The public API exposes complete serialization and deserialization
operations through `bool` results.

The recursive reader internally tracks input consumption by advancing
a span.

Unlike Lattice kernels, Binary does not currently expose a public
incremental result containing consumed and produced counts.

### Native Representation

The current implementation prioritizes simple native serialization
over cross-platform wire compatibility.

Portable scalar encoding and schema evolution remain future work.

---

## 17. Current Development Status

**Pre Alpha**
