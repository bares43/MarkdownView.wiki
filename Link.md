# Link style
* This class describes behavior of links.
* `LinkStyle` inherits from [[MarkdownStyle|Style#markdownstyle]].

# Tap handler
* There are two ways how the link can be open.
  * If user taps on block, where is only one link, the link opens directly.
  * If user taps on block, where is more links, action sheet shows and user can select link to open.
* Default texts in this action sheet are as follows: title is "Open link" and cancel button is "Cancel".
  * It's possible to change these text using `theme.Link.OpenLinkSheetTitle` and `theme.Link.OpenLinkSheetCancel`.
  * If your app is multilingual, you can use you `Resources` as well.
```csharp
theme.Link.OpenLinkSheetTitle = "Select link to open";
theme.Link.OpenLinkSheetCancel = "Cancel this modal";

// multilingual resources
theme.Link.OpenLinkSheetTitle = Resources.AppResources.Markdown_OpenLinkSelector_Title;
theme.Link.OpenLinkSheetCancel = Resources.AppResources.Markdown_OpenLinkSelector_Cancel;
```
<img src="https://github.com/bares43/MarkdownView/blob/dev/Documentation/wiki/link_actionsheet.png" width="320">

## Custom tap handler
* You can also use custom tap handler. This is callback which is called everytime when user taps on one link (or block with more links).
* Input parameter is collection of `LinkData` which is class holding `Link` (the url) and `Text` (text label of link).

```csharp
theme.Link.CustomTapHandler = (List<LinkData> links) =>
{
    // your custom logic how to open links
};
```

```csharp
theme.Link.CustomTapHandler = async (List<LinkData> links) =>
{
    // this method can also be async
};
```

# Autolinks
* Autolinks extension can parse every url in text to clickable link.
* See [official documentation](https://github.com/xoofx/markdig/blob/master/src/Markdig.Tests/Specs/AutoLinks.md) of this plugin.
* This feature is disabled by default. You can enable it by `theme.Link.UseAutolinksExtension = true;`.

# ExternalProtocols
* This property describes protocols, which will be considered as external links.
* Default value is `new List<string> { "http://", "https://", "mailto:", "tel:" };`.
* It's possible to change this by `theme.Link.ExternalProtocols = new List<string> { "myprotocol://" };`.
  * Keep in mind that this settings overrides the default one. You should also keep values `"http://", "https://", "mailto:", "tel:"` there.
* If link isn't considered as external, `RelativeUrlHost` is added before the link. This property can be set on your MarkdownView instance.

# YouTubePreview
* This feature can turns YouTube links to clickable preview of video.
* Set `theme.Link.LoadYouTubePreview = true`.
* These URLs are parsed:
  * https://www.youtube.com/watch?v=CODE
  * https://youtu.be/CODE
  * https://www.youtube-nocookie.com/embed/CODE

<img src="https://github.com/bares43/MarkdownView/blob/dev/Documentation/wiki/youtube_preview.png" width="320">

## Settings of YouTube preview

* These options are not mandatory, however you can customize behavior of this feature.

### GenerateLoadImageUrl
* Default url for loading previews is `https://img.youtube.com/vi/{code}/hqdefault.jpg`.
* You can change this url here. For example load preview in different resolution or from custom server.
* [How to load different resolution of preview](https://ourcodeworld.com/articles/read/1364/how-to-obtain-the-thumbnails-of-any-youtube-video)
```csharp
theme.Link.YouTubePreview = new YouTubePreview
{
    GenerateLoadImageUrl = (VideoPreviewDescriptor vpd) =>
    {
        return $"https://my-custom-url-where-to-load-preview/{vpd.Code}";
    }
};
```

### CustomLoadImage
* This is place where you can add custom caching of previews.
```csharp
theme.Link.YouTubePreview = new YouTubePreview
{
    CustomLoadImage = (VideoPreviewDescriptor vpd) =>
    {
        return ImageSource.FromUri(new Uri($"https://my-custom-url-where-to-load-preview/{vpd.Code}"));
    }
};
```

### TransformView
* Use this for customizing `View` with preview.
* For example you can add `CornerRadius` to the preview.

```csharp
theme.Link.YouTubePreview = new YouTubePreview
{
    TransformView = (Image img, VideoPreviewDescriptor vpd) =>
    {
        return new Frame
        {
            CornerRadius = 10,
            HasShadow = false,
            Padding = new Thickness(0),
        };
    }
};
```