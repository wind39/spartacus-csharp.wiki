**Spartacus.Database** is able to connect to the most known RDBMS systems. Following are some instructions to connect to each supported RDBMS.

* **1. Databases hosted by standalone RDBMS servers**
* 1.1. Firebird
* 1.2. MySQL
* 1.3. PostgreSQL
* 1.4. Microsoft SQL Server
* 1.5. Oracle
* **2. Embedded databases**
* 2.1. SQLite
* 2.2. Microsoft Access
* 2.3. Firebird Embedded
* 2.4. Microsoft SQL Server Compact Edition
* **3. In-Memory databases**
* 3.1. SQLite
* **4. Databases configured to be accessed through ODBC or OleDB**
* 4.1. ODBC
* 4.2. OleDB

Please note that in order to use Spartacus, you need to reference Spartacus.dll as well as packages *System.Data* and *System.Xml* in your C# project.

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

By defaul, Spartacus enables MSSQL Integrated Security. If you want to disable it, you must connect this way:

```C#
Spartacus.Database.Generic v_database = new Spartacus.Database.SqlServer("localhost", "1433", "testdb", "dba", "password", false);
```

### 1.5. Oracle

Spartacus uses [Oracle ODP.NET Managed Driver](https://www.nuget.org/packages/Oracle.ManagedDataAccess/) to connect to Oracle servers. To connect to an Oracle database:

```C#
Spartacus.Database.Generic v_database = new Spartacus.Database.Oracle("127.0.0.1", "1521", "xe", "system", "password");
```

## 2. Embedded databases

### 2.1. SQLite

Spartacus uses [Mono SQLiteClient](http://www.mono-project.com/docs/database-access/providers/sqlite/) to handle SQLite connections. SQLite databases are usually .DB files. You have to deal with file permissions in your own operating system. To connect to a SQLite file, first you will need to do the following steps (if you are on OS X, this steps are not necessary, since SQLite is included in the operating system):

1. Go to https://github.com/wind39/spartacus/tree/master/Spartacus/lib/sqlite and download the SQLite native library, according to your operating system and architecture;
2. Put it in the same folder as your EXE will be, or in your `bin` folder if your project is an ASP.NET website;
3. Include `.:bin` in your `LD_LIBRARY_PATH`.

Now you can:

```C#
Spartacus.Database.Generic v_database = new Spartacus.Database.Sqlite("example.db");
```


### 2.2. Microsoft Access

Spartacus uses [UCanAccess](http://ucanaccess.sourceforge.net/site.html) and [IKVM.NET](http://www.ikvm.net/) to handle Microsoft Access connections. Note that this works regardless of the operating system and does not require Microsoft Office to be installed. Microsoft Access databases are usually .MDB or .ACCDB files. You have to deal with file permissions in your own operating system. To connect to a Microsoft Access file, first you will need to do the following steps:

1. Go to https://github.com/wind39/spartacus/tree/master/Spartacus/lib/access and download all .DLL files;
2. Put them in the same folder as your EXE will be, or in your `bin` folder if your project is an ASP.NET website.

Now you can:

```C#
Spartacus.Database.Generic v_database = new Spartacus.Database.Access("example.mdb");
```


### 2.3. Firebird Embedded

Spartacus uses [Firebird .NET Provider](http://www.firebirdsql.org/en/net-provider/) to handle Firebird Embedded connections. Note that this works only on Microsoft Windows. Firebird Embedded databases are usually .FDB or .GDB files. You have to deal with file permissions in your own operating system. To connect to a Firebird Embedded file, first you will need to do the following steps:

1. Go to https://github.com/wind39/spartacus/tree/master/Spartacus/lib/fbembed/windows_x86 and download all .DLL files;
2. Put them in the same folder as your EXE will be, or in your `bin` folder if your project is an ASP.NET website.

Now you can:

```C#
Spartacus.Database.Generic v_database = new Spartacus.Database.FbEmbed("example.fdb");
```


### 2.4. Microsoft SQL Server Compact Edition

Spartacus uses [SQLCE .NET Provider](https://www.nuget.org/packages/Microsoft.SqlServer.Compact/) to handle SQL Compact connections. Note that this works only on Microsoft Windows. SQL Compact databases are usually .SDF files. You have to deal with file permissions in your own operating system. To connect to a SQL Compact file, first you will need to do the following steps:

1. Go to https://github.com/wind39/spartacus/tree/master/Spartacus/lib/sqlce/windows_x86 and download all .DLL files;
2. Put them in the same folder as your EXE will be, or in your `bin` folder if your project is an ASP.NET website.

Now you can:

```C#
Spartacus.Database.Generic v_database = new Spartacus.Database.Sqlce("example.fdb");
```


## 3. In-Memory databases

### 3.1. SQLite

SQLite provides a way to embed an entire database on your application RAM. Of course, once your program starts, your database is empty, and when your program stops, all data is lost. Also, you can't lose your connection, because once you connect again, the in-memory database is recreated. Despite its limitations, this kind of connection is useful for many applications, such as in-memory database caches.

To connect to an in-memory database, first you will need to do the following steps (if you are on OS X, this steps are not necessary, since SQLite is included in the operating system):

1. Go to https://github.com/wind39/spartacus/tree/master/Spartacus/lib/sqlite and download the SQLite native library, according to your operating system and architecture;
2. Put it in the same folder as your EXE will be, or in your `bin` folder if your project is an ASP.NET website;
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