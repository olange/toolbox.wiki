For most operations hereafter, remember that `neo4j-admin` must be invoked as the `neo4j` user to ensure the appropriate file permissions and limits. You can precede every invocation of `neo4j-admnin` with the following `sudo` command:

```bash
$ sudo -u neo4j neo4j-admin ‹command›
```

## Backup and restore databases

```bash
$ neo4j-admin backup --database=neo4j --backup-dir=data/backups/neo4j/
$ neo4j-admin restore --database neo4j --from data/backups/neo4j/
```

## Dump and load databases

Neo4j Operations Manual › Tools › 15.7. Dump and load databases  
https://neo4j.com/docs/operations-manual/current/tools/dump-load/

```bash
$ neo4j-admin dump --database=neo4j   --to=data/dumps/20200618-db-neo4j.dump
$ neo4j-admin load --database=neo4j --from=data/dumps/20200618-db-neo4j.dump [--force]
```

Load and dump operations are meant to move a database from one system to another; they are bit of impractical for _snapshots_:

* The database needs to be stopped before dumping it, then restarted, using `STOP/START DATABASE`
* If the database doesn’t exist prior to loading, it must be created, using `CREATE DATABASE`
* When loading database dumps, if the database already exists, you must drop it first, using `DROP DATABASE`.

## Administration

Neo4j Operations Manual › Manage Databases › Administration and configuration  
https://neo4j.com/docs/operations-manual/current/manage-databases/configuration/#manage-databases-administration

|Command|Description|
|---|---|
|`:dbs`|Show all available databases (similar to `SHOW DATABASES`)|
|`:use ‹name›`|Updates which database to use as target for Cypher.|
|`CREATE DATABASE ‹name›`|Create and start a new database.|
|`DROP DATABASE ‹name›`|Drop (remove) an existing database.|
|`START DATABASE ‹name›`| Start a database that has been stopped.|
|`STOP DATABASE ‹name›`| Shut down a database.|
|`SHOW DATABASE ‹name›`| Show the status of a specific database.|
|`SHOW DATABASES`|Show the name and status of all the databases.|
|`SHOW DEFAULT DATABASE`| Show the name and status of the default database.|

* All of the above commands are executed as Cypher commands, and the database name is subject to the standard Cypher restrictions on valid identifiers. In particular, the `-` (dash) and `.` (dot) characters are not legal in Cypher variables, and therefore names with dashes must be enclosed within back-ticks. For example, CREATE DATABASE \`main-db\`. Database names are the only identifier for which dots don’t need to be escaped. For example, `main.db` is a valid database name. 