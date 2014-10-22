Currently, all texts are stored as Jagged Arrays.  The goals of the text structure refactor are to:
* support introductions
* support sections with different structures
* support overlapping reference schemas that differ from storage format
* support named sections (intrinsic or extrinsic)

## Structure of new Index records

Text structures are trees made up of nodes.  A nodes can be a structure node or a content node, not both. 

### Structure Node
A structure node has two required members:
* "order": An ordered list of strings - the string keys of the nodes under this node.
* "nodes": A dictionary of the nodes under this node.  

    	{
    		"order" : ["node 1", "node 2"]
    		"nodes" : {
    			"node 1": { <structure or content node...> }
    			"node 2": { <structure or content node...> }
    		}
    	}

### Content Node
* "nodeType": required.  Specifies the structure of the document from this point on.  Corresponds to a related class in the Python code. 
* "nodeParameters":  required with certain "nodeType" arguments.  If present, it is a dictionary of keyword arguments that further specify the structure of the document from this point on.   

**Simple string example:**

     {
     	"nodeType":	"String"
     }

**Jagged Array example:**

     {
     	"nodeType": "JaggedArray",`
     	"nodeParameters": {
     		"depth": 2,
     		"addressTypes": ["Integer","Integer"],
     		"sectionNames": ["Chapter","Verse"],
     		"lengths": [12, 122]
     	}
     }

### Root Node
The root node can be a structure node or a content node.  It always has 'categories' and may have 'order'
* "categories": <list, required>
* "order"  <integer, optional>

### Every Node
Every root node and all content nodes have either explicit titles or reference to a shared title node.

Intermediate structure nodes can possibly not have either, but then will not be directly addressable. 

The string keys of nodes are not the titles - only explicit or shared "title" nodes are used as titles. 
 
**explicit title**

     "titles" : { 
     	"en" : " <main title> ",
     	"he" : " <main hebrew title> "
     }
     "titleVariants": {
        "en" : [" <main title> ", " <other title> "],
        "he" : [" <main hebrew title> ", " <other hebrew title> "]
     }

**shared title**

     "sharedTitle" : "Noah"

## Shared Titles

### Record: SharedTitleScheme

     {
      "name": "Parsha"
     }

### Record: SharedTitle

     {
      "name": "Noah" 
      "scheme": "Parsha"
      "order": 2
      "titles" : { 
     	"en" : "Noah",
     	"he" : "נח"
      }
      "titleVariants": {
        "en" : ["Noah", "Noach"],
        "he" : ["נח"]
     }

## Python Classes used in content nodes
###Node types

     class Node_Type(object):
          pass
     
     class Node_JaggedArray(Node_Type):
          def __init__(depth, address_types, section_names):
               """
               depth: Integer depth of this JaggedArray
               address_types: A list of length (depth), with string values indicating class names for address types for each level
               section_names:      A list of length (depth), with string values of section names for each level
               """
               pass

     class Node_String(Node_Type):
          pass

###Addressing Schemes

     class Address_Type(object):
          def toIndex():
               pass
     
     class Address_Integer(Address_Type):
          pass
     
     class Address_BavliDafAmud(Address_Type):
          pass

     class Address_YerushalmiDafAmud(Address_Type):
          pass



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
           "titles" : {
                 "en" : "Job" 
                 "he" : "איוב"
           }
           "titleVariants" : {
                 "en": [ 
                     "Job", 
                     "Iyov"
                  ],
                  "he": ["איוב"]
            }
           "nodeType": "JaggedArray"
           "nodeParameters": {
                 "depth": 2, 
                 "addressTypes": ["Integer","Integer"], 
                 "sectionNames": ["Chapter","Verse"],
                 "lengths": [42, 1070]
           }
          "order" : [ 
               29, 
               3
          ],
          "categories" : [ 
               "Tanach", 
               "Writings"
          ]
     }

##Talmud Shabbat - nodeType and nodeParameters

     {
           "nodeType": "JaggedArray"
           "nodeParameters": {
                 "depth": 2, 
                 "addressTypes": ["BavliDafAmud","Integer"], 
                 "sectionNames": ["Page","Line"]
                 "lengths": [82, 5023]

           }
     }

##Jerusalem Talmud Shabbat - nodeType and nodeParameters

     {
           "nodeType": "JaggedArray"
           "nodeParameters": {
                 "depth": 2, 
                 "addressTypes": ["YerushalmiDafAmud","Integer"], 
                 "sectionNames": ["Page","Line"]
           }
     }

## Mishna Torah - structure nodes
### Index Record

     {
           "titles": {
             "en": "Mishna Torah"
             "he": "משנה תורה"
           }
           "titleVariants": {
             "en": ["Mishna Torah","Yad", "Rambam"]
             "he": ["משנה תורה"]
           }
           "order": ["Introduction", "Sefer Mada", "Sefer Ahava", ...],
           "nodes": {
                 "Introduction": {
                       "order" : ["Transmission", "List of Positive Mitzvot", "List of Negative Mitzvot"],
                       "nodes" : {
                              "Transmission": {
                                    "nodeType": "JaggedArray"
                                    "nodeParameters": {
                                          "depth": 1, 
                                          "addressTypes": ["Integer"], 
                                          "sectionNames": ["Paragraph"]
                                    }
                              },
                              "List of Positive Mitzvot": {
                                    "nodeType": "JaggedArray"
                                    "nodeParameters": {
                                          "depth": 1, 
                                          "addressTypes": ["Integer"], 
                                          "sectionNames": ["Mitzvah"]
                                    }
                              },
                              "List of Negative Mitzvot": {
                                    "nodeType": "JaggedArray"
                                    "nodeParameters": {
                                          "depth": 1, 
                                          "addressTypes": ["Integer"], 
                                          "sectionNames": ["Mitzvah"]
                                    }
                              }
                       }
                 },
                 "Sefer Mada": {
                       "order": ["Foundations of the Torah", "Human Dispositions", "Torah Study", "Foreign Worship and Customs of the Nations", "Repentance"],
                       "nodes": {
                              "Foundations of the Torah": { 
                                    "order": ["Introduction", "Laws"]
                                    "nodes": {
                                          "Introduction": {
                                                "nodeType": "String"
                                          },
                                          "Laws": {
                                                "nodeType": "JaggedArray"
                                                "nodeParameters": {
                                                       "depth": 2, 
                                                       "addressTypes": ["Integer","Integer"], 
                                                       "sectionNames": ["Chapter","Law"]
                                                }
                                          }
                                    }
                              }, 
                              "Human Dispositions": { 
                                    "order": ["Introduction", "Laws"]
                                    "nodes": {
                                          "Introduction": {
                                                "nodeType": "String"
                                          },
                                          "Laws": {
                                                "nodeType": "JaggedArray"
                                                "nodeParameters": {
                                                       "depth": 2, 
                                                       "addressTypes": ["Integer","Integer"], 
                                                       "sectionNames": ["Chapter","Law"]
                                                }
                                          }
                                    }
                              }, 
                              "Torah Study": { 
                                    "order": ["Introduction", "Laws"]
                                    "nodes": {
                                          "Introduction": {
                                                "nodeType": "String"
                                          },
                                          "Laws": {
                                                "nodeType": "JaggedArray"
                                                "nodeParameters": {
                                                       "depth": 2, 
                                                       "addressTypes": ["Integer","Integer"], 
                                                       "sectionNames": ["Chapter","Law"]
                                                }
                                          }
                                    }
                              }, 
                              "Foreign Worship and Customs of the Nations": { 
                                    "order": ["Introduction", "Laws"]
                                    "nodes": {
                                          "Introduction": {
                                                "nodeType": "String"
                                          },
                                          "Laws": {
                                                "nodeType": "JaggedArray"
                                                "nodeParameters": {
                                                       "depth": 2, 
                                                       "addressTypes": ["Integer","Integer"], 
                                                       "sectionNames": ["Chapter","Law"]
                                                }
                                          }
                                    }
                              }, 
                              "Repentance":  { 
                                    "order": ["Introduction", "Laws"]
                                    "nodes": {
                                          "Introduction": {
                                                "nodeType": "String"
                                          },
                                          "Laws": {
                                                "nodeType": "JaggedArray"
                                                "nodeParameters": {
                                                       "depth": 2, 
                                                       "addressTypes": ["Integer","Integer"], 
                                                       "sectionNames": ["Chapter","Law"]
                                                }
                                          }
                                    }
                              }
                       }
                 },
                 ...
           }
     }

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


#Questions
* "title" is now used as a primary key.  With this refactor, what happens to the old "title" node?
* What of "Commentary" Index records? 
* Structure nodes don't have names yet.  E.g. How do I know that Sefer Mada is a book, or section, or whatever?
* All the books in Rambam have the same structure.  Can we define that once and reference it?

#Reference
## Structure of current Index records
### Required Attributes
* title
* titleVariants
* categories
 
### Optional Attributes
* sectionNames     # required for simple texts, not for commentary
* heTitle
* heTitleVariants
* maps
* order
* length
* lengths
* transliteratedTitle
* maps
   