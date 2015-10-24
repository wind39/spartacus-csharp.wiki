**Spartacus.Database** is able to connect to the most known RDBMS systems. Following are the instructions to connect to each supported RDBMS.

### Firebird

Spartacus uses [Firebird .NET Provider](http://www.firebirdsql.org/en/net-provider/) to connect to Firebird servers. Firebird databases are usually .FDB or .GDB files. You have to deal with file permissions for the Firebird server, in your own operating system.
To connect to a Firebird database:

```C#
Spartacus.Database.Generic v_database = new Spartacus.Database.Firebird("127.0.0.1", "/work/example.fdb", "sysdba", "masterkey");
```

This will connect to the `/work/example.fdb` file through the port 3050 on localhost. If your Firebird server is listening to another port, you can do:

```C#
Spartacus.Database.Generic v_database = new Spartacus.Database.Firebird("127.0.0.1", "3051", "/work/example.fdb", "sysdba", "masterkey");
```