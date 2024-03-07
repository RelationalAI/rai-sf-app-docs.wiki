RAI Native Applications installed on consumer accounts are automatically upgraded when RAI releases a new version of the application. 
Below are the available upgrade options from the Snowflake Native Application platform.

* Automated Upgrades:
Upgrades are automatically initiated when the provider updates the release directives. Changes to the installed Snowflake Native App in consumer accounts might not be immediately visible until a refresh is performed by Snowflake.
* Manual Upgrades:
After the provider updates the release directive, the update to the consumer app may not be instantaneous. Consumers also have the option to trigger an immediate update using:
   ```sql
   ALTER APPLICATION relationalai UPGRADE;
   ```


## RAI Native Application Upgrades
When the Snowflake Native Application is upgraded, all the objects in the application except for existing RAI Engines and REL Libraries are automatically upgraded. There are some additional steps users need to take to complete the upgrade of the RAI Engines and REL Libraries.

> You don’t need to recreate compute pools after an upgrade; that’s only necessary if you reinstall the application.

### Suspend CDC

If CDC is enabled on the application, suspend it by running:
```sql
call relationalai.api.suspend_cdc();
```

### Upgrade RAI Engines
To upgrade existing engines, recreate the engine with the same name. Any new engines created post-upgrade will use the new engine version.

```sql
call relationalai.api.delete_engine(<engine name>);
call relationalai.api.create_engine(<engine name>, <engine compute pool>, <engine size>);
```

The engine assigned to run CDC transactions (via relationalai.api.setup_cdc
) is upgraded the same way; ensure the name does not change!

### Upgrade REL Libraries
To upgrade REL Libraries, run the following command for every existing database:
```sql
call relationalai.api.update_libraries(<db name>, <engine name>);
```

> Note you need an updated engine to perform the upgrade, so make sure to upgrade your engine first.

### Resume CDC

Finally, if CDC was suspended at the start of the upgrade process, resume it by running:
```sql
call relationalai.api.resume_cdc();
```