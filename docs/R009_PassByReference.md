# Recommendation R009: Pass structured parameters as reference

SIMATIC AX and the SIMATIC runtime system offer different mechanisms for passing parameters.
_Pass by value_ means that the formal parameter is a copy of the argument value provided when calling the POU.
_Pass by reference_ means that the formal parameter is a reference to the provided argument.

For elementary data types (with the exception of strings), parameter passing in SIMATIC AX follows these general rules:

| Section      | Parameter passing   |
|--------------|---------------------|
| `VAR_INPUT`  |  _Pass by value_    |
| `VAR_OUTPUT` |  _Pass by value_    |
| `VAR_IN_OUT` | _Pass by reference_ |

For structs, arrays and strings, `VAR_INPUT` parameters of a `FUNCTION`/`METHOD` are compiled as _pass by reference_ to improve performance, while `VAR_INPUT` of `PROGRAM`/`FUNCTION_BLOCK` still requires value copy because the variable is treated as a member of the `PROGRAM`/`FUNCTION_BLOCK`, which shall preserve the status over multiple cycles.

Regarding performance, it is recommended to group formal parameters of elementary types into structures and pass these via reference (i.e. `VAR_INPUT` of `FUNCTION`/`METHOD`, or `VAR_IN_OUT` of `FUNCTION`/`METHOD`/`PROGRAM`/`FUNCTION_BLOCK`). The performance advantage increases as the count of elements increases.

## Example

```iecst
TYPE
    dynamicInfo : STRUCT
        posX : LREAL;
        posY : LREAL;
        posZ : LREAL;
        posA : LREAL;
        velX : LREAL;
        velY : LREAL;
        velZ : LREAL;
        velA : LREAL;
        accX : LREAL;
        accY : LREAL;
        accZ : LREAL;
        accA : LREAL;
        jerkX : LREAL;
        jerkY : LREAL;
        jerkZ : LREAL;
        jerkA : LREAL;
    END_STRUCT;
END_TYPE

FUNCTION_BLOCK
    VAR_IN_OUT
        dynamics : dynamicInfo;
    END_VAR
    .
    .
    .
END_FUNCTION_BLOCK
```

### Note

Using `VAR_IN_OUT`, the original data from the caller may be modified by the callee.

Back to [Overview](./01_Introduction.md)
