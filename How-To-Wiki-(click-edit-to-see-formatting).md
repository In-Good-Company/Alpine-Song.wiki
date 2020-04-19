
# HOW TO WIKI
***

[Link to Table of Contents]()

Welcome to your wiki! This is the default page we've installed for your convenience. Go ahead and edit it.

## Markdown, the language of Wiki
***
# HIT EDIT BUTTON TO SEE EXAMPLES IN MARK DOWN

### Phrase Emphasis

*italic*   **bold**
_italic_   __bold__

### Links

Inline:

An [example](http://url.com/ "Title")

Reference-style labels (titles are optional):

An [example][id]. Then, anywhere
else in the doc, define the link:

  [id]: http://example.com/  "Title"

### Images

Inline (titles are optional):

![alt text](/path/img.jpg "Title")

Reference-style:

![alt text][id]

[id]: /url/to/img.jpg "Title"

### Headers

Setext-style:

Header 1
========

Header 2
--------

atx-style (closing #'s are optional):

# Header 1 #

## Header 2 ##

###### Header 6

### Lists

Ordered, without paragraphs:

1.  Foo
2.  Bar

Unordered, with paragraphs:

*   A list item.

    With multiple paragraphs.

*   Bar


You can nest them:

*   Abacus
    * answer
*   Bubbles
    1.  bunk
    2.  bupkis
        * BELITTLER
    3. burper
*   Cunning


### Blockquotes

> Email-style angle brackets
> are used for blockquotes.

> > And, they can be nested.

> #### Headers in blockquotes
> 
> * You can quote a list.
> * Etc.

### Code Spans

`<code>` spans are delimited
by backticks.

You can include literal backticks
like `` `this` ``.

### Preformatted Code Blocks
Indent every line of a code block by at least 4 spaces or 1 tab:

This is a normal paragraph.

    This is a preformatted
    code block.

### Horizontal Rules
Three or more dashes or asterisks:

---

* * *

- - - - 

### Manual Line Break
End a line with two or more spaces:

Roses are red,   
Violets are blue.



## Wiki features
***

This wiki uses the [Markdown](http://daringfireball.net/projects/markdown/) syntax. The [MarkDownDemo tutorial](https://bitbucket.org/tutorials/markdowndemo) shows how various elements are rendered. The [Bitbucket documentation](https://confluence.atlassian.com/x/FA4zDQ) has more information about using a wiki.

Places to practice Markdown include [This Place](https://daringfireball.net/projects/markdown/dingus).

The wiki itself is actually a git repository, which means you can clone it, edit it locally/offline, add images or any other file type, and push it back to us. It will be live immediately.

Go ahead and try:

```
$ git clone https://bitbucket.org/BPFarrell/ar-project.git/wiki
```

Wiki pages are normal files, with the .md extension. You can edit them locally, as well as creating new ones.

## Syntax highlighting
***

You can also highlight snippets of text (we use the excellent [Pygments][] library).

[Pygments]: http://pygments.org/


Here's an example of some Python code:

```
#!python
***

def wiki_rocks(text):
    formatter = lambda t: "funky"+t
    return formatter(text)
```


You can check out the source of this page to see how that's done, and make sure to bookmark [the vast library of Pygment lexers][lexers], we accept the 'short name' or the 'mimetype' of anything in there.
[lexers]: http://pygments.org/docs/lexers/


Have fun!