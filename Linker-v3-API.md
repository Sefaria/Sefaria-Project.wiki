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
| metaDataForTracking | dadfd.   | No |
| text  | dfasdf.     | Yes |

### Response format

adfs

### with_text format

dfasdf

### debug format

dafsdfsd