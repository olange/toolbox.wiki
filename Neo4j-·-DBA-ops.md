For most operations hereafter, remember that `neo4j-admin` must be invoked as the `neo4j` user to ensure the appropriate file permissions and limits. You can precede every invocation of `neo4j-admnin` with the following `sudo` command:

```bash
$ sudo -u neo4j neo4j-admin ‹command›
```

## Running Cypher commands from the shell

Neo4j Operations Manual › Tools › Cypher Shell  
https://neo4j.com/docs/operations-manual/current/tools/cypher-shell/

```bash
$ cypher-shell -u ‹username› [-p ‹password›] [--database ‹name›] [cypher command]
```

Example:

```bash
$ sudo -u neo4j cypher-shell
username: neo4j
password: *****

Connected to Neo4j 4.1.0 at neo4j://localhost:7687 as user neo4j.
Type :help for a list of available commands or :exit to exit the shell.
Note that Cypher queries must end with a semicolon.
neo4j@neo4j> SHOW DATABASES;
…
neo4j@neo4j> :use ‹databaseName›
neo4j@truc> :source ‹path/to/my-script.cypher›
```

## Backup and restore databases

```bash
$ neo4j-admin backup --database=neo4j --backup-dir=data/backups/neo4j/
$ neo4j-admin restore --database neo4j --from data/backups/neo4j/
```

## Copy a database and optionaly apply filters

Neo4j Operations Manual › Tools › Copy a database  
https://neo4j.com/docs/operations-manual/current/tools/copy/

```bash
$ neo4j-admin copy (--from-database=<database> | --from-path=<path>) [--force]
                   [--verbose] [--from-pagecache=<size>] [--from-path-tx=<path>]
                   --to-database=<database> [--to-format=<format>]
                   [--to-pagecache=<size>] [--delete-nodes-with-labels=<label>[,
                   <label>...]]... [--skip-labels=<label>[,<label>...]]...
                   [--skip-properties=<property>[,<property>...]]...
                   [--skip-relationships=<relationship>[,<relationship>...]]...
```

Don't forget that after a copy, even if a new database exists on the server, it is _not automatically picked up_ by Neo4j! To start the new database copy, you have to insert it into Neo4j with the following Cypher query; Neo4j will then detect the copied database and begin to use that:

```cypher
CREATE DATABASE copy;
```

## Dump and load databases

Neo4j Operations Manual › Tools › Dump and load databases  
https://neo4j.com/docs/operations-manual/current/tools/dump-load/

```bash
$ neo4j-admin dump --database=neo4j   --to=data/dumps/20200618-db-neo4j.dump
$ neo4j-admin load --database=neo4j --from=data/dumps/20200618-db-neo4j.dump [--force]
```

Load and dump operations are are meant to move a database from one system to another, but they are a bit of impractical for taking snapshots of _online_ databases:

* The database needs to be stopped before dumping it, then restarted, using `STOP/START DATABASE`
* If the database doesn’t exist prior to loading, it must be created, using `CREATE DATABASE`
* When loading database dumps, if the database already exists, you must drop it first, using `DROP DATABASE`.

In case of «Not a valid Neo4j archive» exception, check this article:  
[Neo4j KB › neo4j-admin load causes "Not a valid Neo4j archive"](https://neo4j.com/developer/kb/neo4j-admin-load-causes-not-a-valid-neo4j-archive/)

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

All of the above commands are executed as Cypher commands, and the database name is subject to the standard Cypher restrictions on valid identifiers. In particular, the `-` (dash) and `.` (dot) characters are not legal in Cypher variables, and therefore names with dashes must be enclosed within back-ticks. For example, CREATE DATABASE \`main-db\`. Database names are the only identifier for which dots don’t need to be escaped. For example, `main.db` is a valid database name.