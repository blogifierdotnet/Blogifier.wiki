Global application settings can be overwritten in the `appsettings.json` file. For example:

```
"Blogifier": {
  "InitializeDatabase": true,
  "BlogAdminFolder": "Views/Blogifier/Admin",
  "ProfileAvatar": "/admin/img/avatar.png",
  "BlogStorageFolder": "data"
}
```

### Default settings

| Field| Description | Default value |
| --------- | ----------- | ----------- |
| BlogRoute | Default is for `site.com/blog`. If empty string, blog takes over site root (`site.com`) | `blog/` |
| EnableLogging | Enable logging (if configured in the website) | `false` |
| UseInMemoryDatabase | Mostly used for unit testing | `false` |
| InitializeDatabase | To create database on the fly. Set to `false` after deployment. | `true` |
| ConnectionString | Database connection string. | `DataSource=Data\\app.db` |
| BlogStorageFolder | Location for downloaded files | `blogifier/data` |
| BlogAdminFolder | Location for admin views | `Views/Embedded/Admin` |
| BlogThemesFolder | Blog themes location | `Views/Blogifier/Themes` |
| ProfileAvatar | Avatar image | `/embedded/lib/img/avatar.jpg` |
| PkgSettingsLayout | Common layout for widget settings | `~/Views/Blogifier/Admin/_Layout/_PackagesSettings.cshtml` |
| SupportedStorageFiles | File types allowed for upload to data storage | zip,txt,mp3,mp4,pdf,doc,docx,xls,xlsx,xml |