# MarkdownTheme

* This class describes all settings for markdown rendering
* There are two themes included: `LightMarkdownTheme` and `DarkMarkdownTheme`. Both inherit from `MarkdownTheme`.

## Properties
* `Color BackgroundColor`
* [[MarkdownStyle]] `Paragraph`
* [[MarkdownStyle]] `Heading1`
* [[MarkdownStyle]] `Heading2`
* [[MarkdownStyle]] `Heading3`
* [[MarkdownStyle]] `Heading4`
* [[MarkdownStyle]] `Heading5`
* [[MarkdownStyle]] `Heading6`
* [[MarkdownStyle]] `Quote`
* [[MarkdownStyle]] `Separator`
* [[LinkStyle|Link#linkstyle]] `Link`
* [[MarkdownStyle]] `Code`
* [[ListStyle|List#liststyle]] `OrderedList`
* [[ListStyle|List#liststyle]] `UnorderedList`
* `float Margin` - this is margin of whole block which contains rendered markdown, default value is 10
* `float VerticalSpacing`  - this is vertical spacing between all items (headings, paragraphs, images etc.), default value is 10
* `bool UseEmojiAndSmileyExtension` - enables support for [emojis rendering](https://github.com/xoofx/markdig/blob/master/src/Markdig.Tests/Specs/EmojiSpecs.md), disabled by default

