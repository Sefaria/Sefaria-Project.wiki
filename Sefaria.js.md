# Javascript Wrapper for Sefaria

Sefaria offers an hosted Javascript bundle (npm packaging will be a good next step) which gives Javascript access to:

* Wrappers for various Sefaria APIs, which make calls to our server to fetch data.
* A caching framework for data from our API, so subsequent calls are fast
* Some utility functions for dealing with text citations references as Sefaria understands them.

To use the code, include this script tag in an HTML page:

    <script src="https://www.sefaria.org/sefaria.js"></script>

This will give you a `Sefaria` object in the global namespace. 

## Useful data already on the Sefaria object

`Sefaria.toc` - a tree organizing all texts on Sefaria into categories. Each terminal object contains some basic information about each such as titles in Hebrew and English. More detailed information is available by calling `Sefaria.index` or `Sefaria.indexDetails`.

`Sefaria.books` - an array of strings representing every text title known to Sefaria, including named sections of complex texts.

`Sefaria.booksDict` - the same content as `Sefaria.books` but in object form, making it easier to check is any string is a known book title.

## API Methods

Most API methods include a callback to receive the data. If data already exists in the cache, the callback is called immediately. If a function is called without a callback, it returns data available in the cache immediately and `null` if no data is in the cache. 

### Sefaria.text(ref, options, callback)

Fetches text for `ref`. 

`options` is an object that may optionally contain the settings for `context`, `pad`, `commentary`, `version`, `lang`, and `wrapLinks` corresponding to the parameters of the [[Text API]]. All of these parameters are off by default, except for `wrapLinks`. To accept the defaults pass `{}` as the options parameter.

### Sefaria.index(title)

Returns simple index information for the text named `title`, which is preloaded from `Sefaria.toc`. For more details information use `Sefaria.indexDetails`. 

### Sefaria.indexDetails(title, callback)

Returns complete index document for `title`.

### Sefaria.links(ref, callback)

Returns a list of texts that are connected to `ref`. 

### Sefaria.search.execute_query(args)

Searches the Sefaria library by keyword. `args` requires the string field `query` and a function in `success` to be called with the returned data. Full `args` fields are:

         query: query string
         size: size of result set
         from: from what result to start
         type: null, "sheet" or "text"
         get_filters: if to fetch initial filters
         applied_filters: filter query by these filters
         field: field to query in elastic_search
         sort_type: chonological or relevance
         exact: if query is exact
         success: callback on success
         error: callback on error

### Sefaria.lexicon(words, ref, callback)

Returns definitions available for the string `words`. Optionally include `ref` to narrow definitions to those that are associated with a specific verse in Tanakh. See [[Lexicon API]].

### Sefaria.shape(title, callback)

Returns information about the shape of the text with `title` (how many sections and segments it has). See [[Shape API]].

## Utility Functions
