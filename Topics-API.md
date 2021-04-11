### Data Model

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

Returns information about a specific topic. `topic` is meant to be the `slug` of the 

|Param|Default|Explanation|
|---|---|---|
|with_links|0|1 or 0. If 1, includes intra-topic links in the result, under `links`|
|annotate_links|0|1 or 0. If 1, adds the following fields to each intra-topic link: `title`, `titleIsTransliteration`, `shouldDisplay`, `order`.|
|group_related|0|1 or 0. If 1, groups link types with the `groupRelated` key set to true. This will simulate how the sidebar looks on the Sefaria site.|
|with_refs|0|1 or 0. If 1, adds refs tagged with this topic under the `refs` key.|
|annotate_time_period|0|1 or 0. If 1, add time period data under `timePeriod` key.|

### GET /api/ref-topic-links/:ref

Returns a list of topics that are linked to `ref`
If URL param `annotate=1` is set, will behave the same way as `annotate_links` on the API [GET /api/topics/:topic](https://github.com/Sefaria/Sefaria-Project/wiki/Topics-API#get-apitopicstopic)

Below is a sample result for `GET /api/ref-topic-links/Job.1`

    [
        {
            linkType: "about",
            class: "refTopic",
            dataSource: {
                en: "Aspaklaria",
                he: "אספקלריא",
                slug: "aspaklaria"
            },
            is_sheet: false,
            order: {
                tfidf: 52.461137246105025,
                numDatasource: 2,
                availableLangs: [
                    "en",
                    "he"
                ],
                comp_date: -1300,
                order_id: "A00020200010006-00010012",
                pr: 3.603113227621803
            },
            topic: "satan",
            anchorRef: "Job 1:6-12",
            anchorRefExpanded: [
                "Job 1:6",
                "Job 1:7",
                "Job 1:8",
                "Job 1:9",
                "Job 1:10",
                "Job 1:11",
                "Job 1:12"
            ]
        },
    ]

### GET /api/topics-graph/:topic

| Parameter | Explanation | Default |
|---|---|---|
| link-type | link type to query in the graph. See [here](https://github.com/Sefaria/Sefaria-Project/wiki/Documentation-for-Topics-Hierarchy#overview-of-sefaria-link-types) for an explanation of the link types in our database | is-a |
| max-depth | depth to traverse the graph. -1 will traverse the entire graph. 0 will only return the current node | -1 |
 
Returns topics and links connected to `topic` by `link-type` recursively. For example `GET /api/topics-graph/halakhah?link-type=is-a` will return all topics in the halakhic portion of the ontology.

Since this API deals heavily with the ontology and topics data model, [this](https://github.com/Sefaria/Sefaria-Project/wiki/Documentation-for-Topics-Hierarchy#overview-of-sefaria-link-types) page will be helpful to explain what is possible.
