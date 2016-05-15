Grouping (the `GROUP BY` clause) and aggregating results is done with the `GroupBy` and `Having` methods. The following example generates an expression tree for counting the number of blog posts per author:

```csharp
var author = new SqlColumn("CreatedBy", "Author");
var sql = Sql
    .Select(author, new SqlFunction("COUNT", new[] {(SqlColumn) "Id"}))
    .From("Post")
    .GroupBy("CreatedBy")
    .ToSql();
```
Yielding the following SQL statement:
```sql
SELECT [CreatedBy] AS [Author], COUNT([Id]) FROM [Post] GROUP BY ([CreatedBy])
```

You can also use the `Having` method to add a `HAVING` clause to filter your grouping.