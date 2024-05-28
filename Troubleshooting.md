### Determining the RAI Transaction ID of the `load_data` or `exec_into` procedures
In the event that a procedure that starts a RAI transaction fails or is long running, the underlying RAI Transaction ID is likely not known. In such situations, given the Snowflake query ID of a call to `load_data` or `exec_into`, the following query can be used to determine the underlying RAI Transaction associated with that call. This also avoids the guesswork in associating RAI transactions from a list to SF queries.

This query must be executed by a role with MONITOR privileges on the warehouse that ran the procedure's query (by default, the owning role of the warehouse). The [parameters](https://docs.snowflake.com/en/sql-reference/functions/query_history#syntax) of the `query_history` table function may need to be adjusted, e.g. with an approximate time range, to find the desired query and corresponding RAI transaction.

```SQL
with query as (select '<the query ID of your procedure call>' as id),
hist as (
    select *
    from table(information_schema.query_history(result_limit => 500))
),
proc as (
    select
        query_text,
        session_id,
        warehouse_name,
        start_time,
        end_time 
    from hist
    where
        -- ensure the query ID corresponds to a proc this logic can handle
        query_text ilike any ('%call%load_data%', '%call%exec_into%')
        and query_id in (select * from query)
    order by start_time
)
select top 1 
    qh.query_id as transaction_id
from proc p 
inner join hist qh 
    on qh.warehouse_name=p.warehouse_name
        and qh.session_id = p.session_id
        and 
        ( 
            qh.start_time between p.start_time and p.end_time 
            or qh.end_time between p.start_time and p.end_time 
        )
where
    -- take the first service function invoked by the app's procedure
    qh.external_function_total_invocations = 1
    -- that is an app procedure initiated query (app name = app db name = app role name)
    and qh.role_name = qh.database_name
order by qh.start_time asc
```

This query needs to be defined in user space of the Snowflake account since it relies on the `information_schema`, which the application cannot access due to limitations imposed on Snowflake Native Applications and Stored Procedures.


### Reduce RAI App associated costs

An idle RAI App still consists of one or more _active_ SPCS services that run in the Service and Engine Compute Pools and they need occasional access to the Servcie's SF Warehouse during upgrades/restarts and during periodic operations like metadata cleanup every couple of hours. If a customer is concerned about these Warehouse and Compute Pools costs, it's recommended to:

- Stop all the RAI engines via `CALL relationalai.api.delete_engine('<eng name>');`
- Drop the RAI service via `CALL relationalai.app.drop_service();`

For extra protection, the SF Warehouse used by the RAI Service can be suspended and have its `auto_resume = false`. Similarly, the associated Compute Pools can be suspended and have their `auto_resume = false`.