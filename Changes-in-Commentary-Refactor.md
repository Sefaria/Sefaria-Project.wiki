## New attributes on Index records:

* "dependence", # Values: "Commentary" or "Targum" - to denote commentaries and other potential not standalone texts
* "base_text_titles", # list of strings - the base book(s) this one is dependant on
* "base_text_mapping", # string that matches a key in sefaria.helper.link.AutoLinkerFactory._class_map
* "collective_title", # String value for a group of index records - the former commentator name.  Requires a matching term. 
* "is_cited",  # only indexes with this attribute set to True will be picked up as a citation in a text by default

Example:

```
"base_text_titles": [
   "Genesis"
],
"base_text_mapping": "commentary_increment_base_text_depth",
"collective_title": "Ramban",
"dependence": "Commentary",
"categories": ["Tanakh", "Commentary", "Ramban", "Torah"]  
```

Example Terms API Payload:

```
term_title = "Tester"
term_obj = {
    "name": term_title,
    "scheme": "Test Terms",
    "titles": [
        {
            "lang": "en",
            "text": term_title,
            "primary": True
        },
        {
            "lang": "he",
            "text": u"מונח לדוגמא",
            "primary": True
        }
    ]
}
full_url = "http://whatever.server.exmp/api/terms/{}".format(urllib.quote(term_title))
```
## Category

The category "Commentary" never comes first in a category list, and there is no more "Commnetary2" category used.

* For a commentary, the category "Commentary" generally comes after one top level category . E.g.
`["Tanakh", "Commentary", "Rashi"]`

* In some cases, it comes after two categories, particularly for Talmud. E.g.
`["Talmud","Bavli","Commentary","Rashi"]`
