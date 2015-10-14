###### A script for parsing an Index (table of contents), a Version (text), and shared terms from Workflowy. Using `Parse_Index_and_Version.py` is a four step process:

### 1. Preparing the Workflowy Index:

Worklfowy stores nodes in outline form. The parser will utilize this form to create a layered table of contents.

Each bullet/node in the Workflowy outline should store a string of English and Hebrew text representing a single title in the Sefaria Database with the following parameters:
- Dollar Signs [$] - separate Hebrew from English titles.
- The Pipe Character [|] - separate multiple alternate titles. 
- Text inside parenthesis [()] is ignored in the final table of contents. This is a good place to store notes related to particular sections.
- If you want to list the categories for the new index, surround them with [%] and use commas to separate the categories.

For example: `Chatzi Kadish/Half Kaddish/Kaddish Le'ela/Reader's Kaddish, חצי קדיש/קדיש לעלא (remember to include transliterated text)` has a primary English title - Chatzi Kadish, primary Hebrew title - חצי קדיש, three alternate English titles and one alternate Hebrew title. It also has a note that will not appear in the table of contents.

### 2. Preparing the Workflowy version/text (optional)
In some cases, entering the version text into the Workflowy, rather than later through the Sefaria GUI might be preferred. If so, text can be added to outline nodes using the Workflowy "add note" feature. Simply hover the cursor over the appropriate bullet and select "add note". 

A few standards are used by this script when parsing:
- Text inside parenthesis [()] - is italicized (\<em>).
- A paragraph break [ie: the enter key] separates paragraphs.
- Forward slashes [/] are interpreted as line breaks.
- if you need to list version attributes (i.e. versionTitle, versionSource, etc) use the notes on the primary text title (the topmost title- for the whole book) as that will usually not have other text under it. 

### 3. Exporting the Workflowy:

To export, simply hover the cursor over the bullet of a root node in the Workflowy. Select "export" and choose opml. Save to opml file.

### 4. Running the Script

The parsing script is called [Parse_Index_and_Version.py](https://github.com/blockspeiser/Sefaria-Project/blob/master/scripts/Workflowy/Parse_Index_and_Version.py). 
It is located in [Sefaria-Project/scripts/Workflowy](https://github.com/blockspeiser/Sefaria-Project/tree/master/scripts/Workflowy)


The script requires the name of the opml export file from Workflowy as its primary argument.
These flags (in any order) are optional:
- -t stores all titles/nodes in opml as shared terms (not including root). Useful in some rare instances  including Sefaria's Siddur.
- -i posts an Index record for this schema. The script is set to post to the dev server by default. For now, the code must be changed to alter this behavior. If the -i option is not given the serialized schema will be returned on standard out. 
- -v saves text stored in opml in the form of Workflowy notes to a version of the text. <b> see step 2 </b> If there is not Index record, either by using `-i` or prexisting, then the Version post will fail.


So, for example, running the script might look like this: 

`python Parse_Index_and_Version.py ashkenaz.opml -i -v -t`


### 5. Example
The final workflowy, with index and version should look like this:
![Workflowy Example](http://i.imgur.com/5dIBpT5.png)

The same index and version, exported as an OPML should look like this
![OPML Example] (http://i.imgur.com/oy5EPvC.png)