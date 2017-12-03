## Default database
By default, Blogifier uses SQLite - file-based database engine that makes application portable and easy to use. Most Windows environments have SQLite installed, if not it is open source and can be downloaded from [project site](https://www.sqlite.org).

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