## Logical layer

1. Data model is defined the RNTupleModel class. The data model is a collection of serializable C++ types with associated names, similar to branches in a TTree. The data model can contain (nested) collection, e.g., a type can be `std::vector<std::vector<float>>`.

2. Each serializable type is represented by a **field**, concretely by a templated version of RField,
e.g. `RField<double>`. A field can generate or adopt an associated **value**, which represents a memory location
storing a value of the given C++ type.  These distinguished memory locations are the destinations and sources for the deserialization and serialization.

3. A **column** contains an arbitrary number of fixed-sized elements of a well-defined set of types: integers and floats of different bit sizes.  A C++ type may be mapped to multiple columns.  For instance, an `std::vector<float>` maps to two columns, an offset column indicating the size of the vector per entry, and a payload column with the float data.

4. **Columns** are partitioned into **pages** (roughly: TTree baskets) of a few kB -- a few tens of kB each.

5. RNTuples are further grouped into **clusters**, which are, like TTree clusters, self-contained blocks of
consecutive entries.  Clusters provide a unit of writing and will provide the means for parallel writing of data
in a future version of RNTuple.

## Physical layer

The **physical layer** (only) needs to provide the means to store and retrieve pages.  The physical layer is
decoupled from the high-level C++ logic.  The physical layer implements an abstract page storage interface,
so that dedicated implementations for key-value stores and other storage systems are conceivable.
At this point, the only provided backend stores the pages in ROOT files.

Taken from: [RNTuple README](https://github.com/root-project/root/tree/master/tree/ntuple/v7/doc)