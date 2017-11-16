

Makes a query to Sefaria's search engine and returns results. Note our search engine is built on ElasticSearch. The current version of ElasticSearch we're using is 2.4. To read the complete documentation of their API, see . 

Requests to our search API should be made to the following URL: `https://search.sefaria.org/sefaria`

We expose two endpoints of the ElasticSearch API
* 
1. `POST _search`: Make a query to the search database. [Full Documentation](https://www.elastic.co/guide/en/elasticsearch/reference/2.4/search.html)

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

Each document represents a segment in our library. Any of the fields in this document can be queried. 
Below is a description of some of the fields

* `exact`: Holds content from Sefaria segment. Field is indexed by the `standard` analyzer. Read more about analyzers [here](https://www.elastic.co/guide/en/elasticsearch/reference/2.4/analysis.html)

* `naive_lemmatizer`: Holds content from Sefaria segment. Field is indexed by the `sefaria-naive-lemmatizer` analyzer. This analyzer does basic lemmatization for Hebrew inputs

* `ref`: The Sefaria reference

* `lang`: Language of content

### Example queries

* Simple query for exact text results 

      {
         "from": 0,  // document offset
         "size": 100, //number of documents to return
         "highlight":{  
            "pre_tags":[ // tags to wrap terms that were found
               "<b>"
            ],
            "post_tags":[
               "</b>"
            ],
            "fields":{ // size of the text returned, in characters
               "exact":{
                  "fragment_size":200
               }
            }
         },
         "sort":[ // fields of the document to use when sorting results. sorts are applied sequentially.
            {
               "comp_date":{}
            },
            {
               "order":{}
            }
         ],
         "query":{
            "filtered":{
               "query":{
                  "match_phrase":{
                     "exact":{
                        "query":"משה"
                     }
                  }
               },
               "filter":{ 
                  "type":{ 
                     "value":"text"  
                  }
               }
            }
         }
      }

Note the query above is filtered to `"_type" = "text"`. There are two `type`s in our search database: `text` and `sheet`. `text` contains all of the contents of our text library. `sheet` contains the contents of our source sheets library. Read more about Types [here](https://www.elastic.co/guide/en/elasticsearch/reference/2.4/_basic_concepts.html#_type)

* Simple query for sheets 

      {
         "from": 0,
         "size":100,
         "highlight":{
            "pre_tags":[
               "<b>"
            ],
            "post_tags":[
               "</b>"
            ],
            "fields":{
               "content":{
                  "fragment_size":200
               }
            }
         },
         "sort":[
            {
               "comp_date":{}
            },
            {
               "order":{}
            }
         ],
         "query":{
            "filtered":{
               "query":{
                  "match_phrase":{
                     "content":{
                        "query":"משה"
                     }
                  }
               },
               "filter":{
                  "type":{
                     "value":"sheet"
                  }
               }
            }
         }
      }

* Query text using broad analyzer (`sefaria-naive-lemmatizer`) which parses Hebrew queries using heuristics. This involves converting plural to singular, removing prefixes and dealing with מלא and חסר spellings.

       {
          "from":0,
          "size":100,
          "highlight":{
             "pre_tags":[
                "<b>"
             ],
             "post_tags":[
                "</b>"
             ],
             "fields":{
                "naive_lemmatizer":{
                   "fragment_size":200
                }
             }
          },
          "sort":[
             {
                "comp_date":{}
             },
             {
                "order":{}
             }
          ],
          "query":{
             "filtered":{
                "query":{
                   "match_phrase":{
                      "naive_lemmatizer":{ //querying the naive_lemmatizer field
                         "query":"משה",
                         "slop":10 // maximum distance between terms, in words
                      }
                   }
                },
                "filter":{
                   "type":{
                      "value":"text"
                   }
                }
             }
          }
       }

* Query text using relevance ranking. Ranking is based on a variation of the [PageRank](https://en.wikipedia.org/wiki/PageRank) algorithm using our link set plus references cited in source sheets.

      {
         "from":0,
         "size":100,
         "highlight":{
            "pre_tags":[
               "<b>"
            ],
            "post_tags":[
               "</b>"
            ],
            "fields":{
               "naive_lemmatizer":{
                  "fragment_size":200
               }
            }
         },
         "query":{
            "function_score":{
               "field_value_factor":{
                  "field":"pagesheetrank", // sort using pre calculated pagesheetrank values
                  "missing":0.04
               },
               "query":{
                  "filtered":{
                     "query":{
                        "match_phrase":{
                           "naive_lemmatizer":{
                              "query":"משה",
                              "slop":10
                           }
                        }
                     },
                     "filter":{
                        "type":{
                           "value":"text"
                        }
                     }
                  }
               }
            }
         }
      }

* Query filtered to a specific book in our library

      {
         "from":0,
         "size":100,
         "highlight":{
            "pre_tags":[
               "<b>"
            ],
            "post_tags":[
               "</b>"
            ],
            "fields":{
               "exact":{
                  "fragment_size":200
               }
            }
         },
         "sort":[
            {
               "comp_date":{

               }
            },
            {
               "order":{

               }
            }
         ],
         "aggs":{
            "type":{
               "terms":{
                  "field":"_type",
                  "size":0
               }
            }
         },
         "query":{
            "filtered":{
               "query":{
                  "match_phrase":{
                     "exact":{
                        "query":"משה"
                     }
                  }
               },
               "filter":{
                  "bool":{
                     "must":[
                        {
                           "or":[
                              {
                                 "regexp":{
                                    "path":"Tanakh\\/Torah\\/Exodus.*"
                                 }
                              }
                           ]
                        },
                        {
                           "type":{
                              "value":"text"
                           }
                        }
                     ]
                  }
               }
            }
         }
      }

2. `POST _analyze`: See how a query will be analyzed by ElasticSearch [Full Documentation](https://www.elastic.co/guide/en/elasticsearch/reference/2.4/indices-analyze.html)

The JSON object included in the request should include the following fields:

`analyzer`: Name of analyzer you want to use. Currently Sefaria uses the `standard` analyzer for exact searches and the `sefaria-naive-lemmatizer` analyzer for broad searches

`text`: Text you want to analyze

Below is a sample query 



