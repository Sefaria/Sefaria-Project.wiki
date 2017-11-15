

Makes a query to Sefaria's search engine and returns results. Note our search engine is built on ElasticSearch. The current version of ElasticSearch we're using is 2.4. To read the complete documentation of their API, see . 

Requests to our search API should be made to the following URL: `https://search.sefaria.org/sefaria`

We expose two endpoints of the ElasticSearch API
1. POST `_search`: Make a query to the search database. [Full Documentation](https://www.elastic.co/guide/en/elasticsearch/reference/2.4/search.html)

This is a sample document in our search database:

      {
        "prev_content" : "",
        "path" : "Tanakh/Torah/Genesis",
        "titleVariants" : [ "Genesis", "Beresheet", "Bereshit", "Bereishis", "Gen.", "Ber", "Bereshith", "Breishit", "Bereishit", "Ber.", "Gen" ],
        "exact" : "In the beginning God created the heavens and the earth.",
        "comp_date" : -1400,
        "categories" : [ "Tanakh", "Torah" ],
        "lang" : "en",
        "pagesheetrank" : 190762.7589503033,
        "title" : "Genesis Chapter 1 Verse 1 (Jewish English Torah)",
        "heRef" : "בראשית א׳:א׳",
        "version" : "Jewish English Torah",
        "naive_lemmatizer" : "In the beginning God created the heavens and the earth.",
        "next_content" : "",
        "ref" : "Genesis 1:1",
        "order" : "A00000000010001"
      }

2. GET `_analyze`: See how a query will be analyzed by ElasticSearch [Full Documentation](https://www.elastic.co/guide/en/elasticsearch/reference/2.4/indices-analyze.html)

