# Commentary Matcher

The commentary matcher can be found in `Sefaria-Data/data_utilities/dibur_hamatchil_matcher.py`. It is meant to be used when a commentary quotes short sections from a base text, without explicitly saying where in the text his comment is referring to. The script matches blocks of commentary to blocks of base text. There actually a few useful tools in the script, which will be explained below

## Tutorial

To explain how to use the tools, the example of matching Mishnah Berurah to Shulchan Arukh, Orach Chaim will be used. 

An example comment of the Mishnah Berurah is
> (א) ופרשת שמע - וצריך לכתוב ד' דאחד כל כך גדולה כמו ד' דלתי"ן קטנים [מ"א] ואפשר שאין משערין באותו כתב רק כל שיש בו דלתי"ן קטנים מאד סגי ומשום הכי נוהגין לכתוב רק גדולה משאר דלתי"ן שבאותו כתב: