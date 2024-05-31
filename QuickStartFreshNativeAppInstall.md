This contains all of the SQL commands included in the [[Initial setup|Guide-‐-Initial-Required-Setup-Steps]] page.

Before you run this, make sure you completed Step 1. on that page.

In addition, this SQL command will
- Create a Medium-size engine names "M_ENGINE"
- Set that engine to be the CDC engine
- Create a table called DEMO.SOURCE.event_table to store telemetry events

Assumptions
- The Native App is install with the name RELATIONALAI
- You have ACCOUNTADMIN privileges
- You only need 10 medium size engines for this account
- **This has never been executed on this Snowflake Account.  ONLY RUN ONCE**

If the native application has already been installed, proceed to the *Setup Your Environment* step of the [Quickstart guide](https://quickstarts.snowflake.com/guide/community_detection_using_relationalai/index.html). You can skip the "Install the RelationalAI Native App" step.

Otherwise, execute the following commands in order in an SQL Worksheet.

```sql

USE ROLE ACCOUNTADMIN;

-- Create a base compute pool for the application
CREATE COMPUTE POOL IF NOT EXISTS rai_compute_pool
    FOR APPLICATION RelationalAI
    MIN_NODES = 1
    MAX_NODES = 1
    AUTO_RESUME = TRUE
    AUTO_SUSPEND_SECS = 300
    INSTANCE_FAMILY = CPU_X64_S;
GRANT USAGE, MONITOR ON COMPUTE POOL rai_compute_pool TO APPLICATION RelationalAI;


-- create a medium size engine pool for users to start engines from
CREATE COMPUTE POOL IF NOT EXISTS m_engines
    FOR APPLICATION RelationalAI
    MIN_NODES = 1
    MAX_NODES = 10
    AUTO_RESUME = TRUE
    AUTO_SUSPEND_SECS = 300
    INSTANCE_FAMILY = HIGHMEM_X64_S;
GRANT USAGE, MONITOR ON COMPUTE POOL m_engines TO APPLICATION RelationalAI;

-- create a Snowflake Warehouse that the application can use
CREATE WAREHOUSE IF NOT EXISTS rai_warehouse WITH
    MAX_CONCURRENCY_LEVEL = 8
    WAREHOUSE_SIZE = 'X-SMALL'
    AUTO_SUSPEND = 180
    AUTO_RESUME = TRUE
    INITIALLY_SUSPENDED = TRUE;
GRANT USAGE ON WAREHOUSE rai_warehouse TO APPLICATION RelationalAI;

-- create the telemetry database
CREATE DATABASE IF NOT EXISTS DEMO;
CREATE SCHEMA IF NOT EXISTS DEMO.SOURCE;
CREATE EVENT TABLE IF NOT EXISTS DEMO.SOURCE.event_table;
ALTER ACCOUNT SET EVENT_TABLE = DEMO.SOURCE.event_table;
ALTER APPLICATION RelationalAI SET SHARE_EVENTS_WITH_PROVIDER = TRUE;

-- start the native application service
CALL relationalai.app.start_service('rai_compute_pool','rai_warehouse');

-- create a medium size engine from your compute pool
CALL relationalai.api.create_engine('M_ENGINE', 'm_engines', 'HighMem|S');

-- set the engine you just created as the CDC engine
CALL relationalai.app.setup_cdc('M_ENGINE');

```