You can use sub-selects to select data from another query. The syntax for this is shown in the following example:
```csharp
var actual = Sql
    .Select("Id", "Name")
    .From(new SqlSubquery(Sql.Select("Id", "Name").From("User"), "a"))
    .Where(SqlExpression.Equal("Id", 42))
    .ToSql();
```
Which yields the following SQL:
```sql
SELECT [Id], [Name] FROM (SELECT [Id], [Name] FROM [User]) [a] WHERE [Id] = 42
```