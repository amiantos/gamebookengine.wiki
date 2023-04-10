# Page Overview

Pages are the core building block of Gamebook Engine.

Pages have three main components: the content, the decisions, and the consequences.

Pages also have an internal semi-optional attribute: type.

## The Content

Page content is plain text formatted with Markdown. There's currently no real limit on how much content you can put in the page, excepting the database level list of what Core Data String type can hold.

### Markdown Support

We use [MarkdownKit](https://github.com/bmoliveira/MarkdownKit#supported-elements) for rendering in iOS, and its Markdown support is relatively limited, but the important things are supported:

```
*italic* or _italics_
**bold** or __bold__
~~strikethrough~~

# Header 1
## Header 2
### Header 3
#### Header 4
##### Header 5
###### Header 6

> Quote

* List
- List
+ List

`code` or ```code```
[Links](http://github.com/ivanbruel/MarkdownKit/)
```