**Popsql** is a library eliminating the need for magic SQL strings in your code.

Currently we are still doing active development, but the basic idea is that magic strings are evil, and that writing high-performance database-driven applications is nearly impossible using common frameworks like the Entity Framework. This leads to the need to resort to raw SQL to control the underlying database calls yourself. **Popsql** is an attempt to create a fluent API for representing these SQL statements in such a way that you have control over the output while keeping your code as maintainable as possible.

To give a sneak preview of where things are going:

```csharp
    // SELECT [Id], [UserName], [Email] FROM [Users]
    var sql = Sql
        .Select("Id", "UserName", "Email")
        .From("Users");

    // INSERT INTO [Users] ([Id], [UserName], [Email]) VALUES (@Id, @UserName, @Email)
    var sql = Sql
        .Insert()
        .Into("Users", "Id", "UserName", "Email")
        .Values(
            "Id" + SqlConstant.Null, 
            "UserName" + (SqlConstant)"Wouter", 
            "Email" + (SqlConstant)"mail@popsql.local");

    // UPDATE [Users] SET [UserName] = "Wouter"
    var sql = Sql
        .Update("Users")
        .Set("UserName", "Wouter");

    // DELETE FROM [Users]
    var sql = Sql
        .Delete()
        .From("Users");
```

This counts as the documentation for now, but stay tuned for more information! If you want to play around with the API, feel free to check out the NuGet package at https://www.nuget.org/packages/popsql/!