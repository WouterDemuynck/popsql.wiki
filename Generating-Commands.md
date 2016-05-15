All `SqlStatement` objects have a `ToCommand` extension method that takes an **ADO.NET** `IDbConnection` parameter. This can be used to directly convert your expression trees to an `IDbCommand` instance that can be executed against the database.

The following example shows how to do this:
```csharp
using (var connection = CreateDbConnection())
{
    var query = Sql
        .Select("Id", "Title", "Content", "CreatedBy", "CreatedOn")
        .From("Post")
        .Where(SqlExpression.Id, "Id" + (SqlConstant)42);
    var command = query.ToCommand(connection);
    
    // Execute the command and do something awesome!
}
```