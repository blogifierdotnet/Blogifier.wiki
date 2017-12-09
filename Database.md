## Default database
By default, Blogifier uses SQLite - file-based database engine that makes application portable and easy to use. Most Windows environments already have SQLite installed. If not, it is open source and can be downloaded from [project site](https://www.sqlite.org). Also, there are [multiple clients](https://stackoverflow.com/questions/3332250/windows-gui-tool-for-sqlite3) for different platforms to manage database if needed.

## Initialize database
Blogifier ships with no database - it is created on-the-fly by Entity Framework. `appsettings.json` configuration file holds connection string and initialization option. Default settings (code below) will create new `app.db` database in the `/Data` folder and generate all database tables. After that, `InitializeDatabase` can be set to false (not required, but recommended as it will suppress `if exists` check).
```
"ConnectionStrings": {
  "DefaultConnection": "DataSource=Data\\app.db"
},
"Blogifier": {
  "InitializeDatabase": true
}
```

## Using SQL Server
To use SQL Server instead of SQLite, there just two simple steps. First, change connection string to point to your SQL Server database. For example:
```
"DefaultConnection": "Server=(localdb)\\mssqllocaldb;Database=Blogifier;Trusted_Connection=True;MultipleActiveResultSets=true"
```

Second, update `Startup.cs` to use SQL Server. From:
```
options.UseSqlite(Configuration.GetConnectionString("DefaultConnection"));
```
To:
```
options.UseSqlServer(Configuration.GetConnectionString("DefaultConnection"));
```

## Using other databases
It is possible to use any Entity Framework compatible database (PostrgreSQL, MySQL etc). For this, you would need to install EF provider for specific 3rd party database and follow their instructions.

### For example, to use PostgreSql

Install packages
```
<PackageReference Include="Npgsql.EntityFrameworkCore.PostgreSQL" Version="2.0.0" />
<PackageReference Include="Npgsql.EntityFrameworkCore.PostgreSQL.Design" Version="1.1.1" />
```

Modify connection string
```
"DefaultConnection": "User ID=appuser;Password=YourPwd;Host=localhost;Port=5432;Database=Blogifier;Pooling=true;"
```

Use PostgreSql in startup
```
options.UseNpgsql(Configuration.GetConnectionString("DefaultConnection"));
```

## Manually generate SQL scripts
To manually generate provider specific SQL script, in Visual Studio go to Tools -> Nuget Package Manager -> Package Manager Console and run these commands

```
Script-Migration -from 0 -c ApplicationDbContext
Script-Migration -from 0 -c BlogifierDbContext
```