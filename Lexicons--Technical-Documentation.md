A Lexicon in Sefaria is at minimum composed of a `Lexicon` object for the whole work, and `LexiconEntry` objects for each entry.  Additionally, it can have `WordForm` objects for each written expression of a word in the lexicon.  If the Lexicon is to be viewed as a text in its own right, it needs to have an `Index` record with special fields, and can optionally have a `Version` record for any non-entry textual content (for e.g. introductory text.) 


## Lexicon

	Example:
```
		{
		 'name': 'Klein Dictionary',
		 'language': 'heb.modern',
		 'to_language': 'eng',
		 'text_categories': [],
		 'source': 'Klein Dictionary',
		 'attribution': 'Ezra Klein',
		 "index_title": index_title,
		 "version_title": version_title,
		 "version_lang": version_lang
		}
```

## Lexicon Entry
When a Lexicon is to be presented as a text in itself (with an Index record), the Lexicon Entries are arranged as a [doubly linked list](https://wiki.c2.com/?DoubleLinkedList), with each entry having a pointer to the entries before and after. 
	
	
## WordForm
lookups 
- can have many 
- point to LexiconEntry objects
	
Example:

```	
	{ 
    "form" : "פתיח", 
    "lookups" : [
        {
            "parent_lexicon" : "Klein Dictionary", 
            "headword" : "פָּתֽיחַ ᴵ"
        }
    ], 
    "c_form" : "פתיח", 
    "refs" : [
        "Eruvin 24b:4", 
        "Megillah 26b:13"
    ], 
    "generated_by" : "prefix_adder_1"
}
```

## Index

## Version  

	Necessary for any regular (non-definition) text
