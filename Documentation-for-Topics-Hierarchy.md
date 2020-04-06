Sefaria's Topics collection is organized as an ontology based on [BFO](https://en.wikipedia.org/wiki/Basic_Formal_Ontology). Below is a basic overview of BFO's structure followed by some of the more important nodes Sefaria added. The `slug` is the unique ID used in our database.

# BFO Overview
For a complete documentation of BFO see [here](file:///Users/nss/Downloads/BFO2-Reference.pdf)
Below are some notes should help give an idea of what each node means.

| `slug` |  Name |  Description |  Parents |
|---|---|---|---|
| entity  |  Entity |  Root node |  N/A |
|  continuant | Continuant  |  Can only be slice in space and not in time. entity that continues to exist through time while maintaining it’s identity | entity  |
| occurent  | Occurent  | Where continuants get applied / executed. Can be sliced in time.  |  entity |
| independent-continuant | Independent Continuant | Exists independent of anything else. people, planets, ping pong balls | continuant |
| specifically-dependent-continuant | Specifically Dependent Continuant | Ex: qualities. requires some other instance to exist for it to exist. can’t have headache without head. can’t have color without surface | continuant |
| generically-dependent-continuant | Generically Dependent Continuant | Ex: PDF File or a law. Not dependent on a single entity to exist but dependent in general on another entity |continuant|
|acts|Process|Always is 1d. An act which takes time to complete|occurent|
|process-boundary|Process Boundary|Beginning of process, end, threshold in process. by definition occupies 0d temporal region|occurent|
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
