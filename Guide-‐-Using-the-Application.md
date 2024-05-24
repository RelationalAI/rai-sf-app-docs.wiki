## CDC & Data Streams - Syncing SF Tables/Views to RAI

The RelationalAI application uses Snowflake's change tracking functionality to enable replicating a Snowflake
table and the changes made to it into a relation inside a RAI database. A Data Stream is an application resource that
performs the replication of data from a Snowflake table to a RAI relation.

Every minute, the Data Stream collects changes made to the table into a Batch. Separately, the app's
change data capture (CDC) task checks for Batches to load into RAI once a minute.

CDC functionality on the application must be enabled by an application admin.