**This development is in progress on the [r3](https://github.com/blockspeiser/Sefaria-Project/tree/r3) branch**

#Overview 
For the first couple years, all texts in Sefaria has a Book-Chapter-Verse kind of structure, and were stored as Jagged Arrays - arrays of arrays.  In the beginning of 2015, we completed a reactor of our text structures, allowing us to support more complex text formats, including texts with introductions, multiple sections with differing structures, overlapping reference schemas that differ from the storage format, named sections, and sections that are referred to both by name and by number.  We believe that this will allow us to support a broad range of text structures.

And it can make index records quite a bit more complicated. 

#Structure of an Index record
## Required Attributes
* schema (dict, see below)
* categories (array of strings)
* title (string) - This field is the PK of the Index record.  It's value should be identical to the 'key' field of the root schema node.

## Optional Attributes
* alt_structs (dict, see below)
* order (array of integers)

# Index Schemas
Text structures are trees made up of nodes.
In the Python code, these are nodes are instances of the class `sefaria.model.schema.SchemaNode` and its children.  The trees are stored in the database and transmitted through the API in a serialized form. 

## Serialized form
The simplest Index records in the system have schema trees with just one node - a content node.  Specifically, they have a JaggedArrayNode.

### Content Nodes
Content nodes describe a repeating structure that text can be stored in.  Currently they are all JaggedArrayNodes - they describe a jagged array (array of arrays) structure.  

An example of a is the book of Genesis.  The text for Genesis is stored in a depth 2 jagged array - An array with 50 elements, each representing a chapter, and each element being an array containing strings, which are verses. 

The content for this book looks like this:
```
[["Verse 1:1", "Verse 1:2", ...]["Verse 2:1", "Verse 2:2", ...][...]]
```

The Index schema describing the book looks like this:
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
			"lang" : "en",
			"text" : "Gen"
		}, 
		{
			"lang" : "en",
			"text" : "Gen."
		}, 
		{
			"lang" : "en",
			"text" : "Breishit"
		}, 
		{
			"lang" : "en",
			"text" : "Ber"
		}, 
		{
			"lang" : "en",
			"text" : "Bereishit"
		}, 
		{
			"lang" : "en",
			"text" : "Ber."
		}, 
		{
			"lang" : "he",
			"text" : "בראשית",
			"primary" : true
		}
	]
}
```

---------------- Ad Kan --------------

* "key":
" "titles":
* "nodeType": Specifies the structure of the document from this point on.  Corresponds to a related class in the Python code. 
* "nodeParameters":  required with certain "nodeType" arguments.  If present, it is a dictionary of keyword arguments that further specify the structure of the document from this point on.   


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

	     	

**shared title**

     "sharedTitle" : "Noah"

# Shared Titles

## Record: TermScheme

     {
      "name": "Parsha"
     }

## Record: Term

     {
      "name": "Noah", 
      "scheme": "Parsha",
      "order": 2,
      "ref": "Genesis 6:12 - 11:29",
      "titles" : [
        { 
     	  "lang": "en",
          "text": "Noah",
          "primary": true
        },
        {
          "lang": "he", 
          "text": "נח",
          "primary": true
        }
      ]
     }

# Python Classes used to represent structure trees
## Node types


     class Index_Node(object):
          def getChildren():
          def hasChildren():
          def getParent():
          def getPhysicalPath():
          def isDefault():
          def isOnlyRootTitle(lang): # Does this node only have 'alone' representations?

     class Index_Structure_Node(Index_Node):
          

     class Index_Content_Node(Index_Node):
          def getRegex():
     
     class JaggedArrayNode(Index_Content_Node):
          def __init__(depth, address_types, section_names):
               """
               depth: Integer depth of this JaggedArray
               address_types: A list of length (depth), with string values indicating class names for address types for each level
               section_names:      A list of length (depth), with string values of section names for each level
               """
               pass

     class StringNode(Index_Content_Node):
          pass

## Addressing Schemes

     class Address_Type(object):
          def toIndex():
               pass
     
     class Address_Integer(Address_Type):
          pass
     
     class Address_BavliDafAmud(Address_Type):
          pass

     class Address_YerushalmiDafAmud(Address_Type):
          pass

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
###Complete Old Index Record

     {
          "sectionNames" : [ 
               "Chapter", 
               "Verse"
          ],
          "title" : "Job",
          "lengths" : [ 
               42, 
               1070
          ],
          "heTitleVariants" : [ 
               "איוב"
          ],
          "heTitle" : "איוב",
          "maps" : [],
          "length" : 42,
          "titleVariants" : [ 
               "Job", 
               "Iyov"
          ],
          "order" : [ 
               29, 
               3
          ],
          "categories" : [ 
               "Tanach", 
               "Writings"
          ]
     }

###Complete New Index Record

     {
       "order" : [ 
            29, 
            3
       ],
       "categories" : [ 
            "Tanach", 
            "Writings"
       ]
       "schema": {
          "titles" : [
            { 
     	      "lang": "en",
              "text": "Job",
              "primary": true
            },
            { 
     	      "lang": "en",
              "text": "Iyov"
            },          
            {
              "lang": "he", 
              "text": "איוב",
              "primary": true
            }
          ],
          "nodeType": "JaggedArrayNode",
          "nodeParameters": {
                 "depth": 2, 
                 "addressTypes": ["Integer","Integer"], 
                 "sectionNames": ["Chapter","Verse"],
                 "lengths": [42, 1070]
          }
        }
     }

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


   