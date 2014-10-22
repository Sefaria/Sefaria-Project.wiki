## Structure of old Index records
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
   
## Structure of new Index records

Text structures are trees made up of nodes.  A nodes can be a structure node or a content node, not both. 

### Structure Nodes:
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
Every node has either explicit titles or reference to a shared title node.
The string keys of nodes are not the titles - only explicit or shared "title" nodes are used as titles. 
 
**explicit title**

     "title" : { 
     	"en" : " <main title> ",
     	"he" : " <main hebrew title> "
     }
     "titleVariants": {
        "en" : [" <main title> ", " <other title> "],
        "he" : [" <main hebrew title> ", " <other hebrew title> "]
     }

**shared title**
     "sharedTitle" : "???"


