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