The Vilna Page of Talmud will show references to where passages are repeated elsewhere in the Talmud. We don't have these links yet, but in theory it should be very easy for us to mine for them and add them automatically.

We could walk through the text of the Bavli with our texts API and search for N-grams in our search index (ElasticSearch, currently up at d1.sefaria.org:9200). For large enough N (5?), any match we find should be a relevant repetition and could be posted to Sefaria as a link. This is basically mashup of our own APIs, a could all be done in some python scripts. 
