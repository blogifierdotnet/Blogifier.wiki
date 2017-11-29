Allows to import posts and resources (images, file attachments) from specified RSS feed. This option works for most blogs that expose posts over standard RSS feed

### Save RSS feed to local drive as XML file.
For example, I can go to `http://rtur.net/blog/syndication.axd?maxitems=1000` in Chrome browser and, when page loaded, right-click and save as `MyBlog.xml` to local `c:` drive.

### Load feed into Blogifier
In the Blogifier admin panel, go to settings -> advanced -> import RSS. Enter `c:\MyBlog.xml` as RSS URL and click `Import`. All your posts should be loaded into Blogifier.

Note that you can also skip step #1 and just enter `http://rtur.net/blog/syndication.axd?maxitems=1000` as RSS URL in the import form, but if you have large number of posts it can take some time to process and having feed locally makes it faster and prevents connection time out.

Also, `?maxitems=12345` is specific to BlogEngine.NET, other blogs may have different ways to let you specify maximum number of items to export to RSS feed, or create RSS export from control panel or some other way.

| Field| Description |
| --------- | ----------- |
| RSS Url | RSS feed, can be web URL or file path. For example: `http://site.com/rss` or `c:\files\rss.xml` |
| Domain | Optional, helps to resolve relative paths. For example `http://site.com/blog` |
| Import Images | Download post images to your blog |
| Import Attachments | Download file attachments to your blog|
