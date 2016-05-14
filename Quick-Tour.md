In this quick tour we will guide you through the basics of Popsql using some basic examples. This is an ideal starting point if you want to dive right in.  
  
Throughout this tutorial, we will use the commonly understood example of a blogging database with the most basic tables: `Post` for blog posts, `Comment' for user comments, `User` for users, etc.  
## Prerequisites
The `Popsql.dll` assembly is referenced from your project using [NuGet](https://www.nuget.org/packages/popsql/). Please refer to the [Installation](Installation) page for instructions.

## Namespaces
| Namespace         | Description
|-------------------|-------------
| `Popsql`          | Contains the entry-point classes for using the Popsql framework.
| `Popsql.Text`     | Contains support classes for writing SQL text out of Popsql expression trees.
| `Popsql.Visitors` | Contains support classes for traversing Popsql expression trees.
| `Popsql.Grammar`  | Contains support interfaces for providing the fluent interface of the Popsql framework.
| `Popsql.Dialects` | Provides support for dialects of the SQL language as used by different database servers.

In most cases, importing the `Popsql` namespace is enough to start working with Popsql:
```csharp
using Popsql;
```

## Writing SELECT Statements
The most common operation with Popsql is creating ``SELECT`` queries for database operations.  
  
In Popsql, every statement starts from one of the builder methods on the `Sql` class. From that point on, a fluent API helps you to build up your SQL statement like you would actually write SQL.
  
Let's start out by writing a query that will list the most recent blog posts:
```csharp
var sql = Sql
    .Select("Id", "Title", "CreatedBy", "CreatedOn")
    .From("Post")
    .OrderBy("CreatedOn", SqlSortOrder.Descending)
    .ToSql();
```
Which yields the following SQL text:
```sql
SELECT [Id], [Title], [CreatedBy], [CreatedOn] FROM [Posts] ORDER BY [CreatedOn] DESC
```

## Writing INSERT Statements
Similarly, you can use Popsql to generate `INSERT` statements as well. The following sample shows how to insert a new blog post.
```csharp
var sql = Sql
    .Insert()
    .Into("Post", "Title", "Content", "CreatedBy")
    .Values("Hello World!", "<p>I hope I didn't brain my damage.</p>", 42)
    .ToSql();
```
Resulting in the following SQL:
```sql
INSERT INTO [Post] ([Title], [Content], [CreatedBy]) 
VALUES ('Hello World!', '<p>I hope I didn''t brain my damage.</p>', 42)
```

## Writing UPDATE Statements
The same goes for ``UPDATE`` statements: the `Sql` class helps you to find the entry point, which then guides you towards building your statement:
```csharp
var sql = Sql
    .Update("Post")
    .Set("Title", "Beer. Now there's a temporary solution.")
    .Where(SqlExpression.Equal("Id", 42))
    .Go();
```
Which generates this SQL:
```sql
UPDATE [Post] SET [Title] = 'Beer. Now there's a temporary solution.' WHERE [Id] = 42
```

Notice that we used a `WHERE` clause in the previous example. To provide the predicate used by the `WHERE` clause, you should start from one of the static methods on the `SqlExpression` class.

## Writing DELETE Statements
The final example in this quick tour is about deleting a blog post. Again, the `Sql` class provides your entry point ad from then on you can follow the natural grammar of SQL.  
  
Let's see if we can create a query for deleting a blog post:

```csharp
var sql = Sql
    .Delete()
    .From("Post")
    .Where(SqlExpression.Equal("Id", 42))
    .ToSql();
```
Resulting in the following SQL:

```sql
DELETE FROM [Post] WHERE [Id] = 42
```