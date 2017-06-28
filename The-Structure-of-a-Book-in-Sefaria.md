# Index and Versions

Each "book" in Sefaria has a single index and one or more versions.

## The Index
The Index of a book contains meta-data about the book, such as who the author is, how the book is categorized in our library and information about the structure of the book - referred to as the book's "Schema".

## Versions
Each index may have one or more Versions associated with it. Versions may be in different languages, but each version must be structured exactly the same. For example, on Genesis we have 18 versions at the time this was written - in multiple languages including Hebrew, English, French, Spanish and German. While each version may differ slightly in it's text, they all follow the exact same structure. When retrieving texts from any version, one should be able to get that versions edition of the text. 
For example, here is the text for _Genesis 1:1_ across several of our versions:

בראשית ברא אלהים את השמים ואת הארץ

בְּרֵאשִׁית בָּרָא אֱלֹהִים אֵת הַשָּׁמַיִם וְאֵת הָאָרֶץ׃

In the beginning God created the heaven and the earth.

[de] Elokim destes céus e desta terra.

In the beginning God created the heavens and the earth.

In the beginning God created the heaven and the earth.

# The Index Schema
The structure of a book is defined in the Index schema. For information on how to create a Schema, please refer to [Index Records for Simple & Complex Texts](https://github.com/Sefaria/Sefaria-Project/wiki/Index-Records-for-Simple-%26-Complex-Texts). A schema is essentially a tree, with named nodes as required. The leaves of the tree will be `JaggedArrayNodes`.

## JaggedArrayNodes and JaggedArrays
The text in Sefaria is structured in JaggedArrays - nested arrays, with the lowest level being an array of strings. The position of an item in the array reflects the structural information about that item. 

Let's illustrate this with an example: A simple schema that consists of a single `JaggedArrayNode`. The entire book exists within a single array:

`[['verse 1', 'verse 2'], ['foo'], ['hello', 'world', 'foo', 'bar']]`

The first item below the root is itself an array which represents the first chapter. The "chapter" is just an array of strings - where each string represents a verse.

### Sections and Segments
In Sefaria, we refer to the strings at the bottom of the JaggedArray as **segments**. The arrays that contain those strings are called **sections**. In general, segments reflect the maximum resolution that we are capable of reaching in a given text - one cannot directly reference a part of a segment.

## Going Below the Segment level
On occasion it becomes necessary to convey information about a specific word or location within a segment. A common example is text formatting - the structure we outlined so far does not allow for any method of telegraphing that some words need to be formatted in one way or another.

A common solution is to use html/xml tags within a segment. A major drawback of this is that such data is version specific. Unfortunately, this is the best method we currently have for including sub-segment level data.

### Text Formatting
Formatting text is relatively straightforward. One must only wrap the text that is to be formatted in an appropriate html tag. So, if I wish to mark a word as bold, I would simply wrap it in a \<b> tag. This is commonly used in commentaries that start off with a quote from the text they are commenting on (דיבור המתחיל).

### Footnotes
Footnotes contain two parts - a marker (usually a number) and text. Footnotes can be added to text using a \<sup> tag and an \<i class="footnote> tag for the marker and text respectively. An example of a segment with a footnote:

Lorem ipsum dolor sit amet, \<sup>1\</sup>\<i class="footnote>The text inside the footnote\</i>consectetur adipiscing elit.  