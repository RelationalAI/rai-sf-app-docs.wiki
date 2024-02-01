## Schemas

With the exception of the Service Management functions/procedures, the objects for working with RelationalAI are located
in the `api` schema of the RelationalAI app and require the `user` application role.

The reference assumes you are already in the database of the application, i.e.:

```sql
USE DATABASE relationalai_snowflake_graph_coprocessor;
```

With a SF session using another database, the objects must be referred to by their fully qualified name (`<db_name>.<schema_name>.<object_name>`), e.g.:

```sql
CALL relationalai.api.create_engine('my_eng', 'my_compute_pool', 'xs');
```

## Service Management

The `admin` application role is required for the following stored procedures under the `app` schema.

### Start the Service
Creates and starts the RelationalAI service.

```sql
CALL relationalai.app.start_service('<control_plane_compute_pool>','<warehouse>');
```

### Drop the Service

```sql
CALL relationalai.app.drop_service();
```

### Suspend the Service

```sql
CALL relationalai.app.suspend_service();
```

### Resume the Service

```sql
CALL relationalai.app.resume_service();
```

## Engine Management

### Create an Engine

```sql
CALL relationalai.api.create_engine('my_eng', 'my_compute_pool', 'xs');
```

|Arguments | Type | Description |
|:---|:---|:---|
| engine_name | String | Name of the engine to be used, must meet SF's [identifier requirements for unquoted object identifiers](https://docs.snowflake.com/en/sql-reference/identifiers-syntax) |
| compute_pool_name | String | Name of the compute pool to run this engine |
| engine_size | String | Engine size |

> _**Note**
> The engine size arguments must match the instance family of the compute pool you pass in.
> The compute pool does not need to be the same compute pool that was used to start the service._

|Size|Instance Family|
|:---|:---|
|XS| CPU_X64_S|
|S|  CPU_X64_M|
|M|  HIGHMEM_X64_S|
|L|  _Not available yet_|
|XL| HIGHMEM_X64_M|

#### Create an Engine with External Access Integrations

```sql
CALL relationalai.api.create_engine('my_eng', 'my_compute_pool', 'xs', array_construct('s3_eai', 'azure_eai'));
```

|Arguments | Type | Description |
|:---|:---|:---|
| engine_name | String | Name of the engine to be used, must meet SF's [identifier requirements for unquoted object identifiers](https://docs.snowflake.com/en/sql-reference/identifiers-syntax) |
| compute_pool_name | String | Name of the compute pool to run this engine |
| engine_size | String | Engine size |
| external_access_integrations | Array | List of [External Access Integrations](https://docs.snowflake.com/en/developer-guide/external-network-access/creating-using-external-network-access) for the engine|

> _**Note**
> Please refer to the Snowflake documentation linked above and ensure the application is granted usage privileges on the EAIs.
> After creating your EAI, you should run something along the lines of:_
> ```
> GRANT USAGE ON INTEGRATION MY_EAI TO APPLICATION MY_APPLICATION;
> ```

### Get Engine Details

```sql
CALL relationalai.api.get_engine('my_eng');
```

### Delete an Engine

```sql
CALL relationalai.api.delete_engine('my_eng');
```

### List all Engines

```sql
SELECT * FROM relationalai.api.engines;;
```

## Database Management

### Create a Database

```sql
CALL relationalai.api.create_database('my_db');
```

### Clone a Database

```sql
CALL relationalai.api.clone_database('my_db_clone', 'my_db');
```

### Get a Database

```sql
CALL relationalai.api.get_database('my_db');
```

### Delete a Database

```sql
CALL relationalai.api.delete_database('my_db');
```

### List all Databases

```sql
SELECT * FROM relationalai.api.databases;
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

## Loading Data to RelationalAI

`load_data` exports the contents of a Snowflake table and inserts it into a relation in the specified RelationalAI database.
This relation should not already have data in it. `load_data` populates a relation in the form of _column, partitionIndex, filePosition, value_; where _partitionIndex_ is an `int` and _filePosition_ is a `FilePos`([docs](https://docs.relational.ai/rel/ref/data-types/other?rai-search#filepos))
where the combination of _partitionIndex_ and _filePosition_ uniquely identifies a row from the source table.

```sql
CALL relationalai.api.load_data('database', 'engine', 'relation', system$reference('TABLE', 'source_table') );
```

| Argument | Type | Description |
|:---|:---|:---|
| database | String | Name of the RelationalAI database to be used |
| engine | String | Name of the engine to be used |
| relation | String | Name of the relation to be created and/or inserted into |
| table_reference | String | Reference generated using SYSTEM$REFERENCE with `SELECT` privileges on the source table to export |

Example

```sql
CALL relationalai.api.load_data('my_db', 'my_eng', 'nodes',
    system$reference('TABLE', 'sampledb.public.nodes'));
```

### `api.load_data` Overloads

```sql
CALL relationalai.api.load_data('nodes',
    system$reference('TABLE', 'sampledb.public.nodes'));
```

Overloads for `load_data` use the following default values for omitted arguments:

| Argument | Default |
|:---|:---|
|database|[RAI_DATABASE](#use_database) setting|
|engine|[RAI_ENGINE](#use_engine) setting|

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

## Data Streams

The RelationalAI application uses Snowflake's change tracking functionality to enable replicating a Snowflake
table and the changes made to it into a relation inside a RAI database. A Data Stream is an application resource that
performs the replication of data from a Snowflake table to a RAI relation.

Every minute, the Data Stream collects changes made to the table into a Batch. Separately, the app's
change data capture (CDC) task checks for Batches to load into RAI once a minute.
If the table is recreated, or if its columns' name/type are altered, the Data Stream
must be recreated. Data is loaded into the relation in the form of _column, rowIdentifier, value_,
where each _rowIdentifier_ uniquely identifies a row from the source table.

This functionality requires the EXECUTE TASK and EXECUTE MANAGED TASK privileges to be granted to the application.

### Managing Change Data Capture (CDC) on the Application

First, CDC must be enabled on the application. Assign an engine to load data into RAI; a Small engine dedicated to CDC
is the recommended default, but a larger engine may be necessary depending on the amount of work it needs to do.

```sql
CALL relationalai.api.setup_cdc('rai_engine');
```

| Argument | Type | Description |
|:---|:---|:---|
| engine | String | Name of the engine to be used |

CDC can be suspended and resumed with the `suspend_cdc` and `resume_cdc` procedures. This stops the processing of batches
and prevents transactions from being sent to the CDC engine.

```sql
CALL relationalai.api.suspend_cdc();
CALL relationalai.api.resume_cdc();
```

### Managing Data Streams

#### Create Data Stream
Once CDC is enabled on the application, Data Streams can be created to replicate a Snowflake table to a relation inside
your RAI database. A reference with select privileges on the source table allows delegation of the specific privilege to
the application; this needs to be a persistent reference to ensure continued functionality. The reference is saved into
one of the application's defined object references.

```sql
CALL relationalai.api.create_data_stream(
    'TABLE',
    'sampledb.public.nodes',
    relationalai.api.object_reference('TABLE','sampledb.public.node'),
    'rai_database',
    'relation');
```

| Argument | Type | Description |
|:---|:---|:---|
| object type | String | Type of object being synced to RAI. Currently only TABLE is supported |
| object name | String | The fully qualified name (i.e. _db.schema.name_) of the object |
| object reference | String | A persistent reference to the object with select privileges; the `object_reference` function is provided for convenience |
| rai_database | String | Name of the RelationalAI database to be used |
| relation | String | Name of the target relation |

#### Get Data Stream
A Data Stream's details, as well as the status of the data replication, can be inspected using the `get_data_stream`
procedure. The combination of the source table's name and the target RAI database uniquely identifies a Data Stream.

```sql
CALL relationalai.api.get_data_stream('wienle.test.nulltbl', 'rai_database');
```

| Argument | Type | Description |
|:---|:---|:---|
| object name | String | The fully qualified name (i.e. _db.schema.name_) of the object |
| rai_database | String | Name of the RelationalAI database to be used |

The `status` column describes the state of the Data Stream resource (CREATING/CREATED/DELETING).

The `data_sync_status` column describes the health of the data replication process.

- _SYNCED_ indicates that the relation in RAI is consistent with the source table.
- _SYNCING_ indicates that the Data Stream is performing work to replicate changes from the source table to RAI.
- _QUARANTINED_ indications that the Data Stream's RAI transactions to load changes into RAI have failed too many times
consecutively. The Data Stream will stop processing changes until the issue is resolved (e.g. by fixing
installed logic in the RAI database). In such situations, the `data_stream_batches` view can be used to examine the
specific issues blocking the Data Stream.
- _SUSPENDED_  indicates that a Data Stream was suspended either manually through the `suspend_data_stream` procedure,
or automatically due to Batch processing issues not related to RAI transaction errors.

For both the _QUARANTINED_ and _SUSPENDED_ states, the Data Stream can be resumed with the `resume_data_stream` procedure.

The `cdc_status` column describe the status of CDC functionality on the application.

#### List Data Streams
Data Streams can be listed using the `data_streams` view:

```sql
SELECT * from relationalai.api.data_streams;
```

#### List Data Stream Batches
Data Stream Batch details and processing information can be listed using the `data_stream_batches` view. This view can
help understand the progress of data replication to RAI, as well as diagnose errors in moving data from Snowflake to RAI.

```sql
SELECT * from relationalai.api.data_stream_batches;
```

#### Delete Data Stream
Data Streams are deleted using the `delete_data_stream` procedure. The reference will be unregistered from the
application, and the target relation is not deleted.

```sql
CALL relationalai.api.delete_data_stream('wienle.test.nulltbl', 'rai_database');
```

| Argument | Type | Description |
|:---|:---|:---|
| object name | String | The fully qualified name (i.e. _db.schema.name_) of the object |
| rai_database | String | Name of the RelationalAI database to be used |

#### Suspend/Resume Data Stream
Data Streams are suspended and resumed respectively using the `suspend_data_stream` and `resume_data_stream` procedures.

```sql
CALL relationalai.api.suspend_data_stream('wienle.test.nulltbl', 'rai_database');
CALL relationalai.api.resume_data_stream('wienle.test.nulltbl', 'rai_database');
```

| Argument | Type | Description |
|:---|:---|:---|
| object name | String | The fully qualified name (i.e. _db.schema.name_) of the object |
| rai_database | String | Name of the RelationalAI database to be used |