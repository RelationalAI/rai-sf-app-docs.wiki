### Determining the RAI Transaction ID of the `load_data` or `exec_into` procedures
In the event that a procedure that starts a RAI transaction fails or is long running, the underlying RAI Transaction ID is likely not known. In such situations, the the Snowflake query ID of an invocation of `load_data` or `exec_into`, the following function can be used to determine the underlying RAI Transaction associated with that invocation. This also avoids the guesswork in associating RAI transactions from a list to SF queries.

This query needs to be defined in user space of the Snowflake account since it relies on the `information_schema`, which the application cannot access due to limitations imposed on Snowflake Native Applications and Stored Procedures.

```SQL
create or replace function get_transaction_id_from_proc(proc_query_id string)
returns string
as $$
    with proc as (
        select
            session_id,
            warehouse_name,
            start_time,
            end_time 
        from table(information_schema.query_history_by_session())
        where 
            query_id = PROC_QUERY_ID
            -- ensure the query ID corresponds to a proc this logic can handle
            and query_text ilike any ('%call%load_data%', '%call%exec_into%')
        order by start_time
    )
    select top 1 
        qh.query_id as transaction_id
    from proc p 
    inner join table(information_schema.query_history_by_session()) qh 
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
$$;

select get_transaction_id_from_proc('<the query ID of your procedure invocation>');
```