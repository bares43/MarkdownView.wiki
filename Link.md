* This class describes behavior of links. `LinkStyle` inherits from [[MarkdownStyle|MarkdownStyle#markdownstyle]]

# Tap handler

# Autolinks

# YouTubePreview
* This feature can turns YouTube links to clickable preview of video
* Set `theme.Link.LoadYouTubePreview = true`
* These URLs are parsed:
  * https://www.youtube.com/watch?v=CODE
  * https://youtu.be/CODE
  * https://www.youtube-nocookie.com/embed/CODE

<img src="https://github.com/bares43/MarkdownView/blob/dev/Documentation/wiki/youtube_preview.png" width="320">

## Settings of YouTube preview

* These options are not mandatory, however you can customize behavior of this feature.

### GenerateLoadImageUrl
* Default url for loading previews is `https://img.youtube.com/vi/{code}/hqdefault.jpg`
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
* Use this for customizing `View` with preview
* For example you can add `CornerRadius` to the preview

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