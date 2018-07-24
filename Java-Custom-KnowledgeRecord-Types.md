Madara's [`KnowledgeBase`](https://static.javadoc.io/ai.madara/madara/3.2.3/ai/madara/knowledge/KnowledgeBase.html) and [`KnowledgeRecord`](https://static.javadoc.io/ai.madara/madara/3.2.3/ai/madara/knowledge/KnowledgeRecord.html) support several useful types natively: integers, doubles, vectors of both, strings, and blobs. Where appropriate, it is best to use those types. They will be accessible by any `KnowledgeBase`, and a variety of useful functions will work with them, including overloaded math operators and indexing operations. For types which cannot easily be represented by those native types, `KnowledgeRecord`, and thus `KnowledgeBase`, can store an [`Any`](https://madara.readthedocs.io/en/latest/d6/dde/classmadara_1_1knowledge_1_1Any.html) type, provided by Madara, which can in turn store custom types directly.

Table of Contents
=================

   * [Supported Types](#supported-types)
   * [The `Any` Class](#the-any-class)
   * [Manipulating `Any` Objects](#manipulating-any-objects)
   * [`Any` with `KnowledgeRecord` and `KnowledgeBase`](#any-with-knowledgerecord-and-knowledgebase)

# Supported Types

To be supported by `Any` a type must be implemented in C++ and be default constructible, copy constructible, and support serialization via the [Cereal Library](https://github.com/USCiLab/cereal). This includes all STL container types and primitive types. Note for Shield AI developers: any type which supports the internal "BufferedStore" class will also support `Any`.

To be used from Java, a custom type must be [registered within C++ code](Custom-KnowledgeRecord-Types#type-registration), or with the predefined `register*` functions provided in the Java port for various commonly used types.

## Loading External Types

Custom types may only be defined in C++, but can be made available to Java via a [shared library](Custom-KnowledgeRecord-Types#packaging-custom-types). To load a shared library, use the `System.LoadLibrary()` call. To ensure successful linking, ensure `libMADARA.so` is loaded first. For example:

```
public static void main (...)
{
  System.loadLibrary("MADARA"); // note that "lib" and ".so" are omitted
  System.loadLibrary("datatypes"); // replace with your library's name

  ...
}
```

# The `Any` Class

The Java port provides a version of the C++ implementation of `Any`. To create an `Any`, construct it with the name of a registered class:

```
/**** C++ code ****/
struct Point {
  double x, y, z;
};
// Some details omitted, see C++ version documentation for more.

// Register the above
Any::register_type<Point>("point");
/**** Java code ****/
// Register C++ type std::map<std::string, std::string> with tag "smap"
Any.registerStringToStringMap("smap");

Any point = new Any("point");
Any map = new Any("smap");
```

These `Any` objects now hold ownership of a default constructed C++ object. When you are finished with an `Any`, call its `free()` method to destruct that object, and free its memory. A Java `Any` object will call `free()` automatically from its `finalize()` method when garbage collected, but this should not be relied upon. GC in Java is non-deterministic, and might not manage the `Any` object properly since it will only be aware of the relatively small Java object itself, not the arbitrarily large C++ object it owns.

# Manipulating `Any` Objects

To access fields and contained elements of the held object, `Any` provides several methods. To access a field, use the `ref()` method, with the name of the field as a string:

```
AnyRef xref = point.ref("x");
```

The `AnyRef` acts much like `Any` itself, and has most of the same methods, but doesn't own the object it points to. It also does not extend the lifetime of that object. It acts like a C pointer. If the `Any` it was constructed from is destroyed, it will be left dangling, so be careful keeping these objects long-term.

You can modify the data held by the C++ object pointed to by an `AnyRef` using the `assign()` method:

```
xref.assign(2);
point.ref("y").assign(3.5);
```

An `AnyRef` (or `Any` itself) can be converted to various types, the ones supported natively by `KnowledgeRecord`. Typically, you'll use `to_integer()`, `to_double()`, or `to_string()`:

```
double x = xref.to_double(); // == 2
double y = point.ref("y").to_double(); // == 3.5
```

You can use the `at()` method to access elements of the held type, if it supports indexing by integer or string:

```
AnyRef fooRef = map.at("foo"); // Creates a new entry in the map
map.at("bar").assign("world");
fooRef.assign("hello");
String foo = fooRef.to_string(); // == "Hello"
String bar = map.at("bar").to_string(); // == "World"
```

You can also call `size()` to call that method on the held object, if it supports it, and `list_fields()` to get a list of field names supported by `ref()`.

# `Any` with `KnowledgeRecord` and `KnowledgeBase`

You can store `Any` within `KnowledgeRecord`, and in turn into `KnowledgeBase`. To store an `Any` in a `KnowledgeRecord`, simply construct the record with the `Any` object:

```
KnowledgeRecord pointRecord = new KnowledgeRecord(point);
```

If you have a `KnowledgeRecord`, you can get its contents as an `Any` using the `to_any()` method:

```
Any p = pointRecord.to_any();
```

This will work on any `KnowledgeRecord`. If it contains an `Any`, you will get a copy of it. If it doesn't, you will get a copy of the stored data held within a new `Any`. To access that data, be sure to register the appropriate types using the `Any.register*` static methods.

You can store an `Any` into a `KnowledgeBase` using the `set()` method:

```
KnowledgeBase kb = new KnowledgeBase;
kb.set("pointKey", point);
```

To get an `Any` from the `KnowledgeBase`, use the `get()` method to retrieve a `KnowledgeRecord` as usual, then call `to_any()` on it.