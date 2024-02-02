## Overview 

The RelationalAI application supports one time data loads as well as replicating Snowflake tables and views into a RAI database.

## One-time Data Load

`load_data` performs a one time data load, exporting the contents of a Snowflake table and inserting it into a relation in the specified RelationalAI database.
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

## Syncing SF Tables/Views to RAI - Data Streams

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