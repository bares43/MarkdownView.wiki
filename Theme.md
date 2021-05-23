# MarkdownTheme

* This class describes all settings for markdown rendering.
* There are two themes included: `LightMarkdownTheme` and `DarkMarkdownTheme`. Both inherit from `MarkdownTheme`.

## Properties
* `Color BackgroundColor`
* [[MarkdownStyle|Style#markdownstyle]] `Paragraph`
* [[MarkdownStyle|Style#markdownstyle]] `Heading1`
* [[MarkdownStyle|Style#markdownstyle]] `Heading2`
* [[MarkdownStyle|Style#markdownstyle]] `Heading3`
* [[MarkdownStyle|Style#markdownstyle]] `Heading4`
* [[MarkdownStyle|Style#markdownstyle]] `Heading5`
* [[MarkdownStyle|Style#markdownstyle]] `Heading6`
* [[MarkdownStyle|Style#markdownstyle]] `Quote`
* [[MarkdownStyle|Style#markdownstyle]] `Separator`
* [[LinkStyle|Link#linkstyle]] `Link`
* [[MarkdownStyle|Style#markdownstyle]] `Code`
* [[ListStyle|List#liststyle]] `OrderedList`
* [[ListStyle|List#liststyle]] `UnorderedList`
* `float Margin` - this is margin of whole block which contains rendered markdown, default value is 10
* `float VerticalSpacing`  - this is vertical spacing between all items (headings, paragraphs, images etc.), default value is 10
* `bool UseEmojiAndSmileyExtension` - enables support for [emojis rendering](https://github.com/xoofx/markdig/blob/master/src/Markdig.Tests/Specs/EmojiSpecs.md), disabled by default

