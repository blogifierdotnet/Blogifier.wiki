Application settings only displayed in the administration panel for site administrators. Below are default settings, they all can be overwritten in `appsettings.json` for example:

```
"Blogifier": {
  "EnableLogging": true,
  "UseInMemoryDatabase": true,
  "BlogTheme": "Custom"
}
```

### System settings

| Field| Description | Default value |
| --------- | ----------- | ----------- |
| SingleBlog | Lock down blog-level settings, only admin can set blog logo, theme, title etc | `false` |
| EnableLogging | To enable application logging (need to pass logger from parent application to Blogifier in startup) | `false` |
| UseInMemoryDatabase | To use in-memory database instead of real database provider | `false` |
| ConnectionString | Database connection string | `Server=.\SQLEXPRESS;Database=Blogifier;Trusted_Connection=True` |
| BlogStorageFolder | Location to strore uploaded files and images | `blogifier/data` |
| SupportedStorageFiles | To filter file upload to known file types | `zip,txt,mp3,mp4,pdf,doc,docx,xls,xlsx,xml` |
| AdminTheme | Application administration theme | `Standard` |
| BlogTheme | Application theme (used at `mysite.com/blog` for all blogs) | `Standard` |

### Application settings

| Field| Description | Default value |
| --------- | ----------- | ----------- |
| Title | Default application title | `Blog Name` |
| Description | Default application description | `Short description of the blog` |
| ItemsPerPage | Number of items in the lists | `10` |
| ProfileAvatar | Default profile picture | `/embedded/lib/img/avatar.jpg` |
| ProfileLogo | Default blog logo image | `/embedded/lib/img/logo.jpg` |
| ProfileImage | Default blog background picture | `/embedded/lib/img/home-bg.jpg` |
| PostImage | Default post background picture | `/embedded/lib/img/post-bg.jpg` |

### Troubleshooting

This section is to adjust middleware embedding resources into core application

| Field| Description | Default value |
| --------- | ----------- | ----------- |
| AddContentTypeHeaders | Add content type headers to resource |  `true` |
| AddContentLengthHeaders | Add content length header to resource | `false` |
| PrependFileProvider | When adding static file provider, push it up in providers list | `false` |

### System read-only settings

| Field| Description | Example |
| --------- | ----------- | ----------- |
| WebRootPath | Path to the web root directory | `/root/blogifier/wwwroot` |
| ContentRootPath | Path to blogifier web content | `/root/blogifier` |
| Version | Blogifier.Core application version | `0.5.0` |
| OSDescription | Operating system | `Linux 4.4.0-79-generic #100-Ubuntu SMP Wed May 17 19:58:14 UTC 2017` |