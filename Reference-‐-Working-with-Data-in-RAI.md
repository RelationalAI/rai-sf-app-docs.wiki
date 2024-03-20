## Overview

The `user` application role is required for operations described on this page.

## Execute Rel Queries

`relationalai.api.exec` runs a Rel query, blocking until the Rel transaction ends. The output relation is returned through the function call to Snowflake, and the Rel transaction ID is the same as the Snowflake query ID invoking this function.

Results are limited to 20 Megabytes; for larger result sets please see [`exec_into`](#exec-results-into-a-snowflake-table).

```sql
SELECT relationalai.api.exec(database string, engine string, query string, inputs object, readonly boolean)
```
e.g.
```sql
SELECT relationalai.api.exec(
    'my_db',
    'my_eng',
    $$def output = string_param$$,
    { 'string_param': 'some value' },
    true)
```
Tip: Use `$$` to contain the query string instead of `'` to avoid character escaping issues.

|Arguments | Type | Description|
|:---|:---|:---|
| database | String | Name of the RelationalAI database to be used |
| engine | String | Name of the engine to be used |
| query | String | Rel query |
| inputs | Object | An optional map from query parameter names to values. All values will be converted to strings |  
| readonly | Boolean | Whether to execute the query in read-only mode |

### `api.exec` Overloads

```sql
SELECT relationalai.api.exec(database, engine, query, readonly)

SELECT relationalai.api.exec(database, engine, query, inputs)

SELECT relationalai.api.exec(database, engine, query)

SELECT relationalai.api.exec(query, inputs, readonly)

SELECT relationalai.api.exec(query, inputs)

SELECT relationalai.api.exec(query, readonly)

SELECT relationalai.api.exec(query)
```

Overloads for `exec` use the following default values for omitted arguments:

| Argument | Default |
|:---|:---|
|engine|[RAI_ENGINE](#use_engine) setting|
|database|[RAI_DATABASE](#use_database) setting|
|inputs| null |
|readonly| `true`|

## Execute Rel query and Write Results into a Snowflake Table

`exec_into` runs a Rel query and inserts its results into a Snowflake table in the _result_ schema in the app's database. It blocks until the results have been written to the table, or the Rel transaction fails. This result table is created if not already present, or replaced otherwise. The Rel transaction ID is returned in the result of the procedure.

Tip: Use `$$` to contain the query string instead of `'` to avoid character escaping issues.

```sql
CALL relationalai.api.exec_into(
    database string,
    engine string,
    query string,
    inputs object,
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
    'def my_relation = string_param',
    { 'string_param': 'some value' },
    true,
    'my_relation',
    'my_results',
    [{'name':'columnA','type':'STRING'}])
    );
```

Note that in the Rel query we do not use `output` to designate the results of the query, but instead the name of the relation passed through the _export_relation_ argument.

| Arguments | Type | Description |
|:---|:---|:---|
| database | String | Name of the RelationalAI database to be used |
| engine | String | Name of the engine to be used |
| query | String | Rel query |
| inputs | Object | An optional map from query parameter names to values. All values will be converted to strings |  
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
SET rel_query=$$def graphA = 8872, 4556, .85$$;
CALL relationalai.api.exec_into('my_db','my_engine', $rel_query, true, 'graphA', 'my_results',$columns);

SELECT * FROM results.my_results;
```

### `api.exec_into` Overloads

```sql
CALL relationalai.api.exec_into(database, engine, query, readonly, export_relation, target_table, columns);

CALL relationalai.api.exec_into(database, engine, query, export_relation, target_table, columns)

CALL relationalai.api.exec_into(query, readonly, export_relation, target_table, columns)

CALL relationalai.api.exec_into(query, export_relation, target_table, columns)
```


Overloads for `exec_into` use the following default values for omitted arguments:

| Argument | Default |
|:---|:---|
|engine|[RAI_ENGINE](#rai-context) setting|
|database|[RAI_DATABASE](#rai-context) setting|
|inputs|null|
|readonly| `true`|

### Dropping Result Tables

Use this procedure to drop a result table.

```sql
CALL drop_result_table('graphA')
```

## Execute a Rel Query Without Blocking
`relationalai.api.exec_async` runs a Rel query, returning immediately once the Rel transaction has been created. 

It returns an object containing the transaction ID `id` and state of the transaction `state`.

```sql
CALL relationalai.api.exec_async(
    database string,
    engine string,
    query string,
    inputs object,
    readonly boolean)
```
e.g.
```sql
CALL relationalai.api.exec_async(
    'my_db',
    'my_eng',
    $$def output = string_param$$,
    {'string_param':'string value'},
    true)
```
Tip: Use `$$` to contain the query string instead of `'` to avoid character escaping issues.

|Arguments | Type | Description|
|:---|:---|:---|
| database | String | Name of the RelationalAI database to be used |
| engine | String | Name of the engine to be used |
| query | String | Rel query |
| inputs | Object | An optional map from query parameter names to values. All values will be converted to strings |  
| readonly | Boolean | Whether to execute the query in read-only mode |

### `api.exec_async` Overloads

```sql
CALL relationalai.api.exec_async(database, engine, query, readonly)

CALL relationalai.api.exec_async(database, engine, query, inputs)

CALL relationalai.api.exec_async(database, engine, query)
```

Overloads for `exec_async` use the following default values for omitted arguments:

| Argument | Default |
|:---|:---|
|inputs|null|
|readonly| `true`|


## Working With Rel Transactions

Rel transactions are identified by a transaction ID. These are the same as the Snowflake query ID containing the `exec/exec_async` UDF that initiated the transaction, or is returned from the `exec_into` procedure.

### Get a Transaction
`api.get_transaction` allows you to see information about a transaction that is running/has run.

```sql
CALL relationalai.api.get_transaction(id string)
```

|Arguments | Type | Description|
|:---|:---|:---|
| id | String | Transaction ID |

### Cancel a Transaction
`api.cancel_transaction` marks a running Rel transaction for cancellation.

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

UDFs and procedures for managing Rel models in a RAI Database. See the [RAI documentation](https://docs.relational.ai/rel/concepts/models) for more details about models.

### Load model code
Creates/overwrites a model, i.e. logic expressed in Rel, in the RAI database.

It is recommended to use `$$` to contain the query string instead of `'` to avoid character escaping issues.

```sql
CALL relationalai.api.load_model_code(database string, engine string, name string, code string);
```
e.g.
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

#### `api.load_model_code` Overloads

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

### Load multiple models
Creates/overwrites multiple models at once in the RAI database

It is recommended to use `$$` to contain the query string instead of `'` to avoid character escaping issues.

```sql
CALL relationalai.api.load_model_codes(database string, engine string, models object);
```
e.g.
```sql
CALL relationalai.api.load_model_codes('my_db', 'my_eng', {
    'model_1': $$
        Rel code for model_1
    $$,
    'model_2': $$
        Rel code for model_2
    $$,
});
```

| Argument | Type | Description |
|:---|:---|:---|
| database | String | Name of the RelationalAI database to be used |
| engine | String | Name of the engine to be used |
| models | Object | An object containing mappings from model names to their respective code |

### Get model code
Returns the model code for the specified model from the specified RAI database.

```sql
CALL relationalai.api.get_model(database string, engine string, name string);
```
e.g.
```sql
CALL relationalai.api.get_model('my_db', 'my_eng', 'model_name');
```

| Argument | Type | Description |
|:---|:---|:---|
| database | String | Name of the RelationalAI database to be used |
| engine | String | Name of the engine to be used |
| name | String | The name of the desired model |

### List models by name
Returns a table containt the names of all Rel models in the specified RAI database.

```sql
select * from table(relationalai.api.list_model_names(database string, engine string));
```
e.g.
```sql
select * from table(relationalai.api.list_model_names('my_db', 'my_eng'));
```

| Argument | Type | Description |
|:---|:---|:---|
| database | String | Name of the RelationalAI database to be used |
| engine | String | Name of the engine to be used |

### Delete a model
Deletes the specified model by name from the specified RAI database.

```sql
CALL relationalai.api.delete_model(database string, engine string, name string);
```
e.g.
```sql
CALL relationalai.api.delete_model('my_db', 'my_eng', 'model_name');
```

| Argument | Type | Description |
|:---|:---|:---|
| database | String | Name of the RelationalAI database to be used |
| engine | String | Name of the engine to be used |
| name | String | The name of the model to delete |

### Delete multiple models
Deletes the specified models by name from the specified RAI database.

```sql
CALL relationalai.api.delete_models(database string, engine string, names array);
```
e.g.
```sql
CALL relationalai.api.delete_models('my_db', 'my_eng', ['model_1', 'model_2']);
```

| Argument | Type | Description |
|:---|:---|:---|
| database | String | Name of the RelationalAI database to be used |
| engine | String | Name of the engine to be used |
| names | Array | An array of the names of the models to delete |