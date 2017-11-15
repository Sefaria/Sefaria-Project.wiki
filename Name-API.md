Used as an "autocompleter", the name api takes a string and attempts to match that string against our data.

**url:** `api/name/(?P<name>.+)`

## Some examples:
(Tip: install a JSON viewer for your browser so you can experiment with these on your own)
### Rashi
<https://www.sefaria.org/api/name/Rashi>

    {
      "lang": "en",
      "is_ref": false,
      "type": "Person",
      "key": "Rashi",
      "completions": Array[16][
        "Rashi",
        "Rashi on Zevachim",
        "Rashi on Zephaniah",
        "Rashi on Zechariah",
        "Rashi on Yoma",
        "Rashi on Yevamot",
        "Rashi on Temurah",
        "Rashi on Taanit",
        "Rashi on Sukkah",
        "Rashi on Sotah",
        "Rashi on Song of Songs",
        "Rashi on Shevuot",
        "Rashi on Shabbat",
        "Rashi on Sanhedrin",
        "Rashi on Ruth",
        "Rashi on Psalms"
      ]
    }
As can be seen, _Rashi_ is both a person and a commentator (and as such, Sefaria has many indices that start with his name). _Rashi_ is not a valid **Ref**, but the suggested completions will lead to valid indices and Refs.