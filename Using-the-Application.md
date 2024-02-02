## Learning Rel

Resources on the Rel language can be found on the [RelationalAI Docs](https://docs.relational.ai/) site.

## RAI Context

Some functions and procedures need to know which RAI resources should be used.
To avoid specifying them each time, you can set a RAI context.
It is analogous to the [`USE`](https://docs.snowflake.com/en/sql-reference/sql/use) command in SQL.

Here's an example showing how to set `rai_db` as your working RAI database:

```sql
CALL relationalai.api.use_database('rai_db');
```

> _**Note**  
> RAI resources are case-sensitive, unlike Snowflake resources._

The following RAI resources can be set as context:

| RAI Context | Relevant Procedure | Description |
|:---|:---|:---|
| RAI Database | `use_database` | The RAI database that holds the synchronized Snowflake data and graph objects. |
| RAI Engine | `use_engine` | The RAI compute engine that performs the graph workloads and queries. |

You can check your RAI context by executing the following queries:

```sql
SELECT relationalai.api.current_database();
SELECT relationalai.api.current_engine();
```

### Using the RAI Context

Once the context is set, the selected resources act like default arguments for functions and procedures.
Here is an example showing how to perform a query through `exec`, specifying all the RAI resources:

```sql
SELECT relationalai.api.exec('rai_db', 'rai_engine', 'def output = {1; 2; 3}', true)
```

With the RAI context set, the same query can be executed by providing the query text:

```sql
-- Set context once
CALL relationalai.api.use_database('rai_db');
CALL relationalai.api.use_engine('rai_engine');
-- This and all subsequent queries will use the context database and engine by default
SELECT relationalai.api.exec('def output = {1; 2; 3}')
```

## Syncing SF Tables/Views to RAI - CDC & Data Streams

The RelationalAI application uses Snowflake's change tracking functionality to enable replicating a Snowflake
table and the changes made to it into a relation inside a RAI database. A Data Stream is an application resource that
performs the replication of data from a Snowflake table to a RAI relation.

Every minute, the Data Stream collects changes made to the table into a Batch. Separately, the app's
change data capture (CDC) task checks for Batches to load into RAI once a minute.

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