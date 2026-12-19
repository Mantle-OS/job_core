# JOB Core Objects

JOB Core provides a C++26 object system built around compile-time reflection,
typed properties, signals and slots, and automatic serialization.

The design follows one central principle:

**The compiler is the schema.**

An object's C++ declaration defines its structure, types, inheritance,
annotations, and persistent state. JOB Core uses C++26 reflection to discover
that information directly.

There are no external schema files, generated serialization classes, runtime
property registration tables, or separate object descriptions to maintain.

The object system supports three families:

- `BaseObject`: Reflectable objects with JSON, YAML, and Binary persistence.
- `LightObject`: Runtime objects with identity, signals, and connection management.
- `Object`: Runtime objects combining the capabilities of `BaseObject` with
  signals and connection management.

All three can be declared using JOB macros or ordinary C++ class declarations.

## Getting Started

Include the complete object system:

```cpp
#include <job_obj.h>
```

The examples below assume this header is available and use the optional
JOB object grammar aliases.

## Class Macros

JOB provides three macros for declaring object classes.

| Macro | Base Class | Copy / Move | Persistence | Signals |
|-------|------------|-------------|-------------|---------|
| `JBaseObj` | `BaseObject` | Supported | Yes | No runtime connection infrastructure |
| `JLightObj` | `LightObject` | Deleted | No | Yes |
| `JObj` | `Object` | Deleted | Yes | Yes |

Each macro generates:

- The class declaration and selected base class.
- Default constructor and virtual destructor override.
- Explicit copy and move policies.
- `Ptr`, `WPtr`, and `UPtr` aliases.
- `createShared()` and `createUniq()` factories.
- A compile-time assertion against the corresponding JOB object concept.

### Base Objects

Use `JBaseObj` for persistent data and configuration objects.

```cpp
JBaseObj(Settings, app,

    JRW(str, name, "Mantle OS")
    JRW(u32, version, 1)
    JRW_REQ(bool, enabled, true)

)
```

The macro declares `app::Settings`, derived from `job::core::BaseObject`.

```cpp
app::Settings settings;

settings.set_name("Mantle");
settings.set_version(2);

auto name = settings.get_name();
auto version = settings.get_version();

settings.reset_name();
```

The compiler discovers the reflected members and their types.

The same object can participate in JSON, YAML, and Binary persistence without
additional field-registration code.

### Lightweight Runtime Objects

Use `JLightObj` when an object needs runtime identity, signals, and connection
management but does not require the `BaseObject` persistence interface.

```cpp
JLightObj(Worker, app,

    JRW_EMIT(u32, progress, 0)

public:
    void handleStart()
    {
        set_progress(0);
    }

)
```

```cpp
auto worker = app::Worker::createShared();

worker->set_progress(25);

auto id = worker->uid();
```

A lightweight object is non-copyable and non-movable.

Its runtime identity remains associated with the constructed object instance.

### Full Objects

Use `JObj` when an object requires both persistence and runtime facilities.

```cpp
JObj(Device, app,

    JRW(str, name, "Unknown")
    JRW_EMIT(bool, online, false)
    JRW(u32, revision, 1)

public:
    void handleActivate()
    {
        set_online(true);
    }

)
```

```cpp
auto device = app::Device::createShared();

device->set_name("Device A");
device->set_online(true);

std::string json;
device->toJobJson(json);
```

`Object` inherits from `BaseObject` and provides its own runtime identity,
signal blocking, and connection management.

`Object` and `LightObject` are separate inheritance families.

## Property Macros

JOB properties are ordinary C++ members with generated accessors and optional
change signals.

The compiler sees real C++ data members. Reflection does not require a runtime
property registry.

### Read / Write Properties

```cpp
JRW(type, name, defaultValue)
```

Example:

```cpp
JRW(u32, count, 0)
```

Generated interface:

```cpp
get_count();
set_count(value);
reset_count();
```

The setter changes the stored value only when it differs from the current
value.

### Read / Write with Change Notifications

```cpp
JRW_EMIT(type, name, defaultValue)
```

Example:

```cpp
JRW_EMIT(u32, temperature, 0)
```

Generated interface:

```cpp
get_temperature();
set_temperature(value);
reset_temperature();

temperatureChanged;
```

The generated signal has type:

```cpp
job::core::Signal<const u32 &>
```

Changing the property emits the signal after updating the backing member.

Assigning an equal value does not emit a notification.

### Read-Only Properties

```cpp
JRO(type, name, defaultValue)
JRO_EMIT(type, name, defaultValue)
```

These expose public getters while keeping setters and reset methods protected.

They are useful when external code may inspect a value but only the object
implementation should update it.

```cpp
JRO_EMIT(u32, status, 0)
```

The generated `statusChanged` signal remains public.

### Constant-Style Properties

```cpp
JCONST(type, name, defaultValue)
```

Example:

```cpp
JCONST(u32, protocolVersion, 1)
```

This exposes a public getter without generating setter or reset methods.

The backing member is not declared C++ `const`; the macro restricts its
generated public modification interface.

### Required Properties

Add `_REQ` to declare a property with the `Required` reflection annotation.

```cpp
JRW_REQ(str, name, "")
JRW_EMIT_REQ(bool, enabled, false)

JRO_REQ(u32, status, 0)
JRO_EMIT_REQ(u32, progress, 0)

JCONST_REQ(u32, version, 1)
```

`Required` is compiler-visible metadata on the backing member.

The annotation itself does not perform runtime validation. Enforcement depends
on the consumer inspecting that annotation.

### Property Reference

| Macro | Getter | Setter | Signal | Required |
|-------|--------|--------|--------|----------|
| `JRW` | Public | Public | No | No |
| `JRW_EMIT` | Public | Public | Yes | No |
| `JRW_REQ` | Public | Public | No | Yes |
| `JRW_EMIT_REQ` | Public | Public | Yes | Yes |
| `JRO` | Public | Protected | No | No |
| `JRO_EMIT` | Public | Protected | Yes | No |
| `JRO_REQ` | Public | Protected | No | Yes |
| `JRO_EMIT_REQ` | Public | Protected | Yes | Yes |
| `JCONST` | Public | None | No | No |
| `JCONST_REQ` | Public | None | No | Yes |

## Pointer Properties

JOB provides ownership-aware property macros for shared, weak, and unique
pointers.

### Shared Pointers

```cpp
JPTR_RW(type, name)
JPTR_RO(type, name)
JPTR_CONST(type, name)
```

Example:

```cpp
JObj(Controller, app,

    JPTR_RW(Device, device)

)
```

```cpp
auto controller = app::Controller::createShared();

controller->init_device();

const auto &device = controller->get_device();
```

Shared-pointer initialization uses the target type's `createShared()` factory.

`JPTR_RW` and `JPTR_RO` use C++26 contracts requiring a non-null pointer
when their setters are called.

The property itself is initially empty until initialized.

### Weak Pointers

```cpp
JWPTR_RW(type, name)
JWPTR_RO(type, name)
JWPTR_CONST(type, name)
```

Example:

```cpp
JWPTR_RW(Device, observedDevice)
```

Weak pointers provide non-owning references.

```cpp
auto device = object.get_observedDevice().lock();

if (device) {
    // The referenced object is still alive.
}
```

Weak references can expire independently of the containing object.

Weak pointers are not supported as persistent pointer values by the current
serialization model.

### Unique Pointers

```cpp
JUPTR_RW(type, name)
JUPTR_RO(type, name)
JUPTR_CONST(type, name)
```

Example:

```cpp
JUPTR_RW(Device, device)
```

```cpp
auto device = app::Device::createUniq();

controller.set_device(std::move(device));
```

Unique-pointer setters transfer ownership.

Factory-based initialization uses the target type's `createUniq()` method.

`JUPTR_RO` requires a non-null pointer when its protected setter is called.
`JUPTR_RW` permits an empty pointer.

### Pointer Access Policies

| Suffix | Getter | Setter | Factory Initialization |
|--------|--------|--------|------------------------|
| `RW` | Public | Public | Public for owning pointers |
| `RO` | Public | Protected | Protected for owning pointers |
| `CONST` | Public | None | Protected for owning pointers |

The weak-pointer family does not generate factory initializers.

## JSON Properties

JSON properties store JSON text while exposing typed conversion methods.

They use `job::json::JobJson` internally.

### Read / Write JSON

```cpp
JJSONRW(type, name, defaultValue)
```

Example:

```cpp
JBaseObj(Configuration, app,

    JJSONRW(str, document, "{}")

)
```

A JSON-backed property provides ordinary accessors:

```cpp
config.get_document();
config.set_document("{}");
config.reset_document();
```

It also provides typed conversion methods:

```cpp
config.read_document(value);
config.write_document(value);
```

For example, given a compatible JSON-serializable type:

```cpp
app::Settings settings;

config.write_document(settings);
config.read_document(settings);
```

`write_document()` serializes the value into the backing JSON text.

`read_document()` parses the stored JSON text into the supplied destination.

Both return `bool` to report conversion success.

### Read-Only and Constant JSON Properties

```cpp
JJSONRO(type, name, defaultValue)
JJSONCONST(type, name, defaultValue)
```

`JJSONRO` exposes typed reading publicly while keeping typed writing and
ordinary mutation protected.

`JJSONCONST` exposes typed reading without generating mutation methods.

Required variants are also available:

```cpp
JJSONRW_REQ(type, name, defaultValue)
JJSONRO_REQ(type, name, defaultValue)
JJSONCONST_REQ(type, name, defaultValue)
```

JSON properties are ordinary reflected members.

If their backing storage is a string, persistence of the containing object
stores that string. It does not automatically merge the embedded JSON document
into the containing object's JSON structure.

## Signals and Slots

`LightObject` and `Object` provide runtime infrastructure for connecting
signals to receivers.

Signals are declared using `job::core::Signal<Args...>`.

The property `_EMIT` macros generate signals automatically.

For example:

```cpp
JLightObj(Sender, app,

    JRW_EMIT(u32, value, 0)

)

JLightObj(Receiver, app,

public:
    void handleValue(const u32 &value)
    {
        // Process the received value.
    }

)
```

The signal system supports compile-time member-based connections.

```cpp
app::Sender sender;
app::Receiver receiver;

auto connection =
    job::core::connect<
        &app::Sender::valueChanged,
        &app::Receiver::handleValue
    >(sender, receiver);
```

```cpp
sender.set_value(42);
```

The generated `valueChanged` signal emits when the property changes.

The connection API validates compatible member functions at compile time.

### Connection Flags

Connections support:

- `None`: Ordinary connection behavior.
- `Unique`: Reject an equivalent receiver/slot connection.
- `SingleShot`: Disconnect when the callback is claimed for its first invocation.

Connections are represented by `job::core::Connection` handles.

Handles share connection state, allowing disconnection through any copied
handle.

### Connection Lifetime

Connected receivers register connection handles.

When an `Object` or `LightObject` is destroyed, it disconnects its registered
incoming connections.

Signals maintain immutable connection snapshots for callback dispatch.

Concurrent destruction and callback execution still require application-level
lifetime coordination. Disconnection does not wait for already-running
callbacks to finish.

### Signal Blocking

Runtime objects provide:

```cpp
object.blockSignals(true);
object.signalsBlocked();
object.blockSignals(false);
```

`blockSignals()` returns the previous blocking state.

Signal blocking applies to emissions from a sender whose signal has been bound
to its blocking state.

It does not prevent that object from receiving signals emitted by other
objects.

## Reflection Annotations

JOB uses C++26 annotations to attach metadata directly to reflected members.

Three annotations are currently defined.

```cpp
struct NoSerialize {};
struct NoReset {};
struct Required {};
```

### NoSerialize

```cpp
[[=job::core::NoSerialize{}]]
```

Excludes a member from the common serialization member selection.

For example:

```cpp
[[=job::core::NoSerialize{}]]
int runtimeCounter{};
```

### NoReset

```cpp
[[=job::core::NoReset{}]]
```

Marks a member for exclusion by reset operations that inspect this annotation.

It does not modify the behavior of the individual `reset_*()` methods
generated by the property macros.

### Required

```cpp
[[=job::core::Required{}]]
```

Marks a reflected member as required metadata.

The `_REQ` property macros apply this annotation automatically.

### Compile-Time Inspection

The annotation helpers are:

```cpp
job::core::hasAnnotation<Annotation>(member);
job::core::hasNoSerializeAnnotation(member);
job::core::hasNoResetAnnotation(member);
job::core::hasRequiredAnnotation(member);
```

These are `consteval` operations over `std::meta::info`.

Reflection metadata is inspected by the compiler rather than maintained in
a runtime registry.

## Object Grammar

JOB provides optional aliases for commonly used C++ types.

```cpp
i8   i16   i32   i64
u8   u16   u32   u64

usize
byte
bytes

str
str_view

opt<T>

Ptr<T>
WPtr<T>
UPtr<T>

vec<T>
list<T>
array<T, N>
linklist<T>

set<T>
uset<T>
map<K, V>
umap<K, V>
```

For example:

```cpp
JBaseObj(Data, app,

    JRW(str, title, "")
    JRW(vec<u32>, values, {})
    JRW(opt<u64>, identifier, std::nullopt)

)
```

These aliases refer to standard C++ types, not distinct wrapper types.

In particular, `list<T>` aliases `std::vector<T>`, while `linklist<T>`
aliases `std::list<T>`.

The grammar also provides fixed-size byte-array aliases for selected binary
values, including `pub_key`, `pri_key`, `hash`, `signature`, and `salt`.

These aliases are a convenience for object declarations and should not be
treated as substitutes for domain-specific types.

## The Compiler Is the Schema

The macros are convenient declaration tools, but they are not the schema.

**The C++ types themselves are the schema.**

JOB Core uses compile-time reflection to discover:

- Data members and their C++ types.
- Inherited data members.
- Member functions.
- Reflection annotations.
- Compile-time signal/slot candidates.

The reflection machinery recursively traverses the object hierarchy and
exposes compile-time member collections.

Serialization uses those reflected members and applies its selection rules,
including exclusion of signal members and `NoSerialize` members.

This means ordinary C++ declarations can also participate in the object
system.

```cpp
class Settings : public job::core::BaseObject
{
public:
    std::string name = "Mantle OS";
    std::uint32_t version = 1;
};
```

No class macro is necessary.

There is no need to separately register `name` or `version` with the
serialization system.

The compiler already knows they exist.

## Persistence

`BaseObject` and its derived classes expose persistence operations for:

- JSON
- YAML
- Binary

For example:

```cpp
app::Settings settings;

settings.set_name("Mantle OS");

std::string json;

if (settings.toJobJson(json)) {
    // JSON serialization succeeded.
}
```

Deserialization is available through the corresponding `fromJobJson()`
operation.

Equivalent APIs exist for YAML and Binary, along with file-oriented
save/load operations.

The persistence implementations use the reflected C++ object structure.

Runtime-only fields in `Object`, including its UID, signal-blocking state,
mutex, and registered connections, are excluded from serialization through
`NoSerialize` annotations.

### Binary Representation

Binary serialization writes supported members recursively using the
compiler-discovered member order.

The current format uses native representations for trivially copyable leaf
values and length-prefixed representations for strings and containers.

It does not embed a separate schema or preserve shared-pointer graph identity.

Binary data must therefore be decoded using a compatible C++ schema and
platform representation.

See `binary_overview.md` for the binary encoding rules and limitations.

## Design Summary

JOB Core follows several principles:

**The compiler is the schema.**

C++26 reflection supplies member structure and metadata directly from C++.

**Ordinary C++ objects remain ordinary C++ objects.**

Properties are real data members. Signals are typed members. Object behavior
is implemented using normal C++ inheritance, templates, and functions.

**Macros reduce repetition without replacing the type system.**

Class, property, pointer, and JSON macros generate conventional C++ declarations
that are checked and reflected by the compiler.

**Runtime identity and persistence are separate concerns.**

`LightObject` provides runtime behavior without persistence inheritance.
`BaseObject` provides persistence without runtime signal management.
`Object` combines the two capabilities.

**Serialization follows the declared object structure.**

JSON, YAML, and Binary use the common reflection model rather than independent
field-registration systems.

The result is a C++26 object system in which the source declaration remains
the authoritative definition of the object.