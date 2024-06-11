* Application level CDC management procedures in the `api` schema will be deprecated – the same procedures are now in the `app` schema 
* Using app settings for RelationalAI databases and engines (e.g. `api.use_engine` and `api.use_database`) will be deprecated
* Direct management of RAI databases will be restricted to the `app_admin` role. Regular users should interact with RAI Schemas instead.
* `exec(...)` will be deprecated  – the usage of the RelationalAI library for Python will be required to work with data in RelationalAI instead
* Variants of `exec_into(...)` that require passing column types/input will be removed – use the variant that infers column names and types from the Rel query instead
* The `user` and `admin` application roles will be removed, see documentation on the available application roles (https://github.com/RelationalAI/rai-sf-app-docs/wiki/Guide-%E2%80%90-Using-the-Application#application-roles) 
