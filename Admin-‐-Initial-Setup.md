## Overview

After installation of the application, there are additional steps that **must** be followed for the application to work properly!
1. Consent to privileges required to run the application
1. Create compute pools and a warehouse and grant privileges on them to the app
1. To enable support, safe telemetry must be shared with RAI's provider account
1. Start the application's service
1. Assign the application's roles to the roles in your account as appropriate


## Consent to application privileges

In Snowsight (the Snowflake web interface), navigate to the "Apps" section and select the RelationalAI app.

![image](https://github.com/RelationalAI/rai-sf-app-docs/assets/192698/efb46117-71b7-49b8-966a-4a9b68e69a4a)

Find the shield-shaped security icon on the right side of the header, where you can review and consent to the "Account
level privileges".

![image](https://github.com/RelationalAI/rai-sf-app-docs/assets/192698/cb4aff1b-f70a-43ae-8011-9edaf2d4abe1)

The EXECUTE TASK and EXECUTE MANAGED TASK privileges are required to use change data capture (CDC) to
replicate Snowflake tables to RAI. The "Privileges to objects" section can be ignored at this stage.


## Create Compute pools

Compute resources must be created and privileges on them granted to the app.

The app needs a pool to run a persistent central service (`rai_compute_pool` below), as well as additional pools to host
the desired engine sizes in your account.

These compute pools need to be exclusive to the app. If the app is reinstalled, they will need dropped (`DROP COMPUTE POOL 'my_compute_pool'`) and created again.

```sql
CREATE COMPUTE POOL IF NOT EXISTS rai_compute_pool
    FOR APPLICATION RelationalAI
    MIN_NODES = 1
    MAX_NODES = 1
    AUTO_RESUME = TRUE
    AUTO_SUSPEND_SECS = 300
    INSTANCE_FAMILY = CPU_X64_XS;
GRANT USAGE, MONITOR ON COMPUTE POOL rai_compute_pool TO APPLICATION RelationalAI;
```

Additionally, separate compute pools are used for RelationalAI engines. Depending on the engine size(s) you plan to work
with, create compute pools corresponding to that size. Please refer to the [Engine Management](#create-an-engine)
section for more details on SKUs.

```sql
CREATE COMPUTE POOL IF NOT EXISTS m_engines
    FOR APPLICATION RelationalAI
    MIN_NODES = 1
    MAX_NODES = 10
    AUTO_RESUME = TRUE
    AUTO_SUSPEND_SECS = 300
    INSTANCE_FAMILY = CPU_X64_M;
GRANT USAGE, MONITOR ON COMPUTE POOL m_engines TO APPLICATION RelationalAI;
```

The `AUTO_SUSPEND_SECS` parameter can be tuned to find a balance between cost and having nodes ready for engine provisioning.


## Create a Compute Warehouse

> _Warehouses will have a default concurrency level of 8. Each of the RelationalAI engines can issue approximately 4 queries concurrently. If you have have multiple engines running, consider updating the warehouse default `MAX_CONCURRENCY_LEVEL` value. For details about warehouse concurrency and possible impacts please refer to this [Snowflake doc](https://docs.snowflake.com/en/user-guide/warehouses-considerations)._

```sql
CREATE WAREHOUSE IF NOT EXISTS rai_warehouse WITH
    MAX_CONCURRENCY_LEVEL = 8
    WAREHOUSE_SIZE = 'X-SMALL'
    AUTO_SUSPEND = 180
    AUTO_RESUME = TRUE
    INITIALLY_SUSPENDED = TRUE;
GRANT USAGE ON WAREHOUSE rai_warehouse TO APPLICATION RelationalAI;
```


## Share Safe Telemetry with Provider Account
The following commands will ensure safe telemetry data produced by the RAI native app services is shared
with the provider account by default. 

If you have already set up a [Snowflake event table](https://docs.snowflake.com/en/developer-guide/logging-tracing/event-table-setting-up),
skip this step. Otherwise, run the following commands to create a new event table and configure the account to use it.

```sql
USE ROLE ACCOUNTADMIN;

CREATE DATABASE IF NOT EXISTS <DB_NAME>;
CREATE SCHEMA IF NOT EXISTS <DB_NAME>.<SCHEMA_NAME>;

CREATE EVENT TABLE IF NOT EXISTS <DB_NAME>.<SCHEMA_NAME>.<EVENT_TABLE_NAME>;
ALTER ACCOUNT SET EVENT_TABLE = <DB_NAME>.<SCHEMA_NAME>.<EVENT_TABLE_NAME>;
```

To consent to and enable safe telemetry sharing with the RAI provider account, run the following.

```sql
USE ROLE ACCOUNTADMIN;
ALTER APPLICATION <APP_NAME> SET SHARE_EVENTS_WITH_PROVIDER = TRUE;
```

NOTE: Additional telemetry data will be stored in a local stage within your account that can be reviewed and shared
on-demand at your discretion.
Please refer to the [On-demand telemetry sharing runbook](https://docs.google.com/document/d/1rxXdsPYLqNwmkw2kvB2MUKXxLUOLfYp6euwksJZxE48/edit?usp=sharing)
for more details.


## Start the RAI service

Call this procedure to start the RAI service.

Notes
- The compute pool must be in an Active/Idle state before starting the service, please run `DESCRIBE COMPUTE POOL rai_compute_pool` to check the compute pool state.
- The objects' names are passed as strings, and not the objects themselves.

```sql
CALL RelationalAI.app.start_service('rai_compute_pool','rai_warehouse');
```


## Application Roles

The application contains two roles, `admin` and `user`.

- The `user` role can run create engines, databases, and run queries.
- The `admin` role manages the application and services, in addition to all the privileges assigned to the `user` role.

### Granting access to users

By default the role used to install the app inherits the admin role for the application.
You can assign `admin` or `user` roles to other roles in your account.

```sql
-- In your account, create a role specific for accessing the app
CREATE ROLE rai_user;
-- Link the app's user role to the created role
GRANT APPLICATION ROLE RelationalAI.user TO ROLE rai_user;
```