# JOB Core: YAML

## Overview

The YAML subsystem provides serialization and deserialization of C++ objects using C++26 reflection, concepts, and compile-time type dispatch.

It supports YAML 1.2-oriented syntax, including block and flow collections, quoted and plain scalars, anchors, aliases, tags, and multiline block scalars.

The implementation is designed around several complementary capabilities:

- Parsing YAML into an explicit node tree.
- Converting YAML nodes into reflected C++ objects and containers.
- Serializing C++ objects and containers into YAML.
- Processing YAML through event-driven destinations.
- Converting and validating individual scalar values.
- Preserving source-backed scalar text when transformation is unnecessary.
- Reporting structured parsing diagnostics.

All YAML components reside in the `job::yaml` namespace.

The subsystem uses JOB Core's reflection and serialization annotations to discover C++ members without requiring a YAML-specific base class or runtime registration system.

---

## 1. Public Interface

`JobYaml` provides the primary interface for YAML operations.

### Serialization

```cpp
std::string output;

const bool success = JobYaml::toString(object, output);
```

Serialization can also target any output sink satisfying `YamlOutputSink`.

```cpp
const bool success = JobYaml::emit(object, sink);
```

The output sink must support appending string views and individual characters.

`toString()` clears its output string before writing.

Serialization failure can leave partially written output.

### Deserialization

```cpp
MyObject object{};

const bool success = JobYaml::fromString(source, object);
```

The public interface supports reflected JOB objects, supported containers, optional values, owning smart pointers, and `YamlNode`.

For reflected objects and containers, deserialization generally proceeds through an intermediate YAML node tree before converting values into the requested C++ representation.

The lower-level parser also supports direct event-driven destinations.

### Scalar conversion

Individual scalar values can be assigned or validated independently of document parsing.

```cpp
int value{};

JobYaml::assign(value, "42");

const bool valid = JobYaml::validate<int>("42");
```

Reflected object members can also be assigned or validated by name.

These operations perform scalar conversion rather than parsing complete YAML documents.

---

## 2. YAML Value Model

The subsystem uses C++ concepts to classify supported values.

These include:

- Strings and string views.
- Boolean values.
- Signed and unsigned integers.
- Floating-point values.
- Enumerations.
- Optional values.
- Shared and unique pointers.
- Sequence and mapping containers.
- Reflected C++ objects.

Raw and weak pointers are excluded from persistent object serialization.

The public conversion layer uses JOB Core's container concepts to select the appropriate reconstruction strategy.

### Scalars

YAML scalars are interpreted according to their destination type and, where appropriate, their textual representation.

The scalar kernel recognizes:

| Category | Examples |
|----------|----------|
| Null | `null`, `Null`, `NULL`, `~` |
| Boolean | `true`, `false`, `TRUE`, `FALSE` |
| Integer | `42`, `-12`, `0xFF`, `0o77` |
| Floating point | `3.14`, `1.5e3`, `.inf`, `.nan` |
| String | Ordinary scalar text |

Numeric conversion uses `std::from_chars`.

Serialization uses `std::to_chars`.

These conversions avoid locale-dependent numeric formatting.

---

## 3. YAML Node Representation

`YamlNode` provides a general-purpose representation of parsed YAML values.

It supports four node categories:

| Type | Representation |
|------|----------------|
| Null | Empty/null value |
| Scalar | Text value |
| Mapping | Ordered collection of key/value entries |
| Sequence | Ordered collection of nodes |

Mappings and sequences can contain nested nodes recursively.

### Mapping and sequence storage

Mappings preserve entry order and own their keys.

The node representation permits duplicate mapping keys. Member lookup returns the first matching entry.

Sequences preserve their element order.

Nodes can be constructed and modified through `YamlNode` directly or through the convenience methods provided by `JobYaml`.

### Scalar ownership

Scalars support two storage modes:

- **Owned:** Text is stored in a `std::string`.
- **Borrowed:** Text references existing storage through `std::string_view`.

A scalar can therefore reference its original YAML source without allocating another string.

The const scalar accessor returns a view into the current storage.

Mutable scalar access materializes borrowed text into owned storage before returning a modifiable string.

Borrowed scalar views require the underlying source to remain alive.

Copying a node containing borrowed scalar data does not automatically take ownership of that data.

---

## 4. Parsing Architecture

The YAML parser separates lexical recognition, document structure, scalar decoding, and destination construction.

The general processing model is:

```text
YAML source
    |
    v
Lexer
    |
    v
Structural parser
    |
    +-- Indentation tracking
    +-- Flow collection parsing
    +-- Scalar decoding
    +-- Anchor and alias handling
    +-- Diagnostic reporting
    |
    v
Parse destination
    |
    +-- YAML node tree
    |
    +-- Reflected C++ objects
    |
    +-- Custom event consumers
```

### Lexical analysis

The lexer operates on a non-owning source view.

It recognizes:

- Scalars and scalar styles.
- Mapping and sequence indicators.
- Indentation and line breaks.
- Flow collection delimiters.
- Anchors, aliases, and tags.
- Document boundaries and directives.
- Comments.
- Literal and folded block scalar indicators.

Lexemes retain references to the original source rather than allocating separate token strings.

### Indentation

Block structure is tracked through a bounded indentation stack.

Indentation levels must increase when entering nested blocks and return to established levels when leaving them.

The indentation stack has a capacity of 64 levels.

The parser and its destination implementations also use bounded structural frame storage.

### Flow collections

The parser supports inline collections such as:

```yaml
numbers: [1, 2, 3]
settings: {enabled: true, count: 4}
```

Flow collections can contain nested mappings and sequences.

### Documents

The parser recognizes YAML document markers and directives.

It handles a single document per public parse invocation rather than providing a multi-document streaming interface.

Directive handling is primarily structural and does not implement a complete YAML schema or tag-resolution system.

---

## 5. Scalar Decoding

The YAML implementation distinguishes scalar syntax from scalar interpretation.

Supported ordinary scalar styles are:

- Plain.
- Single quoted.
- Double quoted.

Literal and folded block scalars are handled separately.

### Plain scalars

Plain scalars can borrow their text directly from the original source.

For example:

```yaml
name: Joseph
```

The scalar text does not require decoding.

### Quoted scalars

Single-quoted scalars support doubled quotation marks.

```yaml
message: 'It''s working'
```

Double-quoted scalars support YAML escape sequences.

```yaml
message: "Hello\nWorld"
```

Quoted scalars without transformations can borrow their content directly from the source.

Scalars requiring escape decoding or another transformation use owned storage.

The ordinary scalar decoder does not independently implement every YAML multiline quoted-scalar folding rule.

### Unicode escapes

The implementation supports YAML escape forms including:

- Short character escapes.
- `\xXX`
- `\uXXXX`
- `\UXXXXXXXX`

Decoded Unicode scalar values are encoded as UTF-8.

Surrogate code points and values beyond U+10FFFF are rejected during Unicode escape processing.

Unescaped source bytes are not independently subjected to complete UTF-8 validation.

---

## 6. Block Scalars

YAML literal and folded block scalars are supported.

### Literal scalars

Literal scalars preserve line breaks.

```yaml
message: |
  First line
  Second line
```

### Folded scalars

Folded scalars join ordinary consecutive lines while preserving relevant paragraph and indentation boundaries.

```yaml
message: >
  This text
  becomes one line.
```

### Indentation and chomping

The decoder supports automatic and explicit indentation indicators.

It also supports the three YAML chomping modes:

| Mode | Indicator | Behavior |
|------|-----------|----------|
| Clip | Default | Preserve one trailing line break when present |
| Strip | `-` | Remove trailing line breaks |
| Keep | `+` | Preserve trailing line breaks |

Block scalar decoding normalizes line endings and produces owned, transformed text.

---

## 7. Anchors and Aliases

The parser supports YAML anchors and aliases.

```yaml
defaults: &settings
  enabled: true
  count: 4

primary: *settings
```

Anchors are registered by name and associated with source ranges after their corresponding nodes have been parsed.

Aliases resolve those references by replaying the anchored source into the current destination.

This approach does not require a permanent secondary tree containing every anchored value.

### Anchor handling

The anchor table tracks:

- Anchor name.
- Source range.
- Indentation.
- Completion state.

Anchors are scoped to the current document.

The current implementation rejects duplicate anchor names and references to anchors that have not been completed.

### Alias expansion

An alias stack tracks active expansions.

Reusing an alias already present on the active stack is rejected to prevent recursive expansion.

Repeated alias references may require repeated parsing of the referenced source.

The resulting node representation contains expanded values rather than retaining aliases as independent node types.

---

## 8. C++26 Reflection

YAML object conversion uses the same reflection infrastructure as the other JOB Core serialization facilities.

Reflected data members are discovered at compile time.

Member names are obtained through C++26 reflection, and JOB Core serialization annotations determine which members participate.

For example, a reflected object with members such as:

```cpp
struct Settings
{
    std::string name;
    int count{};
    bool enabled{};
};
```

can be mapped to YAML keys corresponding to its member names, subject to the applicable JOB Core reflection requirements.

The conversion layer does not require manually registering each member or implementing a serialization interface on every class.

### Containers

Supported sequence containers are represented as YAML sequences.

Maps use sequences of two-element key/value entries.

For example:

```yaml
- [1, "one"]
- [2, "two"]
```

This preserves the ability to represent typed map keys rather than restricting all keys to YAML mapping strings.

During deserialization:

- Fixed sequences require matching element counts.
- Dynamic push-back sequences are cleared and rebuilt.
- Insert-based sequences are cleared and rebuilt.
- Maps are cleared and reconstructed from key/value entries.

Reflected object members missing from the input remain unchanged.

The public object conversion path does not require every supported type to have a corresponding dedicated parser implementation.

---

## 9. YAML Serialization

The emitter supports scalar serialization and recursive YAML node output.

Node mappings and sequences are emitted in block style using indentation.

Empty collections are represented using:

```yaml
{}
```

or:

```yaml
[]
```

Strings are emitted using double-quoted YAML syntax with appropriate escaping.

Nonfinite floating-point values are supported through YAML's `.inf`, `-.inf`, and `.nan` representations.

### Typed object serialization

The public `JobYaml` interface converts reflected objects and supported containers into a YAML node representation before emitting them.

Consequently, numeric and boolean members serialized through this path may appear as quoted scalar text.

For example:

```yaml
count: "42"
enabled: "true"
```

The corresponding typed deserializer can convert these strings back into their C++ types.

General-purpose YAML consumers will interpret those quoted scalars as strings.

This is a characteristic of the current node-based serialization path.

---

## 10. Destinations and Events

The parser communicates with destinations through an event-oriented interface.

Events include:

- Null values.
- Borrowed and owned scalars.
- Borrowed and owned mapping keys.
- Beginning and ending mappings.
- Beginning and ending sequences.

The node destination constructs a recursive `YamlNode` tree.

The object destination can populate supported reflected objects and sequences directly, without first constructing a node tree.

Additional adapters provide scalar assignment, reflected-member assignment, validation, and event forwarding.

These interfaces are intentionally distinct. They do not all support identical C++ destination categories.

---

## 11. Diagnostics

The parser provides structured diagnostics through `YamlDiagnostic`.

Diagnostics include:

- Error category.
- Source range.
- Byte offset.
- Line and column.
- Human-readable message.

Supported error categories include invalid indentation, unexpected tokens, malformed scalars, invalid anchors or aliases, invalid directives, malformed collections, and destination rejection.

Line and column numbers are one-based.

Source offsets are zero-based.

Columns count bytes rather than decoded Unicode characters.

The parser generally preserves the first recorded error.

The public `JobYaml::fromString()` returns a boolean result. Applications requiring direct access to parser diagnostics can use the lower-level parsing interface.

---

## 12. Ownership and Failure Behavior

The YAML implementation uses source-backed views and avoids unnecessary copying during lexical analysis and simple scalar decoding.

It is not universally allocation-free.

Allocations may occur when:

- Decoding escaped or block scalars.
- Constructing YAML node trees.
- Copying mapping keys.
- Expanding containers.
- Constructing owning smart pointers.
- Growing output buffers.

Borrowed scalar values remain dependent on the lifetime of the original source.

### Parsing failures

Parsing and typed object conversion are not transactional.

A destination may be partially modified before an error occurs.

Applications requiring rollback should deserialize into a temporary object and commit it only after successful completion.

### Serialization failures

Serialization writes incrementally into its output sink.

A failure can leave partial YAML output.

The output-sink interface does not provide a separate write-error reporting mechanism.

---

## 13. Build and Integration

The YAML implementation is primarily header-based and uses C++26 templates, reflection, contracts, and other modern language facilities.

It is currently packaged through the compiled JobCore library.

The implementation translation unit does not contain additional YAML algorithms.

This packaging decision avoids exposing the full C++26 requirements through a standalone header-only CMake INTERFACE target, which would affect downstream dependencies such as Qt.

A return to header-only packaging may be considered once the surrounding dependency graph can safely support those requirements.

Applications directly instantiating the YAML templates still require compatible C++26 compiler support.

---

## 14. Current Development Status

**Pre Alpha**

The subsystem currently provides:

- YAML lexical and structural parsing.
- Block and flow collections.
- Plain, quoted, literal, and folded scalars.
- Scalar conversion and Unicode escape decoding.
- Anchors and aliases with recursive-expansion protection.
- Source-backed and owned scalar storage.
- YAML node construction and serialization.
- C++26 reflection-based object conversion.
- Supported sequence and map container conversion.
- Optional and owning-pointer reconstruction.
- Event-oriented parser destinations.
- Structured diagnostics.

The implementation has an existing test suite.

Current limitations include incomplete coverage of the full YAML specification, incomplete raw UTF-8 validation, nontransactional destination mutation, restricted tag and directive interpretation, and differences between the supported categories of individual parser destinations.

The subsystem is intended to provide a practical, reflection-aware YAML facility for JOB Core rather than requiring every consumer to depend on an external YAML object model or runtime serialization registry.