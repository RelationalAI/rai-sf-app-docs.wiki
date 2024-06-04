RAI Native Applications installed on consumer accounts are automatically upgraded when RAI releases a new version of the application. 

When the RAI Native Application is upgraded, all the objects in the application except for existing RAI Engines and REL Libraries are automatically upgraded. There are some additional steps users need to take to complete the upgrade of the RAI Engines and REL Libraries.

> You don’t need to recreate compute pools after an upgrade; that’s only necessary if you reinstall the application.

### Checking the Installed Version of RAI Application
```sql
SELECT relationalai.app.get_release();
```

### Suspend CDC

If CDC is enabled on the application, suspend it by running:
```sql
CALL relationalai.api.suspend_cdc();
```

### Upgrade RAI Engines
To upgrade existing engines, recreate the engine with the same name. Any new engines created post-upgrade will use the new engine version.

```sql
CALL relationalai.api.delete_engine(<engine_name>);
CALL relationalai.api.create_engine(<engine_name>, <engine_compute_pool>, <engine_size>);
```

The engine assigned to run CDC transactions (via relationalai.api.setup_cdc
) is upgraded the same way; ensure the name does not change!

### Upgrade REL Libraries
To upgrade REL Libraries, run the following command for every existing RAI Schema:
```sql
CALL relationalai.api.update_libraries(<schema_name>, <engine_name>);
```

> Note you need an updated engine to perform the upgrade, so make sure to upgrade your engine first.

### Resume CDC

Finally, if CDC was suspended at the start of the upgrade process, resume it by running:
```sql
CALL relationalai.api.resume_cdc();
```

### Upgrade the RelationalAI Python package

You should always be using the latest version of the `relationalai` Python package, and you should especially take care to upgrade your Python library after upgrading the SF native app.

To update the `relationalai` package, run the following in your Python project's root directory:

```sh
source .venv/bin/activate # On Windows use `.venv\Scripts\activate`
python -m pip install --upgrade pip
python -m pip install --upgrade relationalai
```

You will need to restart any active Python interpreters, such as Jupyter kernels, in order to use the updated package.
