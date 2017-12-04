## Basics
Widgets are standard .NET Core [View Components](https://docs.microsoft.com/en-us/aspnet/core/mvc/views/view-components) that follow some rules and conventions to seamlessly work with Blogifier. Blogifier is server-side application, with code compiled into set of DLLs. For widget to be portable, it also has to be compiled, so that resulting DLL can be dropped into application bin folder and then discovered and enabled at run time. The `Widgets` folder in Blogifier solution contains projects that can be used as examples to follow along. Widgets can be used from displaying simple static HTML content to full-featured mini-application that shares data and services with Blogifier.

## Developing simple widget in Visual Studio
1. Right-click `Widgets` folder in Blogifier solution and add new .NET Core class library project.
2. Set project location to `Packages\Widgets` and project name `Hello`
3. Rename added by default `Class1.cs` into `Hello.cs`
4. Right-click project in solution explorer and select `Edit Hello.csproj`. Copy-paste and save this code:
```
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <TargetFramework>netcoreapp2.0</TargetFramework>
    <product>Blogifier.Widgets.Hello</product>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Microsoft.AspNetCore.All" Version="2.0.0" />
  </ItemGroup>

  <ItemGroup>
    <EmbeddedResource Include="Views\**\*" />
  </ItemGroup>

  <ItemGroup>
    <ProjectReference Include="..\..\..\Blogifier.Core\Blogifier.Core.csproj" />
  </ItemGroup>

</Project>
```
This will add references to ASP.NET Core and Blogifier.Core and also set product name to `Blogifier.Widgets.Hello`. This is needed for Blogifier to discover widget at runtime.

5. Modify `Hello.cs` to look like this:
```
using Microsoft.AspNetCore.Mvc;

namespace Blogifier.Widgets
{
    [ViewComponent(Name = "Hello")]
    public class Hello : ViewComponent
    {
        public IViewComponentResult Invoke()
        {
            return View();
        }
    }
}
```
6. Right-click project in solution explorer, create new folder. Repeat to create this structure: `Views/Shared/Components/Hello`. This is the default location where ASP.NET is looking for component views.
7. Visual Studio will freak out if we try to add view in class library, so we simply copy any `.cshtml` page into `Hello` folder and rename it to `Default.cshtml`.
8. Add HTML content to newly created view, for example:
```
<div>
    HELLO WORLD!
</div>
```
9. Compile and build solution, then copy resulting `Hello.dll` from project's `bin/Debug/netcoreapp2.0` to application (`Blogifier.Web/bin/Debug/netcoreapp2.0`) output folder.
10. Run application and navigate to Admin -> Packages. You should see `Hello` widget listed and clicking `Info` icon show basic information.

## Displaying widget on the page
To display widget output in the blog, open your theme's default view, for example `Blogifier.Web/Views/Blogifier/Themes/OneFour/Index.cshtml` and first add this directive:
```
@inject IComponentHelper helper
```
Then, where you want widget to display, invoke it with this code:
```
@await helper.InvokeAsync(Component, "Hello")
```
Reload page and you should see `HELLO WORLD` text displayed. You could also use standard invoke syntax (`Component.InvokeAsync`) but using Blogifier helper will add error handling around this call and allow enable/disable widget from admin panel.