Sefaria's Topics collection is organized as an ontology based on [BFO](https://en.wikipedia.org/wiki/Basic_Formal_Ontology). Below is a basic overview of BFO's structure followed by some of the more important nodes Sefaria added. The `slug` is the unique ID used in our database.

[BFO Overview](https://github.com/Sefaria/Sefaria-Project/wiki/Documentation-for-Topics-Hierarchy#BFO-Overview)

[Overview of Sefaria Nodes](https://github.com/Sefaria/Sefaria-Project/wiki/Documentation-for-Topics-Hierarchy#overview-of-sefaria-nodes)

[Overview of Sefaria link types](https://github.com/Sefaria/Sefaria-Project/wiki/Documentation-for-Topics-Hierarchy#overview-of-sefaria-link-types)

# BFO Overview
For a complete documentation of BFO see [here](https://github.com/BFO-ontology/BFO#implementations)
Below are some notes should help give an idea of what each node means.

| `slug` |  Name |  Description |  Parents |
|---|---|---|---|
| entity  |  Entity |  Root node |  N/A |
|  continuant | Continuant  |  Can only be sliced in space and not in time. Entity that continues to exist through time while maintaining it’s identity | entity  |
| occurent  | Occurent  | Where continuants get applied / executed. Can be sliced in time.  |  entity |
| independent-continuant | Independent Continuant | Exists independent of anything else. Ex: People, planets, ping pong balls. | continuant |
| specifically-dependent-continuant | Specifically Dependent Continuant | Ex: qualities. Requires some other instance to exist for it to exist. Can’t have headache without head. Can’t have color without surface | continuant |
| generically-dependent-continuant | Generically Dependent Continuant | Ex: PDF file or a law. Not dependent on a single entity to exist but dependent in general on another entity |continuant|
|acts|Process|Always is 1d. An act which takes time to complete|occurent|
|process-boundary|Process Boundary|Beginning of process, end, threshold in process. By definition occupies 0d temporal region|occurent|
|temporal-region|Temporal Region|A temporal region is an occurrent entity that is part of time as defined relative to some reference frame.|occurent|
|spatiotemporal-region|Spatiotemporal Region| A spatiotemporal region is an occurrent entity that is part of spacetime.|occurent|
|material-entity|Material Entity|Rough Definition: Everything that has molecules as parts|independent-continuant|
|immaterial-entity|Immaterial Entity||independent-continuant|
|quality|Quality||specifically-dependent-continuant|
|realizable-entity|Realizable Entity||specifically-dependent-continuant|
|process-profile|Process Profile||acts|
|instant|Zero-Dimensional Temporal Region||temporal-region|
|one-dimensional-temporal-region|One-Dimensional Temporal Region||temporal-region|
|object|Object|Ex. human (boundary is skin). Entity with continuous boundary.|material-entity|
|fiat-object-part|Fiat Object Part|Ex. arm, wall of room, tabletop. Subjective part of object that people refer to. arm doesn’t have complete boundary.|material-entity|
|object-aggregate|Object Aggregate|Ex. population, nation. Only contains members which are themselves objects or object aggregates.|material-entity|
|relational-quality|Relational Quality||quality|
|role|Role||realizable-entity|
|disposition|Disposition||realizable-entity|
|places|Site|Ex. valleys, tunnels, dents, digestive tract, airspace. Covers various types of holes. 3D, not made of matter and bounded partly  by material entity or  all fiat boundaries. Manhattan is a site when referring to the space above manhattan island where people live and not the physical island.|immaterial-entity|
|continuant-fiat-boundary|Continuant Fiat Boundary|Ex. entrance to a cave. Doesn’t have to be completely mathematical. A way of demarcating objects.|immaterial-entity|
|zero-dimensional-continuant-fiat-boundary|Zero-dimensional Continuant Fiat Boundary||continuant-fiat-boundary|
|one-dimensional-continuant-fiat-boundary|One-dimensional Continuant Fiat Boundary||continuant-fiat-boundary|
|two-dimensional-continuant-fiat-boundary|Two-dimensional Continuant Fiat Boundary||continuant-fiat-boundary|
|function|Function||disposition|

# Overview of Sefaria Nodes
Below are some of the most important nodes Sefaria added to the ontology. Many are self-explanatory.

| `slug` |  Name |  Description |  Parents |
|---|---|---|---|
|musical-process|Musical Process||art|
|fasting|Fasting||days|
|freedom|Freedom||disposition|
|middot|Middot||disposition|
|emotions|Emotions||disposition|
|knowledge|Knowledge||disposition|
|theological-tenets|Theological Tenets||religion|
|philosophy|Philosophy||generically-dependent-continuant|
|halakhah|Halakhah||law|
|science|Science||generically-dependent-continuant|
|language-entity|Language Entity||generically-dependent-continuant|
|texts|Texts||generically-dependent-continuant|
|ethics|Ethics||generically-dependent-continuant|
|group-of-people|Group of People||group-of-living-creatures|
|group-of-animals|Group of Animals||group-of-living-creatures|
|group-of-plants|Group of Plants||group-of-living-creatures|
|peoples|Peoples||group-of-people|
|halachic-principles|Halachic Principles||halakhah|
|rabbinic-holidays|Rabbanic Holidays||holidays|
|torah-holidays|Torah Holidays||holidays|
|food|Food||inanimate-object|
|language|Language||language-entity|
|letters|Letters||language-entity|
|phrase|Phrase||language-entity|
|animals|Animal||living-creature|
|people|People||living-creature|
|plants|Plants||living-creature|
|living-creature|Living Creature||object|
|inanimate-object|Inanimate Object||object|
|group-of-living-creatures|Group of Living Creatures||object-aggregate|
|group-of-inanimate-objects|Group of Inanimate Objects||object-aggregate|
|weeks|Weeks||one-dimensional-temporal-region|
|months|Months||one-dimensional-temporal-region|
|seasons|Seasons||one-dimensional-temporal-region|
|years|Years||one-dimensional-temporal-region|
|holidays|Holidays||one-dimensional-temporal-region|
|part-of-day|Part of Day||one-dimensional-temporal-region|
|days|Days||one-dimensional-temporal-region|
|biblical-figures|Biblical Figures||People|
|mishnaic-people|Mishnaic People||People|
|talmudic-people|Talmudic People||People|
|geon-person|Geon Person||People|
|rishon-person|Rishon Person||People|
|achron-person|Achron Person||People|
|modern-person|Modern Person||People|
|religion|Religion||philosophy|
|magic|Magic||philosophy|
|||||
|||||
|||||
|||||
|||||
|||||
|||||
|||||
|||||
|||||
|||||
|||||
|||||
|||||
|||||
|||||
|||||
|||||

# Overview of Sefaria link types

Below is an exhaustive list of all of the link types that can exist between nodes. Each topic link in our database must be of one of these types. Each link is bidirectional. If reading the link in the 'forward' direction, you should use `slug`. Reading it in the backwards direction, use `inverseSlug`. For example, see this link:

```
{
    "fromTopic": "isaac",
    "toTopic": "abraham",
    "linkType": "child-of"
}
```

In the forward direction, it would be read as `isaac` -`child-of`-> `abraham`. In the backwards direction, it would be `abraham`-`parent-of`-> `isaac`. All links in our database are saved using the link type's `slug`, not `inverseSlug`. 

Links with the same `slug` and `inverseSlug` are symmetrical. Currently, there has been no work done to infer topic links from existing links (e.g. if we know a is child of b and c is sibling of a then c is child of b).

## Link types between people

The following are link types that are meant to connect two different people

| `slug` | `inverseSlug` |  Description |
|---|---|---|
|child-of|parent-of||
|child-in-law-of|parent-in-law-of||
|sibling-of|sibling-of||
|descendant-of|ancestor-of||
|taught|learned-from||
|corresponded-with|corresponded-with||
|opposed|opposed||
|cousin-of|cousin-of||
|spouse-of|spouse-of||
|has-role|role-of||
|gender-of|has-gender||

## Link types between other types of nodes

| `slug` | `inverseSlug` |  Description | Valid From | Valid To
|---|---|---|---|---|
|person-participates-in-event|event-has-person-participant|person which participates in an historical event|people|history|
|adjacent-to|adjacent-to|independent thing which is next to another thing. e.g. menorah -adjacent-to-> shulchan|independent-continuant|independent-continuant|
|causes|has-cause|an action which causes another action|acts|acts|
|member-of|has-member|physical thing which is part of a group. e.g. judah maccabee -member-of-> maccabees|material-entity|object-aggregate|
|physically-contains|physically-contained-in|independent thing which physically contains another independent thing. e.g. israel -physically-contains-> jerusalem|independent-continuant|independent-continuant|
|temporally-contains|temporally-contained-in|time thing which contains another time thing. e.g. week -temporally-contains-> shabbat|occurent|occurent|
|participates-in|has-participant|non-time entity which takes part in a time entity. e.g. shabbat-candles -> participates-in-> shabbat|continuant|occurent|
|precedes|preceded-by|time entity which comes before another time thing. e.g. shabbat -precedes-> sunday|occurent|occurent|
|applies-halacha|has-halachic-application|a halachic action which applies a certain halacha. e.g. shaking-lulav -applies-halacha-> laws-of-lulav|halachic-process|halakhah|
|specifically-dependent-on|has-specific-dependence|a specifically dependent continuant which depends on entity to exist. you cannot imagine this SDC existing without this entity. e.g. the role god-of-the-patriarchs specifically-dependent-on-> the-patriarchs|specifically-dependent-continuant OR generically-dependent-continuant|entity|
|relationship-of|has-relationship|relationship's connection to people in the relationship. e.g. moshe-and-aharons-relationship -specifically-dependent-on-> moshe|specific-person-relationship|people|
|leader-of|has-leader|person who was a leader of this people|people|peoples|

## General link types

The following link types can connect any two nodes

| `slug` | `inverseSlug` |  Description |
|---|---|---|
|is-a|is-category-of|Describes ontological hierarchy between nodes. A - is-a -> B implies that B is a more general type of A|
|displays-under|displays-above|Describes display structure of nodes. This is used to display the table of contents for topics on Sefaria's frontend|
|synonymous-with|synonymous-with||
|alternate-spelling-of|alternate-spelling-of||
|similar-to|similar-to||
|dissimilar-to|dissimilar-to||
|related-to|related-to||
|sheets-related-to|has-sheets-related-to||