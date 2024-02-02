## Learning Rel

Resources on the Rel language can be found on the [RelationalAI Docs](https://docs.relational.ai/) site.

## SF Tips

### Functions and Procedures

Snowflake provides [user-defined functions](https://docs.snowflake.com/en/sql-reference/udf-overview) (UDFs) and [stored procedures](https://docs.snowflake.com/en/sql-reference/stored-procedures-overview)
to enable users to perform operations that are not available through the built-in Snowflake functionality.
The SQL Library for Snowflake includes a collection of UDFs and stored procedures.

#### UDFs Versus Stored Procedures

User-defined functions are used to calculate and return a value and can be used with `SELECT` queries.

Stored procedures generally perform administrative operations by executing SQL statements.
The body of a stored procedure is allowed, but not required, to explicitly return a value.
See [Choosing Whether to Write a Stored Procedure or a User-Defined Function](https://docs.snowflake.com/en/developer-guide/stored-procedures-vs-udfs) for more details.

#### Scalar Versus Tabular UDFs

There are two main ways in which user-defined functions return results. The return value is either a scalar value or a table:

1. [Scalar functions](https://docs.snowflake.com/en/developer-guide/udf/sql/udf-sql-scalar-functions) return one output row for each input row.
The returned row consists of a single value.

1. [Tabular functions](https://docs.snowflake.com/en/developer-guide/udf/sql/udf-sql-tabular-functions) return a tabular value for each input row.
The returned table consists of multiple columns and potentially multiple rows.

### Referring to SQL Objects

In Snowflake, SQL objects, such as tables or views, are identified by a [fully qualified object name](https://docs.snowflake.com/en/sql-reference/name-resolution) with the form `<database>.<schema>.<object>`. Adding the RAI Native App's database into the [SEARCH_PATH](https://docs.snowflake.com/en/sql-reference/name-resolution#name-resolution-in-queries) parameter of your session settings, which will help prevent having to repeatedly type out database names with using the app in combination with other databases in your account.