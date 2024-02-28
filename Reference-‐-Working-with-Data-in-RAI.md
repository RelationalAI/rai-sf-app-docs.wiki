## Overview

The `user` application role is required for operations described on this page.

## Execute Rel Queries

`relationalai.api.exec` runs a Rel query, blocking until the Rel transaction ends. The output relation is returned through the function call to Snowflake.

Results are limited to 20 Megabytes; for larger result sets please see [`exec_into`](#exec-results-into-a-snowflake-table).

```sql
SELECT relationalai.api.exec(database string, engine string, query string, readonly boolean)
```
e.g.
```sql
SELECT relationalai.api.exec('my_db', 'my_eng', $$query$$, true)
```
Tip: Use `$$` to contain the query string instead of `'` to avoid character escaping issues.

|Arguments | Type | Description|
|:---|:---|:---|
| database | String | Name of the RelationalAI database to be used |
| engine | String | Name of the engine to be used |
| query | String | Rel query |
| readonly | Boolean | Whether to execute the query in read-only mode |

### `api.exec` Overloads

```sql
SELECT relationalai.api.exec(database, engine, query)
```

```sql
SELECT relationalai.api.exec(query)
```

Overloads for `exec` use the following default values for omitted arguments:

| Argument | Default |
|:---|:---|
|engine|[RAI_ENGINE](#use_engine) setting|
|database|[RAI_DATABASE](#use_database) setting|
|readonly| `true`|

## Execute Rel query and Write Results into a Snowflake Table

`exec_into` runs a Rel query and inserts its results into a Snowflake table in the _result_ schema in the app's database. It blocks until the results have been written to the table, or the Rel transaction fails. This result table is created if not already present, or replaced otherwise.

Tip: Use `$$` to contain the query string instead of `'` to avoid character escaping issues.

```sql
CALL relationalai.api.exec_into(
    database string,
    engine string,
    query string,
    readonly,
    export_relation,
    target_table string,
    columns array
    );
```

Example:

```sql
CALL relationalai.api.exec_into(
    'my_db',
    'my_eng',
    'def my_relation = 1 + 1',
    true,
    'my_relation',
    'my_results',
    parse_json('[{"name":"columnA","type":"INT"}]')
    );
```

Note that in the Rel query we do not use `output` to designate the results of the query, but instead the name of the relation passed through the _export_relation_ argument.

| Arguments | Type | Description |
|:---|:---|:---|
| database | String | Name of the RelationalAI database to be used |
| engine | String | Name of the engine to be used |
| query | String | Rel query |
| readonly | Boolean | Whether to execute the query in read-only mode |
| export_relation | String | Name of the relation to be imported to Snowflake |
| target_table | String | Name of the results table (fully qualified name will be `<app DB>.results.<target_table>`) |
| columns | Array | The schema of the results table (see Columns below)  |

### Columns

A column array length must match the [arity](https://docs.relational.ai/rel/ref/lib/stdlib#arity) of the exported relation.

```text
Column format:  [{"name": "<column_name>","type": "<column_type>"}]
```

Example:

```sql
SET columns=parse_json('[{"name":"source","type":"int"},{"name":"destination","type":"int"},{"name":"edge_weight","type":"float"}]');
SET rel_query=$$def graphA = 8872, 4556, .85$$
CALL relationalai.api.exec_into('my_db','my_engine', $rel_query, true, 'graphA', 'my_results',$columns);

SELECT * FROM results.my_results;
```

### `api.exec_into` Overloads

```sql
CALL relationalai.api.exec_into('my_db', 'my_eng', 'query', 'export_relation', 'target_table', $columns);
```

```sql
CALL relationalai.api.exec_into('query', 'export_relation', 'target_table', $columns);
```


Overloads for `exec_into` use the following default values for omitted arguments:

| Argument | Default |
|:---|:---|
|engine|[RAI_ENGINE](#rai-context) setting|
|database|[RAI_DATABASE](#rai-context) setting|
|readonly| true|

### Dropping Result Tables

Use this procedure to drop a result table.

```sql
CALL drop_result_table('graphA')
```

## Execute a Rel Query Without Blocking
`relationalai.api.exec_async` runs a Rel query, returning immediately once the Rel transaction has been created. 

It returns an object containing the transaction ID `id` and state of the transaction `state`.

```sql
CALL relationalai.api.exec_async(database string, engine string, query string, readonly boolean)
```
e.g.
```sql
CALL relationalai.api.exec_async('my_db', 'my_eng', $$query$$, true)
```
Tip: Use `$$` to contain the query string instead of `'` to avoid character escaping issues.

|Arguments | Type | Description|
|:---|:---|:---|
| database | String | Name of the RelationalAI database to be used |
| engine | String | Name of the engine to be used |
| query | String | Rel query |
| readonly | Boolean | Whether to execute the query in read-only mode |

## Working With Rel Transactions

Rel transactions are identified by a transaction ID. These are the same as the Snowflake query ID containing the `exec*` UDF/procedure that initiated the transaction.

### Get a Transaction
`api.get_transaction` allows you to see information about a transaction that is running/has run.

```sql
CALL relationalai.api.get_transaction(id string)
```

|Arguments | Type | Description|
|:---|:---|:---|
| id | String | Transaction ID |

### Cancel a Transaction
`api.cancel_transaction` marks a running Rel transaction as cancelling.

```sql
CALL relationalai.api.cancel_transaction(id string)
```

|Arguments | Type | Description|
|:---|:---|:---|
| id | String | Transaction ID |

### Get Transaction Results
`api.get_transaction_results` only works for completed transactions, and returns the results of the transaction. Like `api.exec`, results are limited to 20 Megabytes.

This can be used together with `api.exec_async` to start a long-running Rel query, and poll its status periodically.

```sql
SELECT * FROM TABLE(relationalai.api.get_transaction_results(id string))
```

|Arguments | Type | Description|
|:---|:---|:---|
| id | String | Transaction ID |

### Get Transaction Problems
`api.get_transaction_problems` only works for completed transactions, and returns the problems (if any) associated with the transaction.

```sql
SELECT * FROM TABLE(relationalai.api.get_transaction_problems(id string))
```

|Arguments | Type | Description|
|:---|:---|:---|
| id | String | Transaction ID |

## Models - Defining Logic in a RAI Database

Creates/overwrites a model, i.e. logic expressed in Rel, in the RAI database. See the [RAI documentation](https://docs.relational.ai/rel/concepts/models?rai-search#model-introspection) for more details.

The model code cannot contain five or more consecutive double quotes `"`. It is recommended to use `$$` to contain the
query string instead of `'` to avoid character escaping issues.

```sql
CALL relationalai.api.load_model_code('my_db', 'my_eng', 'model_name', $$
code
$$);
```

| Argument | Type | Description |
|:---|:---|:---|
| database | String | Name of the RelationalAI database to be used |
| engine | String | Name of the engine to be used |
| name | String | The name of the model |
| code | String | Rel code defining the model to be installed |

### `api.load_model_code` Overloads

```sql
CALL relationalai.api.load_model_code('model_name', $$
code
$$);
```

Overloads for `load_model_code` use the following default values for omitted arguments:

| Argument | default |
|:---|:---|
|database|[RAI_DATABASE](#use_database) setting|
|engine|[RAI_ENGINE](#use_engine) setting|