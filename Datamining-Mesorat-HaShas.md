The Vilna Page of Talmud contains the Mesorat HaShas, which gives cross-references to parallel Talmudic texts. Inspired by this concept, we have implemented an algorithm for automatically generating our own set of links between parallel passages in the Bavli using ElasticSearch.

# Technical Overview
There are several stages to the algorithm. First, the entire text of the Bavli is broken down into 6-grams. These 6-grams are dumped to a series of json files. Then, for every 6-gram, a query is generated and sent to the ElasticSearch server. The results are stored in a dictionary which maps the daf where the 6-gram came from to the daf where the 6-gram was found. Once all the hits have been generated, hits are merged together, given a score representing their potential interest, and added to the results. These results can then be compared with the existing Mesorat HaShas links in the database, or posted as links through the API. 

# Scoring Algorithm
For every result, a score is assigned based on the potential interest of the link. For example, a 6 word common phrase found throughout the Talmud is not an interesting textual link, but a longer passage found in a only two or three places might be. The equation for the scoring algorithm is:
``
(Number of words - 6) * 10 - Average number of occurrences * 10 - 2 * (Number of Rabbinic chain words) - 5 * Number of Common Phrases - 20 * Number of Biblical Citations.
``
This algorithm can be tweaked to alter the results, as only links with a non-negative score get added to the database