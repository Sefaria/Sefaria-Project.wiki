The [Sefaria Linker](https://www.sefaria.org/linker) relies on a POST API, documented below. 

# Introduction

Takes in text input and returns the location and a Sefaria link for each citation in the text. Below is a table detailing current support by language.

| Language | Support | 
|----------|---------|
| English  | Basic support. Relies on a regular expression algorithm that can cause a high level of false positives and false negatives. Works better on simple sources like Tanakh, Mishnah, Talmud etc. Works more poorly on books with complicated titles or citations.   |
| Hebrew   | Relies on machine learning models. Aim is to limit false positives. Supports ibid citations. Will return multiple options if a citation is ambiguous.    |

# API

## POST /api/find-refs

This endpoint takes text as input and returns the location and a Sefaria link for each citation.

### URL parameters

| URL param | Description | Type | Default |
|---        | ---         | ---     | ---
| with_text | Return the text for each citation. See [with_text format section](#with_text-format) for details.       | 0 or 1      | 0 |
| debug | Return debug information for each citation. See [debug format section](#debug-format) for details. | 0 or 1 | 0 |
| max_segments | When `with_text` is `1`, what is the max number of segments to return for a citation. Limits size of response for general citations like `פרשת בראשית` | int. 0 means no limit. | 0 |

### POST body

POST body should be a serialized JSON with the following fields

| Field | Description | Required |
|---    | ---         | ---      |
| text  | Text to search for citations in. See [text format section](#text-format) for details.     | Yes |

### Response format

Response is in JSON in the following format

```javascript
{
   "title": {
      // data corresponding to results in the "title" field of the POST data
      "results": [
         "startChar": <int>,    // start character of result relative to input text.
         "endChar": <int>,      // end character of result relative to input text.
         "text": <str>,         // text of the citation for this result. corresponds to data.title.substring(startChar, endChar)
         "linkFailed": <bool>,  // true if reference was located but failed to be linked to a source on Sefaria. Could mean an error in the linker or the source doesn't exist on Sefaria.
         "refs": [<str>],       // list of references in Sefaria format that this result could be linked to. If more than one reference, then the citation was considered to be ambiguous.
      ],
      "refData": {
         // object with keys for every ref in "results".
         <ref>: {
            heRef: <str>,           // Hebrew translation of reference
            url: <str>,             // reference in URL form. Create a URL to Sefaria with this format: www.sefaria.org/<url>
            primaryCategory: <str>  // primary category of reference in Sefaria. Corresponds to location in table of contents ([sefaria.org/texts](sefaria.org/texts).
            he: <str>,              // Hebrew text of <ref>. Only included if `with_text` URL param is `1`.
            en: <str>,              // English text of <ref>. Only included if `with_text` URL param is `1`.
            isTruncated: <bool>     // Was text truncated. Only included if `with_text` URL param is `1` and `max_segments` URL param is greater than 0.
         }
      },  
      "debugData": [],  // array of debug data where each element corresponds to an element in "results". only included if "debug" URL param is `1`. see "debug format" section.
   },
   "body": {
       // data corresponding to results in the "body" field of the POST data
       // same format as "title" object
   }
}
```

### with_text format

When `with_text` URL param is `1`, the following keys are added to the response object at `response.title.refData` and `response.body.refData`.

| Field  | Description  |
|---|---|
| he   | Hebrew text of <ref> where `<ref>` is the key of the `refData` element.  |
| en  |  English text of <ref> where `<ref>` is the key of the `refData` element. |
|  isTruncated |  Was text truncated according to `max_segments` URL param. |

### debug format

// TO DO

### text format

The POST data field `text` should be formatted as follows:

```javascript
{
   "title": <str>,  // text of the title of the document. May be empty string when there is not title. Any citations found in the title will be assumed as context for citations found in the "body". This is useful for articles that focus on one Perek of Tanakh for example.
   "body": <str>  // text of the body of the document
}
```