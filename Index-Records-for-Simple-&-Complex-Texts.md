**This document is in progress.  It describes the new format of Index records that will be live once the development on the [r3](https://github.com/blockspeiser/Sefaria-Project/tree/r3) branch is pushed to master**

# Overview 
For the first couple years, all texts in Sefaria has a Book-Chapter-Verse kind of structure, and were stored as Jagged Arrays - arrays of arrays.  In the beginning of 2015, we completed a reactor of our text structures, allowing us to support more complex text formats, including texts with introductions, multiple sections with differing structures, overlapping reference schemas that differ from the storage format, named sections, and sections that are referred to both by name and by number.  We believe that this will allow us to support a broad range of text structures.

And it can make index records quite a bit more complicated. 

#Structure of an Index record
## Required Attributes
* `schema` (A dictionary, see [Index Schemas](#index-schemas) below)
* `categories` (array of strings)
* `title` (string) - This field is the PK of the Index record.  It's value should be identical to the 'key' field of the root schema node.

## Optional Attributes
* `alt_structs` (A dictionary, see [Alternate Structures](#alternate-structures) below)
* `order` (array of integers)

# Index Schemas
Text structures are trees made up of nodes.
In the Python code, these are nodes are instances of the class `sefaria.model.schema.SchemaNode` and its children.  The trees are stored in the database and transmitted through the API in a serialized form. 

## Serialized form
The simplest Index records in the system have schema trees with just one node - a content node.  Specifically, they have a JaggedArrayNode, which is a type of content node.  

### Simple Schemas (Single Node Trees)
Content nodes describe a repeating structure that text can be stored in.  Currently they are all JaggedArrayNodes - they describe a jagged array (array of arrays) structure.  

An example of a is the book of Genesis.  The text for Genesis is stored in a depth 2 jagged array - An array with 50 elements, each representing a chapter, and each element being an array containing strings, which are verses. 

The content for this book looks like this:
```
[["Verse 1:1", "Verse 1:2", ...]["Verse 2:1", "Verse 2:2", ...][...]]
```

The Index schema describing the book looks like this.  (We'll discuss the contents below.):
```
{
	"key" : "Genesis",
	"nodeType" : "JaggedArrayNode",
	"nodeParameters" : {
		"lengths" : [ 
			50, 
			1533
		],
		"depth" : 2,
		"sectionNames" : [ 
			"Chapter", 
			"Verse"
		],
		"addressTypes" : [ 
			"Integer", 
			"Integer"
		]
	},
	"titles" : [ 
		{
			"lang" : "en",
			"text" : "Genesis",
			"primary" : true
		}, 
		{
			"lang" : "en",
			"text" : "Bereshit"
		}, 
		{
			"lang" : "he",
			"text" : "בראשית",
			"primary" : true
		}
	]
}
```
The first two are pretty easy:
* `key`: a text field.  For a single node schema like this, the value of "key" is the same as the value of the "title" field on the Index record.  
* `nodeType`: This corresponds to a related class in the Python code. The value above, `JaggedArrayNode`, is currently the only one that is always used for single-node classes. 

The other two are a bit more complex:
* `titles`: is an array of dictionaries specifying titles for this node. (For the full description of how titles work, see [Titles](#titles) below) Each title dictionary has two required keys:
    * `text`: the title string
    * `lang`: either "en" or "he"
    * and optionally, `primary`: this field needs to be present and true for exactly one Hebrew and one English title.
 
* `nodeParameters`:  a dictionary of parameters describing the jagged array. 
    * `depth`: Integer: the depth of the Jagged Array
    * `addressTypes`: Array with `depth` number of values, each one indicating how that level of the jagged array is addressed.  Most commonly, these values are `Integer`, but could also be `Talmud`, or some less common values defined in `safaria.model.schema`
    * `sectionNames`: Array with `depth` number of values, each one a string name for that level of the jagged array, e.g. `["Chapter","Verse"]`
    * and optionally, `lengths`: Array with up to `depth` number of values, each one an integer specifying how many element exist at that level of the jagged array.

### Complex Schemas (Multi-Node Trees)

Texts which are more complex than a simple Jagged Array need a complex Index schema.  Complex schemas are always structured as trees made up of many nodes.  Each node has a key and titles, and either has other nodes as children, or else describes Jagged Array content, as the node above does.  

Let's look at a moderately complex text, and then at the Index Schema that describes it.
This text has an introduction section, a main body, and a conclusion. 
The introduction and conclusion both have a series of paragraphs, while the main body is structured as chapter and section. 

The text looks like this.  
```
{
    "Introduction": ["Intro Paragraph 1", "Intro Paragraph 2", ...],
    "Contents": [["Chapter 1, Section 1", "Chapter 1, Section 2"],["Chapter 2, Section 1", "Chapter 2, Section 2"], ...],
    "Conclusion": ["Conclusion Paragraph 1", "Conclusion Paragraph 2", ...]
}

```

The Index record looks like this:
```
{
    "key": "Example Book",
    "titles": [
        {
            "lang": "en",
            "text": "Example Book",
            "primary": True
        },
        {
            "lang": "he",
            "text": "דוגמא",
            "primary": True
        }
    ],
    "nodes": [
        {
            "key": "Introduction",
            "titles": [
                {
                    "lang": "en",
                    "text": "Introduction",
                    "primary": True
                },
                {
                    "lang": "en",
                    "text": "Intro",
                },
                {
                    "lang": "he",
                    "text": "הקדמה",
                    "primary": True
                }
            ],
            "nodeType": "JaggedArrayNode",
            "nodeParameters": {
                "depth": 1,
                "sectionNames": [
                    "Paragraph"
                ],
                "addressTypes": [
                    "Integer"
                ]
            },
        },
        {
            "key": "Contents",
            "titles": [
                {
                    "lang": "en",
                    "text": "Contents",
                    "primary": True
                },
                {
                    "lang": "he",
                    "text": "תוכן",
                    "primary": True
                }
            ],
            "nodeType": "JaggedArrayNode",
            "nodeParameters": {
                "depth": 2,
                "sectionNames": [
                    "Chapter",
                    "Section"
                ],
                "addressTypes": [
                    "Integer",
                    "Integer"
                ]
            },
        },
        {
            "key": "Conclusion",
            "titles": [
                {
                    "lang": "en",
                    "text": "Conclusion",
                    "primary": True
                },
                {
                    "lang": "en",
                    "text": "Ending",
                },
                {
                    "lang": "he",
                    "text": "סיום",
                    "primary": True
                }
            ],
            "nodeType": "JaggedArrayNode",
            "nodeParameters": {
                "depth": 1,
                "sectionNames": [
                    "Paragraph"
                ],
                "addressTypes": [
                    "Integer"
                ]
            }
        }
    ]
}
```

The root node in the schema, besides the required `key` and `titles` attributes, has an attribute called `nodes`.  This is a list of dictionaries, each of those dictionaries itself containing a node.  Look at the keys of each of those children.  They match the keys of the dictionary of the text.  Each of those children nodes in the Index record describes how that section of the text is structured.  

These trees can descend to any depth.  A text like the Mishnah Torah contains many nodes: general introductions followed by 14 books, each with an introductory verse and then many sections, and then each section has chapters and laws. 


# Titles
Above we saw a few cases of simple node titling.  For all of these, the node titles were listed explicitly on the node.  That is one of three potential ways that nodes can be titled.  They can also refer to a shared title (or "term"), shared by many nodes across the library, or they can be an untitled 'default' node.  These options are discussed below, but first, let's look at how titles of nodes in a complex tree are put together. 

## How titles are put together 
The full title of any node is built up from the title of all of its parents, in order.  

## Title Nodes
As we said above, each title dictionary has two required keys:
    * `text`: the title string
    * `lang`: either "en" or "he"
    * and optionally, `primary`: this field needs to be present and true for exactly one Hebrew and one English title.
   * presentation

## Shared Titles (Terms)
## Default Nodes

Text:
```
{
"Introduction": ["Intro Paragraph 1", "Intro Paragraph 2", ...],
"default": [["Chapter 1, Section 1", "Chapter 1, Section 2"],["Chapter 2, Section 1", "Chapter 2, Section 2"], ...],
"Conclusion": ["Conclusion Paragraph 1", "Conclusion Paragraph 2", ...]
}

```

Index Record:
The Index record looks like this:
```
{
    "key": "Example Book",
    "titles": [
        {
            "lang": "en",
            "text": "Example Book",
            "primary": True
        },
        {
            "lang": "he",
            "text": "דוגמא",
            "primary": True
        }
    ],
    "nodes": [
        {
            "key": "Introduction",
            "titles": [
                {
                    "lang": "en",
                    "text": "Introduction",
                    "primary": True
                },
                {
                    "lang": "en",
                    "text": "Intro",
                },
                {
                    "lang": "he",
                    "text": "הקדמה",
                    "primary": True
                }
            ],
            "nodeType": "JaggedArrayNode",
            "nodeParameters": {
                "depth": 1,
                "sectionNames": [
                    "Paragraph"
                ],
                "addressTypes": [
                    "Integer"
                ]
            },
        },
        {
            "key": "default",
            "default": True,
            "nodeType": "JaggedArrayNode",
            "nodeParameters": {
                "depth": 2,
                "sectionNames": [
                    "Chapter",
                    "Section"
                ],
                "addressTypes": [
                    "Integer",
                    "Integer"
                ]
            },
        },
        {
            "key": "Conclusion",
            "titles": [
                {
                    "lang": "en",
                    "text": "Conclusion",
                    "primary": True
                },
                {
                    "lang": "en",
                    "text": "Ending",
                },
                {
                    "lang": "he",
                    "text": "סיום",
                    "primary": True
                }
            ],
            "nodeType": "JaggedArrayNode",
            "nodeParameters": {
                "depth": 1,
                "sectionNames": [
                    "Paragraph"
                ],
                "addressTypes": [
                    "Integer"
                ]
            }
        }
    ]
}
```

If a node has `"default": True`, then its key must be `default` and it can not have titles or a shared title. 


# Alternate Structures



------- etc -------

### Intermediate Nodes (Structure Nodes)
A structure node has one required members:
* "nodes":  An ordered list of dictionaries: the nodes under this node.  

    	{
    		"nodes" : [
    			{ <structure or content node...> }
    			{ <structure or content node...> }
    		]
    	}




## Every Node
* every node has a 'key' field.   The 'key' field of the root node has identical value to the 'title' field of its Index record. 
The 'key' field is what is used in the version document as the key to the node
* Every nodes has either explicit titles, a reference to a term node, or is marked 'default':True.
* Only one content node among siblings may be marked as default.  If the title points to the parent structure node, reference interpretation continues with the default.  (e.g. a reference - "Mishnah Torah, Foundations of the Law 5:7", gets mapped to ["Mishnah Torah"]["Foundations of the Law"]["Laws"][5][7].  The ["Laws"] is implied but not explicit. It gets added in to distinguish from its sibling node ["introduction"].)  
* The string keys of nodes are not the titles, they are keys for the storage format.  Only explicit or shared "titles" nodes are used as titles. 
* Every "titles" list must have one and only one title marked a "primary" for each language present. 
* There must be an English title.
* The "presentation" field of a title indicates how it combines with earlier titles.  Possible values: 
  * "combined" - in referencing this node, earlier titles nodes are prepended to this one   (default)
  * "alone" - this node is reference by this title alone
  * "both" - this node is addressable both in a combined and a alone form. 

**explicit titles**

     "titles" : [
     	{
			"lang": "en",
			"text": "Eight Chapters",
			"primary": true
			"presentation": "alone"
     	},
     	{
			"lang": "he",
			"text": "שמנה פרקים",
			"primary": true
 			"presentation": "alone"
     	},
     	{
			"lang": "en",
			"text": "Introduction",
     	},
     	{
			"lang": "he",
			"text": "הקדמה",
     	}
     ]


# Structure of Version documents
Version documents are currently stored in the 'texts' collection, and the textual content is stored as a jagged array in the attribute 'chapter'. 

The collection will be moved from 'texts' to 'version', and the attribute 'chapter' renamed to 'content'.  The structure of the document in the 'content' attribute is defined by the Index record. 




#Odds and Ends
* There are outliers in how texts are formatted.  E.g. in the Shulchan Aruch, the words of the R. Yosef Caro and of the Rema are presented within a single section (Sif), often trading back and forth more than once.  Many of these outliers can be addressed by creating a subclass of Index_Content_Node that deals with the peculiarities of the particular situation. 
* Regarding using Regex to find one of many strings (http://stackoverflow.com/a/842871/213042). We may want to look into C based automata compiled regex. (http://code.google.com/p/re2/ with https://github.com/facebook/pyre2 or https://github.com/axiak/pyre2)


#Questions
* "title" is now used as a primary key of Index.  With this refactor, what happens to the old "title" node?
     * keep title node on Index record, but use it only as key.  Copy the current title to the 'default' title of the root structure node and to it's 'key' field. 
* What of "Commentary" Index records?
     * Leave as is
* For the sake of presentation on the TOC - To what depth do we present?  Do we stop at the root?  Different for different books?  
* Structure nodes don't have names yet.  E.g. How do I know that Sefer Mada is a book, or section, or whatever?
* All the books in Rambam have the same structure.  Can we define that once and reference it?
* Do we support references to intermediate structure nodes?  Should it be a matter of a boolean flag? What about references to nodes that have a default child?
* Delimiters between nodes.  Can we define just one, e.g. space? Probably not. Proliferation is a pain.
* chained default? theoretically possible, but has weird possibilities?
* Do nodes that have title 'alone' get shown on TOC? If so - they need categories.  

#What has to change on the client level:
* In TOC and texts page - counts api
* Next / Prev 
* Change building of TOC and/or make a book TOC page
* Text browser on source sheet & discussion page

#Examples
##Job
          "nodeParameters": {
                 "depth": 2, 
                 "addressTypes": ["Integer","Integer"], 
                 "sectionNames": ["Chapter","Verse"],
                 "lengths": [42, 1070]

##Talmud Shabbat - nodeType and nodeParameters

     {
           "nodeType": "JaggedArrayNode"
           "nodeParameters": {
                 "depth": 2, 
                 "addressTypes": ["BavliDafAmud","Integer"], 
                 "sectionNames": ["Page","Line"]
                 "lengths": [82, 5023]

           }
     }

##Jerusalem Talmud Shabbat - nodeType and nodeParameters

     {
           "nodeType": "JaggedArrayNode"
           "nodeParameters": {
                 "depth": 2, 
                 "addressTypes": ["YerushalmiDafAmud","Integer"], 
                 "sectionNames": ["Page","Line"]
           }
     }

## Mishna Torah - schema nodes
### Index Record
```
{
    "titles": [
        {
            "lang": "en",
            "text": "Mishna Torah",
            "primary": True
        },
        {
            "lang": "en",
            "text": "Rambam"
        },
        {
            "lang": "he",
            "text": "משנה תורה",
            "primary": True
        }
    ],
    "nodes": [
        {
            "key": "Introduction",
            "titles": [
                {
                    "lang": "en",
                    "text": "Introduction",
                    "primary": True
                },
                {
                    "lang": "he",
                    "text": "הקדמה",
                    "primary": True
                }
            ],
            "nodes": [
                {
                    "key": "Transmission",
                    "titles": [
                        {
                        "lang": "en",
                        "text": "Transmission",
                        "primary": True
                        }
                    ],
                    "nodeType": "JaggedArrayNode",
                    "nodeParameters": {
                        "depth": 1,
                        "addressTypes": ["Integer"],
                        "sectionNames": ["Paragraph"]
                    }
                },
                {
                    "key": "List of Positive Mitzvot",
                    "titles": [
                        {
                        "lang": "en",
                        "text": "List of Positive Mitzvot",
                        "primary": True
                        }
                    ],
                    "nodeType": "JaggedArrayNode",
                    "nodeParameters": {
                        "depth": 1,
                        "addressTypes": ["Integer"],
                        "sectionNames": ["Mitzvah"]
                    }
                },
                {
                    "key": "List of Negative Mitzvot",
                    "titles": [
                        {
                        "lang": "en",
                        "text": "List of Negative Mitzvot",
                        "primary": True
                        }
                    ],
                    "nodeType": "JaggedArrayNode",
                    "nodeParameters": {
                        "depth": 1,
                        "addressTypes": ["Integer"],
                        "sectionNames": ["Mitzvah"]
                    }
                }
            ]

        },
        {
            "key": "Sefer Mada",
            "titles": [
                {
                "lang": "en",
                "text": "Sefer Mada",
                "primary": True
                }
            ],
            "nodes": [
                {
                    "key": "Foundations of the Torah",
                    "titles": [
                        {
                        "lang": "en",
                        "text": "Foundations of the Torah",
                        "primary": True
                        }
                    ],
                    "nodes": [
                        {
                            "key": "Introduction",
                            "titles": [
                                {
                                "lang": "en",
                                "text": "Introduction",
                                "primary": True
                                }
                            ],
                            "nodeType": "StringNode"
                        },
                        {
                            "key": "Laws",
                            "default": True,
                            "nodeType": "JaggedArrayNode",
                            "nodeParameters": {
                                "depth": 2,
                                "addressTypes": ["Integer", "Integer"],
                                "sectionNames": ["Chapter", "Law"]
                            }
                        }
                    ]
                },
                {
                    "key": "Human Dispositions",
                    "titles": [
                        {
                        "lang": "en",
                        "text": "Human Dispositions",
                        "primary": True
                        }
                    ],
                    "nodes": [
                        {
                            "key": "Introduction",
                            "titles": [
                                {
                                "lang": "en",
                                "text": "Introduction",
                                "primary": True
                                }
                            ],
                            "nodeType": "StringNode"
                        },
                        {
                            "key": "Laws",
                            "default": True,
                            "nodeType": "JaggedArrayNode",
                            "nodeParameters": {
                                "depth": 2,
                                "addressTypes": ["Integer", "Integer"],
                                "sectionNames": ["Chapter", "Law"]
                            }
                        }
                    ]
                },
                {
                    "key": "Torah Study",
                    "titles": [
                        {
                        "lang": "en",
                        "text": "Torah Study",
                        "primary": True
                        }
                    ],
                    "nodes": [
                        {
                            "key": "Introduction",
                            "titles": [
                                {
                                "lang": "en",
                                "text": "Introduction",
                                "primary": True
                                }
                            ],
                            "nodeType": "StringNode"
                        },
                        {
                            "key": "Laws",
                            "default": True,
                            "nodeType": "JaggedArrayNode",
                            "nodeParameters": {
                                "depth": 2,
                                "addressTypes": ["Integer", "Integer"],
                                "sectionNames": ["Chapter", "Law"]
                            }
                        }
                    ]
                },
                {
                    "key": "Foreign Worship and Customs of the Nations",
                    "titles": [
                        {
                        "lang": "en",
                        "text": "Foreign Worship and Customs of the Nations",
                        "primary": True
                        }
                    ],
                    "nodes": [
                        {
                            "key": "Introduction",
                            "titles": [
                                {
                                "lang": "en",
                                "text": "Introduction",
                                "primary": True
                                }
                            ],
                            "nodeType": "StringNode"
                        },
                        {
                            "key": "Laws",
                            "default": True,
                            "nodeType": "JaggedArrayNode",
                            "nodeParameters": {
                                "depth": 2,
                                "addressTypes": ["Integer", "Integer"],
                                "sectionNames": ["Chapter", "Law"]
                            }
                        }
                    ]
                },
                {
                    "key": "Repentance",
                    "titles": [
                        {
                        "lang": "en",
                        "text": "Repentance",
                        "primary": True
                        }
                    ],
                    "nodes": [
                        {
                            "key": "Introduction",
                            "titles": [
                                {
                                "lang": "en",
                                "text": "Introduction",
                                "primary": True
                                }
                            ],
                            "nodeType": "StringNode"
                        },
                        {
                            "key": "Laws",
                            "default": True,
                            "nodeType": "JaggedArrayNode",
                            "nodeParameters": {
                                "depth": 2,
                                "addressTypes": ["Integer", "Integer"],
                                "sectionNames": ["Chapter", "Law"]
                            }
                        }
                    ]
                }
            ]
        }
    ]
}
```
### Version Record text content

     {
           "Introduction": {
                 "Transmission": ["Foo", "Bar", "Flan"],
                 "List of Positive Mitzvot": ["Foo", "Bar", "Flan"],
                 "List of Negative Mitzvot": ["Foo", "Bar", "Flan"],
           },
           "Sefer Mada": {
                 "Foundations of the Torah": {
                       "Introduction": "foo",
                       "Laws": [["Foo", "Bar"],["Blam", "Flam"]]
                 },
                 "Human Dispositions": {
                       "Introduction":  "foo",
                       "Laws": [["Foo", "Bar"],["Blam", "Flam"]]
                 },
                 "Torah Study": {
                       "Introduction":  "foo",
                       "Laws": [["Foo", "Bar"],["Blam", "Flam"]]
                 },
                 "Foreign Worship and Customs of the Nations": {
                       "Introduction":  "foo",
                       "Laws": [["Foo", "Bar"],["Blam", "Flam"]]
                 },
                 "Repentance": {
                       "Introduction":  "foo",
                       "Laws": [["Foo", "Bar"],["Blam", "Flam"]]
                 },
           }
     }


   