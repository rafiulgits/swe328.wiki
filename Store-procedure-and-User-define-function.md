| Storage Procedure (SP) | User Define Function (UDF) |
--- | --- |
 SP can return zero, single or multiple values which are not actually SQL resource | UDF can return one value which is mandatory, this value must be an SQL resource
Transaction can use in SP | Transaction can't use in UDF
SP have input/output parameter | UDF only have input parameter
Function can call from SP | SP can't call from UDF
SP can't use `WHERE` `SELECT` `HAVING` statement | UDF can use in `WHERE` `SELECT` `HAVING` statement.
try-catch block can use in SP | Can't use try-catch block in UDF
