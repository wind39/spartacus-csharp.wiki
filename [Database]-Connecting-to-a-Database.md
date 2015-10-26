**Spartacus.Database** is able to connect to the most known RDBMS systems. Following are some instructions to connect to each supported RDBMS.

* **1. Databases hosted by standalone RDBMS servers**
* 1.1. Firebird
* 1.2. MySQL
* 1.3. PostgreSQL
* 1.4. Microsoft SQL Server
* 1.5. Oracle
* **2. Embedded databases**
* 2.1. SQLite
* 2.2. Firebird Embedded
* **3. In-Memory databases**
* **4. Databases configured to be accessed through ODBC or OleDB**
* 4.1. ODBC
* 4.2. OleDB

## 1. Databases hosted by standalone RDBMS servers

### 1.1. Firebird

Spartacus uses [Firebird .NET Provider](http://www.firebirdsql.org/en/net-provider/) to connect to Firebird servers. Firebird databases are usually .FDB or .GDB files. You have to deal with file permissions for the Firebird server, in your own operating system. To connect to a Firebird database:

```C#
Spartacus.Database.Generic v_database = new Spartacus.Database.Firebird("127.0.0.1", "3051", "/work/example.fdb", "sysdba", "masterkey");
```

### 1.2. MySQL

Spartacus uses [MySQL Connector/Net](http://dev.mysql.com/downloads/connector/net/) to connect to MySQL servers. To connect to a MySQL database:

```C#
Spartacus.Database.Generic v_database = new Spartacus.Database.Mysql("127.0.0.1", "3306", "testdb", "root", "password");
```

### 1.3. PostgreSQL

Spartacus uses [Npgsql](https://github.com/npgsql/npgsql) to connect to PostgreSQL servers. To connect to a PostgreSQL database:

```C#
Spartacus.Database.Generic v_database = new Spartacus.Database.Postgresql("127.0.0.1", "5432", "testdb", "postgres", "password");
```

### 1.4. Microsoft SQL Server

Spartacus uses [Mono SQLClient](http://www.mono-project.com/docs/database-access/providers/sqlclient/) to connect to MSSQL Servers. To connect to a MSSQL database:

```C#
Spartacus.Database.Generic v_database = new Spartacus.Database.SqlServer("localhost", "1433", "testdb", "dba", "password");
```

Note that you can't connect to an IP address, only to a host name. If your MS SQL Server is hosted on another machine, you need to pass the machine's network name on the connection. If you are using Linux, you will need to edit `/etc/hosts`.

By defaul, Spartacus enables MSSQL Integrated Security. If you want to disable it, you must connect this way:

```C#
Spartacus.Database.Generic v_database = new Spartacus.Database.SqlServer("localhost", "1433", "testdb", "dba", "password", false);
```

### 1.5. Oracle

Spartacus uses [Mono OracleClient](http://www.mono-project.com/docs/database-access/providers/oracle/) to connect to Oracle servers. To connect to an Oracle database, first you will need to do the following steps:

1. Go to https://github.com/wind39/spartacus/tree/master/Spartacus/lib/oracleinstantclient and download the Oracle Instant Client, according to your operating system and architecture;
2. Extract it in the same folder as your EXE will be, or in your `bin` folder if your project is an ASP.NET website;
3. Create a link from `libclntsh.so.11` (`libclntsh.dylib.11.1` if you are on OS X) to `libclntsh.so` (`libclntsh.dylib` if you are on OS X);
4. Include `.:bin` in your `LD_LIBRARY_PATH` (`DYLD_LIBRARY_PATH` if you are on OS X).

Now you can:

```C#
Spartacus.Database.Generic v_database = new Spartacus.Database.Oracle("127.0.0.1", "1521", "xe", "system", "password");
```

## 2. Embedded databases

### 2.1. SQLite

Spartacus uses [Mono SQLiteClient](http://www.mono-project.com/docs/database-access/providers/sqlite/) to handle SQLite connections. SQLite databases are usually .DB files. You have to deal with file permissions in your own operating system. To connect to a SQLite file, first you will need to do the following steps (if you are on OS X, this steps are not necessary, since SQLite is included in the operating system):

1. Go to https://github.com/wind39/spartacus/tree/master/Spartacus/lib/sqlite and download the SQLite native library, according to your operating system and architecture;
2. Extract it in the same folder as your EXE will be, or in your `bin` folder if your project is an ASP.NET website;
3. Include `.:bin` in your `LD_LIBRARY_PATH`.

Now you can:

```C#
Spartacus.Database.Generic v_database = new Spartacus.Database.Sqlite("example.db");
```

### 2.2. Firebird Embedded

Spartacus uses [Firebird .NET Provider](http://www.firebirdsql.org/en/net-provider/) to handle Firebird connections. Firebird databases are usually .FDB or .GDB files. You have to deal with file permissions in your own operating system. To connect to a Firebird file, first you will need to do the following steps:

1. Go to https://github.com/wind39/spartacus/tree/master/Spartacus/lib/firebird and download the Firebird native embedded library, according to your operating system and architecture;
2. Extract it in the same folder as your EXE will be, or in your `bin` folder if your project is an ASP.NET website;
3. Include `.:bin` in your `LD_LIBRARY_PATH`.

Please note that on Linux, Firebird classic or superclassic server need to be installed, otherwise this type of connection does not work. Also, on OS X it still does not work.

Now you can:

```C#
Spartacus.Database.Generic v_database = new Spartacus.Database.FirebirdEmbed("example.fdb", "sysdba", "masterkey");
```

## 3. In-Memory databases

SQLite provides a way to embed an entire database on your application RAM. Of course, once your program starts, your database is empty, and when your program stops, all data is lost. Also, you can't lose your connection, because once you connect again, the in-memory database is recreated. Despite its limitations, this kind of connection is useful for many applications, such as in-memory database caches.

To connect to an in-memory database, first you will need to do the following steps (if you are on OS X, this steps are not necessary, since SQLite is included in the operating system):

1. Go to https://github.com/wind39/spartacus/tree/master/Spartacus/lib/sqlite and download the SQLite native library, according to your operating system and architecture;
2. Extract it in the same folder as your EXE will be, or in your `bin` folder if your project is an ASP.NET website;
3. Include `.:bin` in your `LD_LIBRARY_PATH`.

Now you can:

```C#
Spartacus.Database.Generic v_database = new Spartacus.Database.Memory();
v_database.Open();
```

## 4. Databases configured to be accessed through ODBC or OleDB

### 4.1. ODBC

Spartacus uses native .NET/Mono `System.Data` to connect to ODBC. You have to deal with ODBC configuration for each RDBMS and database, in your own operating system. Once configured, to connect to a database managed by ODBC:

```C#
Spartacus.Database.Generic v_database = new Spartacus.Database.Odbc("datasourcename", "user", "password");
```

### 4.2. OleDB

Spartacus uses native .NET/Mono `System.Data` to connect to OleDB. You have to deal with OleDB configuration for each RDBMS and database. Currently, OleDB works only on Windows. Once configured, to connect to a database managed by OleDB:

```C#
Spartacus.Database.Generic v_database = new Spartacus.Database.Oledb("provider", "127.0.0.1", "port", "service", "user", "password");
```

`provider` is be the name of the RDBMS. If provider is `Oracle` or `Access`, Spartacus handles the connection string properly. Otherwise, Spartacus uses a generic connection string.