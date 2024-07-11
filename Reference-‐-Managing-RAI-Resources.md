
## Engine Management

### Create an Engine

```sql
CALL relationalai.api.create_engine('my_eng', 'my_compute_pool', 'HighMem|S');
```

|Arguments | Type | Description |
|:---|:---|:---|
| engine_name | String | Name of the engine to be used, must meet SF's [identifier requirements for unquoted object identifiers](https://docs.snowflake.com/en/sql-reference/identifiers-syntax) |
| compute_pool_name | String | Name of the compute pool to run this engine |
| engine_size | String | Engine size |

Application Role: `eng_admin`

> _**Note**
> The engine size arguments must match the instance family of the compute pool you pass in.
> The compute pool does not need to be the same compute pool that was used to start the service._

|TshirtSize|Size|Instance Family|
|:---|:---|:---|
| "M"|HighMem\|S|  HIGHMEM_X64_S|
| "XL"|HighMem\|M| HIGHMEM_X64_M|

#### Create an Engine with External Access Integrations

To enable communicating with endpoints outside your Snowflake account, e.g. to access external cloud storage, engines can optionally be created with External Access Integrations of defined by you or your account's administrators, allowing the engine to egress to specific external addresses defined by rules on host names and ports. See the [Snowflake guide on setting up network egress](https://docs.snowflake.com/en/developer-guide/snowpark-container-services/additional-considerations-services-jobs#label-working-with-services-jobs-egress) for more details.

```sql
CALL relationalai.api.create_engine('my_eng', 'my_compute_pool', 'HighMem|S', array_construct('s3_eai', 'azure_eai'));
```

|Arguments | Type | Description |
|:---|:---|:---|
| engine_name | String | Name of the engine to be used, must meet SF's [identifier requirements for unquoted object identifiers](https://docs.snowflake.com/en/sql-reference/identifiers-syntax) |
| compute_pool_name | String | Name of the compute pool to run this engine |
| engine_size | String | Engine size |
| external_access_integrations | Array | List of External Access Integrations for the engine |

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

Application Role: `eng_user`

### Delete an Engine

```sql
CALL relationalai.api.delete_engine('my_eng');
```

Application Role: `eng_admin`

#### Force deleting an engine that is used as a CDC engine
Note that the deletion of an engine that is used as a CDC engine is restricted. To change CDC to use a different engine, use the `SETUP_CDC` command. You can force delete a CDC engine by passing in the optional `FORCE_DELETE` argument:
```sql
CALL relationalai.api.delete_engine('my_eng', true);
```

### List all Engines

```sql
SELECT * FROM relationalai.api.engines;
```

Application Role: `eng_user`

## RAI Schema Management

### Create a RAI Schema

```sql
CALL relationalai.api.create_schema('my_schema');
```

Application Role: `schema_admin`

Creates a new RAI Schema, along with the SQL objects inside and a set of new application roles for assign privileges specifically for the RAI Schema.

### Clone a RAI Schema

```sql
CALL relationalai.api.clone_schema('my_schema_clone', 'my_schema');
```

Application Role: `schema_admin`

Only the data is cloned. A new set of application roles is created for the new RAI Schema, and SQL tables that exist in the original schema are not copied over.

### Delete a RAI Schema

```sql
CALL relationalai.api.delete_schema('my_schema');
```

Application Role: `schema_admin`

Deletes the RAI Schema and all SQL objects (tables, UDFS procs) and RAI Resources (Data Streams) under it.

### List all RAI Schemas

```sql
SELECT * FROM relationalai.api.schemas;
```

Application Role: `schema_viewer`

### Upgrading RAI Schemas

RAI Schemas are upgraded automatically when the RAI Application is upgraded. In the event that something went wrong with a RAI Schema upgrade, they can manually be upgraded with the following procedures.

```sql
-- upgrade MY_SCHEMA
CALL relationalai.api.upgrade_schema('my_schema');

-- alternatively, upgrade all RAI Schemas
CALL api.upgrade_schemas();
```

Application Role: `schema_admin`
