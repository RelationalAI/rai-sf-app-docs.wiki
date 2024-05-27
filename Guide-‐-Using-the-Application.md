## Application Roles

### Overview
Application Roles are roles defined by the RAI Application that expose sets of privileges to the consumer, which can then be composed to fit the access control requirements of the Snowflake account. The owner of the application is automatically granted all of the application’s application roles, and is responsible for assigning the application roles to the roles in their account, e.g.

```SQL
grant application role relationalai.app_admin to role app_mgmt;
```

For more details see the [Snowflake documentation on application roles](https://docs.snowflake.com/en/developer-guide/native-apps/creating-setup-script#label-native-apps-app-roles-about).

### Delegating application role assignment
The application owner can create procedures to delegate the assignment of an application role to other roles. For example:

```SQL
create procedure sampledbadmint.grant_app_admin(target_role string)
returns string
language sql
execute as owner
as
begin
    let q string := 'grant application role relationalai.app_admin to role ' || :TARGET_ROLE;
    execute immediate :q;
    return 'ok';
end;
```

A similar pattern can be employed to handle revocation of roles, other application roles, or even taking the application role to be granted as an argument.


### RAI Application Roles

**Application management roles**
* `all_admin`
  * Combination of all application roles
  * _Recommended as the generic, full-permissioned application administrator role_
* `app_user`
  * Universal privileges that any user of the app should have; i.e. this role should be assigned to all other app roles
  * Observe state of the app and the RAI Service
* `app_admin`
  * Management of the app and the underlying service
  * Assignment of WH and privileges to the app
  * Assignment of compute pools to the app
* `billing_admin`
  * Access to billing and consumption tracked by the app
* `sensitive_logs`
  * View logs that span engines/DBs

**RAI resource application roles**
* `all_resource_admin`
  * Combines all RAI resource related application roles: `cdc_admin`, `eng_admin`, `schema_admin`, `all_schema_all`
  * _Recommended as the generic, full-permissioned application user role_
* `cdc_admin`
  * Management of CDC
  * Assignment of engine as the CDC ingest engine
* `eng_user`
  * List/get engines
* `eng_admin`
  * Create/delete engines
  * Superset of `eng_user`
* `schema_viewer`
  * List/get schemas
* `schema_admin`
  * Create/clone/delete schemas
  * Superset of `schema_viewer`
* `all_schema_ro`
  * Usage on all RAI Schemas
  * List transactions of all RAI Schemas
  * Create read-only transactions on all RAI Schemas
  * Interact with outputs of transactions of all RAI Schemas
  * List/get actions data streams on all RAI Schemas
  * Superset of `eng_user`, `schema_viewer`, `app_user`, and `<schema>_ro`
* all_schema_rw
  * Create read/write transactions on all RAI Schemas
  * Superset of `all_schema_ro` and `<schema>_rw`
* all_schema_cdc
  * Manage data streams on all RAI Schemas
  * Superset of `<schema>_cdc`
* all_schema_all
  * Combines `all_schema_rw` and `all_schema_cdc`

**RAI Schema level application roles**
* `<schema>_ro`
  * List transactions of this RAI Schema
  * Read-only transactions on this RAI Schema
  * Interact with outputs of transactions of this RAI Schema
  * List/get actions data streams on this RAI Schema
  * Superset of `eng_user`, `schema_viewer`, `app_user`
* `<schema>_rw`
  * Read/write transactions on this RAI Schema
  * Superset of `<schema>_ro`
* `<schema>_cdc`
  * Manage data streams on this RAI Schema
* `<schema>_all`
  * Combines `<schema>_rw `and `<schema>_cdc`
  * _Recommended as the application role for a fully-permissioned user on a RAI Schema_


## CDC & Data Streams - Syncing SF Tables/Views to RAI

The RelationalAI application uses Snowflake's change tracking functionality to enable replicating a Snowflake
table and the changes made to it into a relation inside a RAI database. A Data Stream is an application resource that
performs the replication of data from a Snowflake table to a RAI relation.

Every minute, the Data Stream collects changes made to the table into a Batch. Separately, the app's
change data capture (CDC) task checks for Batches to load into RAI once a minute.

CDC functionality on the application must be enabled by an application admin; see the [reference documentation](Reference-‐-Administering-the-application#managing-change-data-capture-cdc) for the specific commands.