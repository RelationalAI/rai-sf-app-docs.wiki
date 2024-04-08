## Overview

The `user` application role is required for operations described on this page.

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

To enable communicating with endpoints outside your Snowflake account, e.g. to access external cloud storage, engines can optionally be created with External Access Integrations of defined by you or your account's administrators, allowing the engine to egress to specific external addresses defined by rules on host names and ports. See the [Snowflake guide on setting up network egress](https://docs.snowflake.com/en/developer-guide/snowpark-container-services/additional-considerations-services-jobs#label-working-with-services-jobs-egress) for more details.

```sql
CALL relationalai.api.create_engine('my_eng', 'my_compute_pool', 'xs', array_construct('s3_eai', 'azure_eai'));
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

### Delete an Engine

```sql
CALL relationalai.api.delete_engine('my_eng');
```
#### Force deleting an engine that is used as a CDC engine
Note that the deletion of an engine that is used as a CDC engine is restricted. To change CDC to use a different engine, use the `SETUP_CDC` command. You can force delete a CDC engine by passing in the optional `FORCE_DELETE` argument:
```sql
CALL relationalai.api.delete_engine('my_eng', true);
```

### List all Engines

```sql
SELECT * FROM relationalai.api.engines;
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
