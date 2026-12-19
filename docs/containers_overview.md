# JOB Core Containers

JOB Core provides a small set of container interfaces and implementations in 
the job::core namespace. Most are convenience wrappers around standard C++ containers. 

JobObjHash is different: it indexes objects by their uid() and manages the lifetime of stored objects according to the pointer type.

For new code, prefer std::vector, std::map, and std::unordered_map unless a JOB-specific API is useful. 
The wrappers are not intended to replace the standard library.

## Container concept

```JobContainer<T>``` is a structural concept requiring:
* value_type, iterator, and const_iterator member types.
* size() convertible to std::size_t and isEmpty() convertible to bool on a const instance.
* begin() and end() on mutable and const instances.
* clear() on a mutable instance.

The concept checks the presence of iteration expressions but does not require particular iterator return types, insertion methods, 
or storage layouts. All four containers described below meet this concept.

Standard-library convenience wrappers

### JobList
```JobList<T>``` provides vector-backed sequence storage with methods including append(), prepend(), insert(), takeAt(), takeFirst(), takeLast(), 
removeAt(), removeFirst(), removeLast(), removeAll(), contains(), indexOf(), reserve(), and resize().

at() checks bounds; operator[] does not. first() and last() require a nonempty list. indexOf() returns size() 
if no matching value is found. Appending is amortized constant time; prepending and insertion/removal away from the end generally
shift elements.

### JobMap

```JobMap<Key, T, Compare>``` provides an ordered key/value container with contains(), find(), at(), operator[], insert(), remove(), and take().
* insert() uses insert_or_assign(): inserting an existing key replaces its value.
* Key-based operator[] inserts a default value when the key is absent.
* take(key) removes and returns the mapped value, throwing std::out_of_range for a missing key.
* The additional positional at(std::size_t) and operator[](std::size_t) return a value by copy, or a default-constructed value 
if the position is outside the container. Positional access traverses the map and is linear in the position.

The positional and key-based overloads can be awkward or ambiguous with integral key types. Normal key operations are logarithmic.

### JobHash

```JobHash<Key, T, Hash>``` provides contains(), find(), checked at(), operator[], insert(), remove(), take(), and reserve(). 
As with JobMap, insert() replaces an existing value through insert_or_assign(); take() removes and returns a mapped value and throws 
for a missing key.
Iteration order is unspecified. Lookup, insertion, and removal are constant time on average, with linear worst-case behavior. 
A custom hash type may be supplied; key equality uses the underlying map's default ```std::equal_to<Key>```.

### JobObjHash
```JobObjHash<Ptr, Hash>``` is a JOB-specific owning container. Rather than accepting a separate key during insertion, 
it obtains the key from the stored object's uid() method. 
It rejects null objects, empty UIDs, and duplicate UIDs. The UID is copied into the map's string key.

The supporting ```Object<T>``` concept requires uid() to be callable on a const object and convertible to std::string_view. 
It does not require inheritance from a particular JOB base class. JobObjectPointer permits raw pointers, ```std::shared_ptr<T>```, 
and ```std::unique_ptr<T>``` JobObjHash additionally checks that the pointed-to object satisfies JobObject.

By default, JobObjHash uses JobSipHash, seeded from the operating system's random source. Construction throws if the hash cannot be seeded. 
For a standard string hash, the library provides:
```JobObjHashFast<std::unique_ptr<MyObject>>``` objects;
```JobObjHashFast<Ptr>``` is an alias for ```JobObjHash<Ptr, std::hash<std::string>>```.

The container provides contains(uid), find(uid), at(uid), insert(pointer), take(uid), remove(uid), clear(), reserve(), 
and standard iteration. It is movable but not copyable.

There is also at(int index), which walks the unordered map and returns nullptr for an invalid position. 
Index-based access is not a stable ordering and is linear in the index; use UID lookup when object identity matters.
