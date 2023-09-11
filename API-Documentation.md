# Sefaria APIs
The Sefaria APIs allows live access to Sefaria's structured database of Jewish texts and their interconnections. It is designed to make getting up and running with a new web or mobile app as simple as possible. If you want to run your own database, please don't use this API to grab our data; instead you can download a complete dump of our data on GitHub.

### Text References
A number of API calls depend on creating valid [[text references]] (a.k.a citations) which are generally called "refs" in our code.

### APIs
* [[Related API]]
* [Text API](#text-api)
* [Index API](#index-api)
* [Links API](#links-api)
* [[Search API (v1)]]
* [[Search API (v2)]]
* [[Name API]]
* [Sheets API](Source-Sheets-Document-Format)
* [[Topics API]]
* [Lexicon API](#lexicon-api)
* [Shape API](#shape-api)
* [Terms API](#term-api)
* [Calendar API](#calendar-api)
* [[Linker v3 API]]

### What texts are included?
You can see a complete list of known texts on the [Sefaria Table of Contents](http://www.sefaria.org/texts).

## GET Methods
All API responses are in JSON. If there is an error that doesn't prevent a response, an error message is returned in the field error. All API methods support JSONP.

If you are experiencing a [CORS issue](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS) with your GET Method, make sure you have set the `dataType` to `jsonp` and that your client side fetch request supports JSONP as a data type.

## <a name="text-api"></a>Texts API

### GET /api/texts/:ref
### GET /api/texts/:ref/:lang/:version

Retrieves the text and other metadata for the text reference string ref (Documentation on [[text references]]).
### Parameters
You can request a particular version of a text by specifying a version title and language, to the parameters `lang` and `version`. `lang` should be a two character language code. Spaces in version may be replaced with underscores ("_").

**context=0** 
may be used to suppress the default behavior of returning surrounding texts when only a single segment is requested. 

**commentary=0**
include a list of known connections to other texts along with the requested text. Default is `0`.

**pad=0**
will prevent default behavior of padding a ref down to a section level. Without `pad=0` requests for `Genesis` will be resolved to `Genesis 1`. With, it a request for `Genesis` returns the entire book. 

### Result fields of GET /api/texts/
**book**
The name of the requested text, normalized to the name considered primary. Hence "Kohelet" becomes "Eccelesiates".

**categories**
A hierarchical array of categories to which this text belongs, beginning with the highest level.

**commentary**
An array of connections to this text including the connected text and information about it. Looking up connections can be slower and create larger response size. If you're only interested in the text you requested use the `?commentary=0` parameter.

**he**
The Hebrew (or Aramaic) text requested, as an array of strings. If only a single segment is requested (e.g. "Kohelet 5.3"), the surrounding text is still returned by default. If you only need the segment you request, you can add the parameter `?context=0` in which case this field will be a string. If no Hebrew text exists for this ref, the value will be `[]`. Note, Aramaic is not currently distinguished from Hebrew.

**heVersions**
Only present if multiple Hebrew versions of this text are available, this field contains an array of objects containing the versionTitle of each available version.

**heVersionSource**
The URL or book citation of the source of the Hebrew text.

**heVersionTitle**
The name of the version of the Hebrew text.

**length**
The length of the text in its highest level section, in this case Kohelet has 12 chapters.

**next**
A ref of the next section of text, if any.

**order**
An array specifying the order of this text with regards to its categories. In this case, Kohelet is the 33rd book of the Tanach, and the 7th book of Writings.

**prev**
A ref of the previous section of this text, if any.

**ref**
A normalized version of the requested reference.

**sectionNames**
An array containing the type names of the sections of this text. The length of sectionNames gives the depth of the structure of this text. For example, Kohelet (`["Chapter", "Verse"]`) has depth 2, while Mishneh Torah (`["Book", "Topic", "Section", "Law"]`) has depth 4. Comparing this depth to the depth of sections will show if the request was for the lowest level, or a higher level, of the text.

**sections**
An array of ints which corresponds to sectionNames and represents the sections of the text requested. When sectionNames is `["Chapter", "Verse"]` a request for chapter 4 looks like `[4]` while a request for chapter 4, verse 7 would look like `[4, 7]`. Note, for Talmud, Dafs are represented by a string like `"42a"` or `"12b"`.

**text**
The English text requested, as an array of strings. If only a single segment is requested (e.g. "Kohelet 5.3"), the surrounding text is still returned by default. If you only need the segment you requested, you can add the parameter `?context=0` in which case this field will be a string. If no English text exists for this ref, the value will be `[]`.

**titleVariants**
An array of alternate titles for this text, including titles in other language, spelling variants and abbreviations.

**toSections**
An array parallel to sections which specifies the end range of the requested text For "Kohelet 3:1-4", this would be `[3, 4]` for chapter, 3, verse 4.

**type**
A convenience for categories[0], the highest level category of the text.

**versionSource**
The URL or book citation of the source of the English text.

**versionTitle**
The title of the version of the text that was returned in text.

**versions**
Only present if multiple English versions of this text are available, this field contains an array of objects containing the versionTitle of each available version.

### /api/texts Example request/response
**GET http://www.sefaria.org/api/texts/Kohelet.5**

200 OK
```
{
	"book": "Ecclesiastes",
	"categories": ["Tanach", "Writings"],
	"commentary": [{"_id": "4f1e04321c81c4cf8a4149c8",
	             "anchorRef": "Ecclesiastes 5:9",
	             "anchorText": "",
	             "anchorVerse": 9,
	             "category": "Halacha",
	             "commentaryNum": 0,
	             "commentator": "Mishneh Torah",
	             "he": "",
	             "ref": "Mishneh Torah 1:2:1:2",
	             "sourceRef": "Mishneh Torah 1:2:1:2",
	             "text": "A person may be very greedy, not satisfied by all the wealth in the world, as it says, "A lover of silver never has his fill of silver" (Ecclesiastes 5:9)...",
	             "type": "quotation"}],
	"he": ["אַל תְּבַהֵל עַל פִּיךָ וְלִבְּךָ אַל יְמַהֵר לְהוֹצִיא דָבָר לִפְנֵי הָאֱלֹהִים כִּי הָאֱלֹהִים בַּשָּׁמַיִם וְאַתָּה עַל הָאָרֶץ עַל כֵּן יִהְיוּ דְבָרֶיךָ 	מְעַטִּים.",
		   "כִּי בָּא הַחֲלוֹם בְּרֹב עִנְיָן וְקוֹל כְּסִיל בְּרֹב דְּבָרִים.",
		   "כַּאֲשֶׁר תִּדֹּר נֶדֶר לֵאלֹהִים אַל תְּאַחֵר לְשַׁלְּמוֹ כִּי אֵין חֵפֶץ בַּכְּסִילִים אֵת אֲשֶׁר תִּדֹּר שַׁלֵּם.",
		   ...],
	"heVersionSource": "http://he.wikisource.org/wiki/%D7%9E%D7%A7%D7%A8%D7%90",
	"heVersionTitle": "Wikisource Tanach",
	"length": 12,
	"maps": [],
	"next": "Ecclesiastes 6",
	"order": [33, 7],
	"prev": "Ecclesiastes 4",
	"ref": "Ecclesiastes 5",
	"sectionNames": ["Chapter", "Verse"],
	"sections": [5],
	"text": ["Be not rash with thy mouth, and let not thy heart be hasty to utter a word before God; for God is in heaven, and thou upon earth; therefore let thy words be few.",
	         "For a dream cometh through a multitude of business; and a fool's voice through a multitude of words.",
	         "When thou vowest a vow unto God, defer not to pay it; for He hath no pleasure in fools; pay that which thou vowest.",
	         ...],
	"titleVariants": ["Ecclesiastes", "Kohelet", "Ecc", "Ecc."],
	"toSections": [5],
	"type": "Tanach",
	"versionSource": "http://opensiddur.org/2010/08/the-holy-scriptures-a-new-translation-jps-1917/",
	"versionTitle": "The Hebrew Bible in English according to the JPS 1917 Edition",
	"versions": [{"language": "en", "versionTitle": "The Hebrew Bible in English according to the JPS 1917 Edition"},
	             {"language": "he", "versionTitle": "Wikisource Tanach"}]
}
```

## <a name="index-api"></a>Index API
A text index in Sefaria is a schema describing the names and structure of a text. All of the following APIs can use these URL parameters:

**with_content_counts**
boolean, if `1` will return the exact length for each JaggedArrayNode in the index

### GET /api/index/
Returns an object representing the table of contents of all texts currently known. Texts are grouped by their categories and ordered along with basic metadata for each. Useful for building a table of contents.

### GET /api/index/titles/
Returns a list of all known text titles, including title variants and abbreviations. Useful for checking citations or user input of text names.

### GET /api/index/:title
Returns metadata about the requested text, including section names, title variants, categories, and orders.

The data is returned in a legacy form that only supports simple texts.  See the two endpoints below. 

### GET /api/v2/index/:title
Returns an index record, whether simple or complex, in the new format.
The index record will be padded with related information:
* references to shared titles are expanded
* textual previews for alternate structures are included

To get the raw, unmodified record, use the method below. 

### GET /api/v2/raw/index/:title
Returns the raw index record, as it is stored in the db.

To edit a complex Index record via the API, use /api/v2/raw/index to GET and POST it. 

### <a name="links-api"></a>GET /api/links/:ref
Returns a list of connections known for the given segment of text.

e.g. `http://www.sefaria.org/api/links/Exodus.1.12`

Returns an array, with each element of the array looking like:
```
{
	"category": "Commentary",
	"commentator": "Rashi",
	"heCommentator": "רש\"י",
	"type": "commentary",
	"anchorRef": "Exodus 1:12",
	"anchorText": "",
	"sourceRef": "Rashi on Exodus 1:12:1",
	"commentaryNum": 1,
	"anchorVerse": 12,
	"heTitle": "רש\"י על שמות",
	"text": "In any way in which they deigned to oppress, that was where the heart of the Holy Blessed One [saw fit to] increase and spread out.",
	"_id": "5234a6adedbab465c9549b14",
	"ref": "Rashi on Exodus 1.12.1",
	"he": "<b>וכאשר יענו אתו.</b> בכל מה שהם נותנין לב לענות, כן לב הקדוש ברוך הוא להרבות ולהפריץ: "
},
 
```
* The `with_text` parameter defaults to 1 (true).  If it is passed a false value, e.g. `?with_text=0`, it will return the links without text. 

# POST Methods
Building custom parsers for available digital texts is the fastest way to help Sefaria grow. POST methods allow contributors to work locally on parsing texts and post their results when ready.

All POST methods require an API Key attached on the post parameter `apikey`. To obtain an API Key, please introduce yourself on the Sefaria developers mailing list.

Before posting large datasets to www.sefaria.org, you may want to run a test on a different environment. dev.sefaria.org is available for such testing and other environments can be brought up as needed.

## POST /api/index/:title
Creates a new index record for the text named title. POST data must include two parameters and be x-www-form-urlencoded: apikey and json which includes a JSON object with the fields below:

**title**
The primary title of this text (for now, this should be in Roman characters).

**titleVariants**
An array of strings of title variants (alternate spellings, abbreviations) for this text. This must include the primary title, and each title variant must be unique among all text title variants and maps known to Sefaria.

**sectionNames**
An array listing the names of the different levels of structure within this text. For a text like Bereishit, this would be `["Chapter", "Verse"]`. For a larger text like Mishneh Torah this would be `["Book", "Topic", "Chapter", "Halacha"]`.

**categories**
A hierarchal array of category names that apply to this text.
For example, say we want to add an index record a Musar text called "Sefer Ploni". In Python we might do the following:

```
import urllib
import urllib2
from urllib2 import URLError, HTTPError
import json

index = {
	"title": "Sefer Ploni",
	"titleVariants": ["Sefer Ploni", "The Book of Someone"],
	"sectionNames": ["Chapter", "Paragraph"],
	"categories": ["Musar"],
}

def post_index(index):
	url = 'http://localhost:8000/api/index/' + index["title"].replace(" ", "_")
	indexJSON = json.dumps(index)
	values = {
		'json': indexJSON, 
		'apikey': 'yourapikey'
	}
	data = urllib.urlencode(values)
	req = urllib2.Request(url, data)
	try:
		response = urllib2.urlopen(req)
		print response.read()
	except HTTPError, e:
		print 'Error code: ', e.code

post_index(index)
```

## POST /api/v2/raw/index/:title
Posts an index record in the new format.  See [[Index Records for Simple and Complex Texts]] for details on the structure of index records. 

To edit a complex Index record via the API, use /api/v2/raw/index to GET and POST it. 

## POST /api/texts/:ref
Posts the text named by ref. ref must name a text already known to Sefaria. When posting a new text, add a new index record first, either manually on the site or programmatically as described above. POST data must include two parameters and be x-www-form-urlencoded: apikey and json which includes a JSON object with the fields below:

**versionTitle**
The name of this text version (e.g., "Wikisource Tanach").

**versionSource**
A URL identifying the original source of the posted text.

**language**
The two character language code of the posted text.

**text**
The text itself, as either a string (if ref names a lowest level segment, e.g., "Iyyov 3:2") or an array of strings (if ref names a higher level segment, e.g., "Shemot Rabbah 4").
### The following two parameters belong on the url
**count after**
When using an API key this parameter defaults to "0". Set it to "1" in order to rebuild the counts document after posting new content. Sefaria keeps a count document to summarize the number of available text versions for every segment of a text. When the counts document is out of date, the text table of contents page will not list all available content. Generally, if you are posting a text with multiple HTTP request, you want to include the `count_after=1` on the last request or on an additional request after you've finished in order to count up all the text you've added. 

**skip links**
Setting this to "1" will skip the automatic linking process when uploading a new text. The auto-linking features are by far the slowest features of uploading a new text, which prompted us to create an option to skip it. It should be mentioned though, that the auto linking feature **MUST** run, and therefore it is highly recommended that anyone without administrative access not set this parameter.

For an example POST, let's assume we've added a text index record for Sefer Ploni as described above. To post the 5th chapter of this text in Python we could do the following:

```
import urllib
import urllib2
from urllib2 import URLError, HTTPError

text = {
	"versionTitle": "Example Sefer Ploni",
	"versionSource": "http://www.example.com/Sefer_Ploni",
	"language": "en",
	"text": [
		"Paragrpah 1",
		"Paragraph 2",
		"Paragraph 3"
	]
}

def post_text(ref, text):
	textJSON = json.dumps(text)
	ref = ref.replace(" ", "_")
	url = 'http://localhost:8000/api/texts/%s' % ref
	values = {'json': textJSON, 'apikey': 'yourapikey'}
	data = urllib.urlencode(values)
	req = urllib2.Request(url, data)
	try:
		response = urllib2.urlopen(req)
		print response.read()
	except HTTPError, e:
		print 'Error code: ', e.code
		print e.read()

post_text("Sefer Ploni 5", text)
```
		
Texts can be posted at any level of granularity, from individual segments to sections to entire texts, so long as the depth of the nesting in the text field matches the depth of the ref passed. In the above example we posted a chapter, but we could also post an individual paragraph or the complete text like below:

```
text_paragraph = {
	"versionTitle": "Example Sefer Ploni",
	"versionSource": "http://www.example.com/Sefer_Ploni",
	"language": "en",
	"text": "Paragraph 4"
}
post_text("Sefer Ploni 5:4", text_paragraph)

text_whole = {
	"versionTitle": "Example Sefer Ploni",
	"versionSource": "http://www.example.com/Sefer_Ploni",
	"language": "en",
	"text": [
		[
			"Chapter 1, Paragraph 1",
			"Chapter 1, Paragraph 2"
		],
		[
			"Chapter 2, Paragraph 1",
			"Chapter 2, Paragraph 2",
			"Chapter 2, Paragraph 3"
		],
		[
			"Chapter 3, Paragraph 1"
		]
	]
}
post_text("Sefer Ploni", text_whole)
```

## POST /api/texts/modify-bulk/:title
Bulk modify a version of `title`. NOTE: spaces should be replaced with underscores in the title.
The version specified in the `json` POST parameter needs to already exist.

GET parameters:

- skip_links. If `1`, links will not be refreshed for the text that is modified. You are expected to refresh these links manually
- count_after. If `1`, text that is modified will be queued for reindexing in the search database

POST parameters:

- apikey. required for POSTs done from a script
- json. Dump of a JSON object that has the following keys
    - versionTitle: version title of version to modify
    - language: language of version to modify
    - text_map: dictionary with keys that are segment refs and values are the text that you want to modify the segment ref to.
    - versionSource (optional): optional you can include a versionSource which will override the current versionSource on the version

Example usage:

```python
import requests, json
body = {
    'apikey': 'MY_API_KEY',
    'json': json.dumps({
        'versionTitle': 'My Version Title',
        'language': 'en',
        'text_map': {
            'segment ref 1': 'segment ref 1 text',
            'segment ref 2': 'segment ref 2 text'
        }
    })
}
title = "My Book Title"
resp = requests.post(f'http://localhost:8000/api/texts/modify-bulk/{title.replace(" ", "_")}', data=body)
```


## POST /api/links/
Adds links.  

Payload can be one Link object, or an array of many.

Each link object has two required fields - `refs` which is an array of two references, and `type` which is a string indicating the type of the link.  `type` can be any text value or an empty string.   

Commonly used values of `type`:
```
commentary
quotation
reference
summary
explication
related
midrash
ein mishpat
mesorat hashas
```

Optional attributes are `auto` which is Boolean, and `generated_by` which is included if `auto` is true, and is a string identifying the process that added the link.

Example payload:
```
            {
                "refs": [
                		"Shabbat 15b:6", 
                		"Exodus 3:4"
                	],
                "type": "quotation",
            }
```

Example payload of an automated process:
```
            {
                "refs": [
                		"Shabbat 5b:4-8", 
                		"Mishnah Shabbat 1:3-4"
                	],
                "type": "Mishnah in Talmud",
                "auto": True,
                "generated_by": "connect_mishnah",
            }
```
## <a name="shape-api"></a>Shape API

### GET /api/shape/:title
:title A valid node title or a path to a category, separated by /.

Example requests:

`/api/shape/Genesis`
`/api/shape/Pesach_Haggadah`
`/api/shape/Talmud/Bavli`

The `depth` parameter in the query string indicates how many levels in the category tree to descend.  Default is 2.
If depth == 0, descends to end of tree

The `dependents` parameter, if true, includes dependent texts.  By default, they are filtered out.

*Response*

For simple texts, returns a dict with keys:

	{
		"section": Category immediately above book
		"heTitle": Hebrew title of node
		"length": Number of chapters
		"chapters": List of Chapter Lengths (think about depth 1 & 3)
		"title": English title of node
		"book": English title of Book
	}

For complex texts or categories, returns a list of dicts.


## <a name="term-api"></a>Term API

### GET /api/terms/:term
:term can be the name of the term or any of the English or Hebrew titles associated with the term.

Returns an object representing a particular Sefaria term and all title groups associated with it, as well as the scheme that indicates the type of the term.  Various `scheme` values are 'Holidays', 'Parasha', 'commentary_works', 'he-month', 'pseudo_toc_categories', 'search_filter_categories', 'section_names', 'targum_titles', and 'toc_categories'.

For example, 
GET `/api/terms/Maimonides`, `/api/terms/רמב"ם`, `/api/terms/Rambam` all return the same object:
```
{
	  "scheme": "commentary_works",
	  "titles": [
	    {
	      "lang": "en",
	      "text": "Rambam",
	      "primary": true
	    },
	    {
	      "lang": "he",
	      "text": "רמב\"ם",
	      "primary": true
	    },
	    {
	      "lang": "en",
	      "text": "Maimonides"
	    }
	  ],
	  "name": "Rambam"
	}
```

## <a name="calendar-api"></a>Calendar API

### GET /api/calendars
Returns an array of objects, each representing one of the daily learning sections for the current date. 
Some calendar items may span several of the array items. For example, if the Haftarah for that week has several parts, each part will be it's own item in the list. 
Some of the returned objects may include an optional `extraDetails` field with additional relevant data. Currently only used to return Aliyot of the weekly Torah portion with that object.  

#### Parameters

**day** , **month**, **year**
Used to specify which day you want the calendars for. Each parameter should be an 1-based int. If left out, the calendars for today will be returned

**timezone**
Used to localize the time for the requested calendars. Must be a valid [IANA time zone](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones) string, such as `Asia/Jerusalem`, `America/New_York`, `Europe/Paris`, etc.

**diaspora**
Used to specify if you want the parasha according to the diaspora calendar or according to the Israel calendar. Default is `diaspora=1` to get the diaspora version. 

**custom**
Controls whether Haftara is returned according to `ashkenazi` or `sephardi` custom. Default is `sephardi`.

```
{
    "date": "2018-09-20",
    "calendar_items": [
        {
            "order": 1,
            "displayValue": {
                "en": "Ha'Azinu",
                "he": "האזינו"
            },
            "url": "Deuteronomy.32.1-52",
            "category": "Tanakh",
            "title": {
                "en": "Parashat Hashavua",
                "he": "פרשת השבוע"
            }
        },
        {
            "order": 2,
            "displayValue": {
                "en": "II Samuel 22:1-51",
                "he": "שמואל ב כ״ב:א׳-נ״א"
            },
            "url": "II_Samuel.22.1-51",
            "category": "Tanakh",
            "title": {
                "en": "Haftarah",
                "he": "הפטרה"
            }
        },
        {
            "order": 3,
            "displayValue": {
                "en": "Menachot 41",
                "he": "מנחות מ״א"
            },
            "url": "Menachot.41a",
            "category": "Talmud",
            "title": {
                "en": "Daf Yomi",
                "he": "דף יומי"
            }
        },
        {
            "order": 4,
            "displayValue": {
                "en": "Genesis 50 (50)",
                "he": "בראשית נ׳ (50)"
            },
            "url": "Genesis.50",
            "category": "Tanakh",
            "title": {
                "en": "929",
                "he": "929"
            }
        },
        {
            "order": 5,
            "displayValue": {
                "en": "Mishnah Gittin 3:4-5",
                "he": "משנה גיטין ג׳:ד׳-ה׳"
            },
            "url": "Mishnah_Gittin.3.4-5",
            "category": "Mishnah",
            "title": {
                "en": "Daily Mishnah",
                "he": "משנה יומית"
            }
        },
        {
            "order": 6,
            "displayValue": {
                "en": "Diverse Species 4",
                "he": "הלכות כלאים ד׳"
            },
            "url": "Mishneh_Torah,_Diverse_Species.4",
            "category": "Halakhah",
            "title": {
                "en": "Daily Rambam",
                "he": "הרמב\"ם היומי"
            }
        }
    ],
    "timezone": "Asia/Jerusalem"
}
```

## <a name="lexicon-api"></a>Lexicon API

### GET /api/words/:words
Looks for lexicon entries for the given string. Will return an array of objects, each one representing a specific headword in a specific dictionary that has been mapped internally to the input string. `words` can be vowelised or not. The lookup will return results for both, prioritising more exact matches or matches that have been labelled as the appropriate definition for that word.   

If the string is more than one word, the default behaviour is to look for substring matches when not finding for the original input.

Results are an object who's various properties may differ according to the Dictionary it belongs to. Each one should have the primary attributes:
* `headword` - The word that generally appears in bold as the head of the entry in a print edition of the dictionary, 
* `parent_lexicon` - The name of the dictionary the headword belongs to, 
* `parent_lexicon_details` - More details on the dictionary
* `content` - The main body of the entry. Will have a nested array of definitions. The arrays are always labelled `senses` and each one can be another nested array of either `senses` or a string `definition` for that particular sense. Additional attributes such as `grammar` (with `morphology`, `verbal_stem` and/or `binyan_form` nested) may also appear inside `content`. 


#### Parameters

**lookup_ref**
Will fine-tune the search for matches that have also been correlated to that specific text. Can help in reducing too many results but may also prevent correct results from being returned when internal mapping data isn't complete yet.  

**never_split**
Will limit lookup to only the actual input string and not substrings of it, regardless of if it returns any results or not. 

**always_split**
The reverse of the above. Will always return additional results that match substrings of the input word, even if the original input returned results. The original word results should take precedence in the result list. 

