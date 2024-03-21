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
SELECT relationalai.api.exec('def output = {1; 2; 3}', true)
```

## CDC & Data Streams - Syncing SF Tables/Views to RAI

The RelationalAI application uses Snowflake's change tracking functionality to enable replicating a Snowflake
table and the changes made to it into a relation inside a RAI database. A Data Stream is an application resource that
performs the replication of data from a Snowflake table to a RAI relation.

Every minute, the Data Stream collects changes made to the table into a Batch. Separately, the app's
change data capture (CDC) task checks for Batches to load into RAI once a minute.

CDC functionality on the application must be enabled by an application admin.