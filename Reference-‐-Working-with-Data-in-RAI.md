## Schemas

With the exception of the Service Management functions/procedures, the objects for working with RelationalAI are located
in the `api` schema of the RelationalAI app and require the `user` application role.

Within a SF session using another database, the objects must be referred to by their fully qualified name (`<db_name>.<schema_name>.<object_name>`), e.g.:

```sql
CALL relationalai.api.create_engine('my_eng', 'my_compute_pool', 'xs');
```

## Execute Rel Queries

`relationalai.api.exec` is the primary interface for running Rel queries. The output relation is returned through the function call to Snowflake.

Use `$$` to contain the query string instead of `'` to avoid character escaping issues.

Results are limited to 20 Megabytes; for larger result sets please see [`exec_into`](#exec-results-into-a-snowflake-table).

```sql
SELECT relationalai.api.exec(database string, engine string, query string, readonly boolean)
```

```sql
SELECT relationalai.api.exec('my_db', 'my_eng', $$query$$, true)
```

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

## Exececute Rel query and write results into a Snowflake Table

`exec_into` executes Rel code and inserts results into a Snowflake table in the _result_ schema in the app's database. This result table is created if not already present, or replaced otherwise.

Use `$$` to contain the query string instead of `'` to avoid character escaping issues.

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



## Loading Model Code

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