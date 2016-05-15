Most examples in this documentation uses constant values to demonstrate what the generated SQL looks like. However, in production code you obviously want to use parameterized queries as a security precaution (to prevent SQL injection). To use parameters, you can concatenate (+) any constant value with a parameter name and the library will automatically convert it into a parameter. Alternatively, you can also use the `SqlParameter` constructor.
```csharp
var sql = Sql
    .Insert()
    .Into("User", "Id", "UserName", "Email")
    .Values(
        "Id" + SqlConstant.Null, 
        "UserName" + (SqlConstant)"JillD", 
        "Email" + (SqlConstant)"jill.doe@popsql.local")
    .ToSql()
```
And you will use parameters instead of constant values:
```sql
INSERT INTO [User] ([Id], [UserName], [Email]) VALUES (@Id, @UserName, @Email)
```
The `ToCommand` method (see also [Generating Commands](Generating Commands)) will also take these parameters into account when generating an `IDbCommand` and will automatically  add the parameters to the command, including their value.