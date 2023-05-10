[Postgresql](https://www.postgresql.org/) is a popular RDBMS that can be used as the backing store for Apache Ignite cluster.

As shown in [BooksPG.cdd](https://github.com/learn-tibco-cep/Books/blob/main/BooksPG.cdd), you can select `PostgreSQL` as the `Persistence Option` for the data store in the CDD.

You also specify a JDBC connection resource for the persistence store in the CDD.  The [JDBC connection](https://github.com/learn-tibco-cep/Books/blob/main/SharedResources/database.sharedjdbc) specifies the detailed properties of a Postgresql database.

## Object Management
In the CDD, you may check the `Preload Entities` flag in the Domain Object default settings, and so the Ignite cluster will automatically load data from the backing store when a server node starts.

For each concept of `Cache Only` mode in the CDD, you may also check the `Has Backing Store` flag, and so all data in the cache cluster will be persisted in the Postgresql database.

## Generate Database Schema
You may generate database schema for Postgresql from the CDD and EAR file of the application.  For example, the following script will generate the database schema for this tutorial, and write generated files in the specified `scriptFolder` with file name prefix of `perf`.

```
$BE_HOME/bin/be-storedeploy --propFile $BE_HOME/bin/be-storedeploy.tra -o /path/to/scriptsFolder/perf -c BooksPG.cdd -d postgresql -ansi true -optimize Books.ear
```

The database table and index definitions will be written to a file as `/path/to/scriptFolder/perf.sql`.  The generated schema uses `char varying(255)` as the type for string columns, which is not large enough for many fields of the open-library data.  Thus, we need to edit the schema to change the column type to `Text`.

To support direct queries on the backing store, we also added the following indexes to the schema definition.

```
CREATE INDEX ix_D_Book_revision ON D_Book(revision);
CREATE INDEX ix_D_Book_last_modified ON D_Book(last_modified_tm);
CREATE INDEX ix_D_Author_revision ON D_Author(revision);
CREATE INDEX ix_D_Author_last_modified ON D_Author(last_modified_tm);
```

The updated schema definition can be viewed at [perf.sql](https://github.com/learn-tibco-cep/Books/blob/main/Deployments/pg/perf.sql).
