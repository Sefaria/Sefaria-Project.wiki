For documentation on the data model for topics see [here](https://github.com/Sefaria/Sefaria-Project/wiki/Documentation-for-Topics-Hierarchy)

### GET /api/topics

Returns list of all topics, sorted by `numSources`, the number of sources + source sheets associated with each topic. URL param `limit` allows you to limit the total number of topics this returns. Default value is 1000.

Results are an array with elements similar to the one below.

```
{
    slug: "torah",
    titles: [
        {
            text: "Torah",
            lang: "en",
            primary: true
        },
        {
            text: "תורה",
            lang: "he",
            primary: true
        },
        {
            text: "Chumash",
            lang: "en"
        }
    ],
    numSources: 2854,
    good_to_promote: true,
    primaryTitle: {
        en: "Torah",
        he: "תורה"
    }
}
```

### GET /api/topics/:topic

|Param|Default|Explanation|
|---|---|---|
|with_links|0|1 or 0. If 1, includes intra-topic links in the result|
|annotate_links|0|1 or 0. If 1, |
|group_related|0|1 or 0. If 1, |
|with_refs|0|1 or 0. If 1, |