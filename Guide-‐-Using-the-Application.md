## Application Roles

### Overview
Application Roles are roles defined by the RAI Application that expose sets of privileges to the consumer, which can then be composed to fit the access control requirements of the Snowflake account. The owner of the application is automatically granted all of the application’s application roles, and is responsible for assigning the application roles to the roles in their account, e.g.

```SQL
grant application role relationalai.app_admin to role app_mgmt;
```

For more details see the [Snowflake documentation on application roles](https://docs.snowflake.com/en/developer-guide/native-apps/creating-setup-script#label-native-apps-app-roles-about).

### RAI Application Roles

The RAI Application ships with a number of roles to allow for fine control of access based on privilege and data scoping. As a starting point, these roles can be assigned to the Snowflake account's roles:
* `all_admin`
  * All admin privileges; recommended as the generic, fully-permissioned application administrator role
* `all_resource_admin`
  * All privileges on resources and data within the RAI Application; recommended as the generic, fully-permissioned application user role
* `<schema>_all`
  * Where <schema> is the name of a specific RAI Schema, this role contains all privileges on the data within the RAI Schema; recommended as the application role for a fully-permissioned user for that scope of data

See the [Reference - Application Roles](https://github.com/RelationalAI/rai-sf-app-docs/wiki/Reference-%E2%80%90-Application-Roles) section for a full list of application roles shipped with the RAI Application.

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





## CDC & Data Streams - Syncing SF Tables/Views to RAI

The RelationalAI application uses Snowflake's change tracking functionality to enable replicating a Snowflake
table and the changes made to it into a relation inside a RAI database. A Data Stream is an application resource that
performs the replication of data from a Snowflake table to a RAI relation.

Every minute, the Data Stream collects changes made to the table into a Batch. Separately, the app's
change data capture (CDC) task checks for Batches to load into RAI once a minute.

CDC functionality on the application must be enabled by an application admin; see the [reference documentation](Reference-‐-Administering-the-application#managing-change-data-capture-cdc) for the specific commands.