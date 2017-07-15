Custom fields are extensibility points, they let you add arbitrary key/value pairs that your custom theme or component can use without having to deal with database complexities. Currently, it is static list of social links and Disqus script, but they will evolve and become dynamic going forward. Developers will be able to define custom field in the theme/component and blogger can manage it in the Admin.

### Social buttons
There is predefined number of social buttons, site admin can configure them in the application settings:
```
"Blogifier": {
"SocialButtons":
  {
    "Google": "https://plus.google.com/u/0/",
    "Twitter": "https://twitter.com/blogifierdotnet",
    "Github": "https://github.com/blogifierdotnet",
    "Instagram": "https://www.instagram.com",
    "Facebook": "https://www.facebook.com/blogifierdotnet"
  }
}
```
Now they will be available within any theme via model, for example standard theme uses them (abbreviated):
```
var social = Model.SocialButtons;

@if (social.ContainsKey("Google") && !string.IsNullOrEmpty(social["Google"]))
{
  <a href='@social["Google"]'><i class="fa fa-google"></i></a>
}
```
Additionally, every blogger can customize links from `admin/settings/custom` - values set in there will be applied for all blogger pages and ignored on shared (home, search etc).

Note that leaving value empty will remove button from the list.