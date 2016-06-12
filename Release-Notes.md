## Popsql v2.0
* Improved and updated documentation.
* Support for different SQL dialects (T-SQL for SQL Server is the default). Ability to plug in custom SQL dialects.
* Rewritten and refactored large parts of the code base.
* Breaking: Stricter SQL grammar support in fluent interface.
* Breaking: On-clause is now a method call as opposed to an argument on the Join methods.
* Breaking: SqlWriter is no longer based on state machine and will no longer validate written SQL.