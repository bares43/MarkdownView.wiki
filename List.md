# ListStyle
* This class describes behavior of lists.
* `ListStyle` inherits from [[MarkdownStyle|MarkdownStyle#markdownstyle]].
* There are two `ListStyle` properties on `MarkdownTheme`. It's `OrderedList` and `UnorderedList`.

## Properties
* `Indentation` (default: 10) - Left indentation of every item of list.
* `Spacing` - Space between bullet and content of item
* `ItemsVerticalSpacing` (default 10) - Vertical spacing between items.
* `ListMargin` (default 0) - Margin of list. It's type of `Thickness`
* `BulletStyleType`
* `BulletSize` (default: 4)
* `BulletFontSize`
* `BulletLineHeight`
* `BulletColor`
* `BulletFontAttributes`
* `BulletVerticalOptions`
* `ItemVerticalOptions`
* `Symbol`
* `CustomCallback`

## Custom symbol
```csharp
UnorderedList = new ListStyle
{
    BulletStyleType = ListStyleType.Symbol,
    Symbol = "=>"
};
```

## Custom bullet
```csharp
UnorderedList = new ListStyle
{
    BulletStyleType = ListStyleType.Custom,
    CustomCallback = (index, list, listItem) =>
    {
        return new Button
        {
            Text = $"{index}."
        };
    }
};
```