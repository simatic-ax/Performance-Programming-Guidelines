# Recommendation R006: Prefer fixed-length array as formal parameter rather than variable-length array

If an array needs to be passed as a formal parameter, there is a performance impact with regard to the _length specification_ of the array.
Accessing an element of a variable-length array (`ARRAY[*]`) creates additional computational demand compared to the same operation with a fixed length array (e. g. `ARRAY[0..63]`).

## Note

Passing `ARRAY[*]` allows for the implementation of more generalized functionality. The decision on whether to use a specified or unspecified size needs to be taken depending on the concrete circumstances.

Back to [Overview](./01_Introduction.md)
