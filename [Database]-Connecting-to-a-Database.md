**Spartacus.Database** is able to connect to the most known RDBMS systems. Following are the instructions to connect to each supported RDBMS.

### Firebird

Spartacus uses [Firebird .NET Provider](http://www.firebirdsql.org/en/net-provider/) to connect to Firebird servers. Firebird databases are usually .FDB or .GDB files. You have to deal with file permissions for the Firebird server, in your own operating system. To connect to a Firebird database:

```C#
Spartacus.Database.Generic v_database = new Spartacus.Database.Firebird("127.0.0.1", "3051", "/work/example.fdb", "sysdba", "masterkey");
```

### MySQL

Spartacus uses [MySQL Connector/Net](http://dev.mysql.com/downloads/connector/net/) to connect to MySQL servers. To connect to a MySQL database:

```C#
Spartacus.Database.Generic v_database = new Spartacus.Database.Mysql("127.0.0.1", "3306", "testdb", "root", "password");
```

### PostgreSQL

Spartacus uses [Npgsql](https://github.com/npgsql/npgsql) to connect to PostgreSQL servers. To connect to a PostgreSQL database:

```C#
Spartacus.Database.Generic v_database = new Spartacus.Database.Postgresql("127.0.0.1", "5432", "testdb", "postgres", "password");
```