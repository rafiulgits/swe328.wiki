#### `Difference between Store Procedure and User Defined Function`


| Storage Procedure (SP) | User Defined Function (UDF) |
--- | --- |
 SP doesn't return any values | Return scalar or result set.
Transaction can use in SP | Transaction can't use in UDF
SP have input/output parameter | UDF only have input parameter
Function can call from SP | SP can't call from UDF
Can only be used by `CALL` | UDF can use in `WHERE` `SELECT` `HAVING` or any `DML`
try-catch block can use in SP | Can't use try-catch block in UDF
