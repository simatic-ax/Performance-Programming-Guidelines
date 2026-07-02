# Recommendation R004: Declare control variables as DINT for array index

It is recommended to use the data type `DINT` for control variables of loops, if array elements are accessed using this control variable as index. See the variable "iterator" in the example of [R003](./R003_MultipleArrayAccess.md).
There is a slight performance advantage as the least amount of (implicit) type conversions occur when using `DINT`.

## Note

The effect of this recommendation is small.

Back to [Overview](./01_Introduction.md)
