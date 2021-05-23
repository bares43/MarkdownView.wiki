# Basic usage

* You can customize the rendered markdown using [[Theme]]. Check documenation to see what you can do.

## Using XAML

**ViewModel**
```csharp
public string Content { get; set; }
public MarkdownTheme MarkdownTheme { get; set; }
```

**XAML**
* Don't forget to add `md` namespace.
```xml
<ContentView xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml" xmlns:md="clr-namespace:Xam.Forms.Markdown;assembly=Xam.Forms.Markdown">
    <md:MarkdownView Markdown="{Binding Content}" Theme="{Binding MarkdownTheme}" />
</ContentView>
```

## Using C#
```csharp
var view = new MarkdownView();
view.Markdown = "# Hello world\n\nThis is my first native markdown rendering";
view.Theme = new DarkMarkdownTheme(); // Default is white, you also modify various values
this.Content = view;
```

# How this plugin works
* Markdown is parsed using [Markdig](https://github.com/xoofx/markdig).
* This parsed elements are then rendered to native XF elements (`StackLayout`, `Label` etc.).
