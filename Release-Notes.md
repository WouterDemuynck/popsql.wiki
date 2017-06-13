*Please also see the [Releases](https://github.com/WouterDemuynck/popsql/releases) page for more detail.*

## Popsql v3.0
* Reintroduced support for .NET Framework 4.5.2.
* Introduced support for .NET Core by providing .NET Standard 1.6 support.
* Upgraded solution to Visual Studio 2017.

## Popsql v2.0
* Improved and updated documentation.
* Support for different SQL dialects (T-SQL for SQL Server is the default). Ability to plug in custom SQL dialects.
* Rewritten and refactored large parts of the code base.
* Breaking: Stricter SQL grammar support in fluent interface.
* Breaking: On-clause is now a method call as opposed to an argument on the Join methods.
* Breaking: SqlWriter is no longer based on state machine and will no longer validate written SQL.

## Popsql v1.0
* Initial version.