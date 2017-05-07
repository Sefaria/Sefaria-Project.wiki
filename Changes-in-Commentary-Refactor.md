## New attributes on Index records:

* `dependence` - Values: "Commentary" or "Targum" - to denote commentaries and other potential not standalone texts
* `base_text_titles` - list of strings - the base book(s) this one is dependant on
* `base_text_mapping` - string that matches a key in sefaria.helper.link.AutoLinkerFactory._class_map. So far, two options exist: "one_to_one" and "many_to_one"
* `collective_title` - String value for a group of index records - the former commentator name.  Requires a matching term. 
* `is_cited` - only indexes with this attribute set to True will be picked up as a citation in a text by default

Example:

```
"base_text_titles": [
   "Genesis"
],
"base_text_mapping": "many_to_one",
"collective_title": "Ramban",
"dependence": "Commentary",
"categories": ["Tanakh", "Commentary", "Ramban", "Torah"]  
```

Example Terms API Payload:

```

term_obj = {
    "name": "Ramban",
    "scheme": "commentary_works",
    "titles": [
        {
            "lang": "en",
            "text": "Ramban",
            "primary": True
        },
        {
            "lang": "he",
            "text": u"רמבן",
            "primary": True
        }
    ]
}
full_url = "http://whatever.server.exmp/api/terms/{}".format(urllib.quote("Ramban"))
```

Alternatively, you can use the post_term method located in sources/functions.py in Sefaria-Data:
```

from sources.functions import post_term
term_obj = {
    "name": "Ramban",
    "scheme": "commentary_works",
    "titles": [
        {
            "lang": "en",
            "text": "Ramban",
            "primary": True
        },
        {
            "lang": "he",
            "text": u"רמבן",
            "primary": True
        }
    ]
}
post_term(term_obj)

```
## Category

An important thing that has changed is that the category "Commentary" never comes first in a category list, and there is no more "Commnetary2" category used.

****Each category also requires a matching Hebrew Term!**** So if you are creating a text with a heretofore unknown category, you must add a Hebrew term for it as described above.  

The categories are to be used chiefly to denote where the book will show up in the Sefaria main Table of Contents.
This means that in the above/following example the text "Ramban on Genesis" will show up inside the Torah category, inside the Ramban category which in turn is in the Commentary section of the Tanakh main table of contents section. 


* For a commentary, the category "Commentary" generally comes after one top level category . E.g.
`["Tanakh", "Commentary", "Ramban", "Torah"]`

* In some cases, it comes after two categories, particularly for Talmud. E.g.
`["Talmud","Bavli","Commentary","Rashi"]`
