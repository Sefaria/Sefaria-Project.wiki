The related API is central to the functioning of Sefaria's sidebar. It retrieves all data related to a ref. Currently the structure of the API result looks like:

    {
        links: [...<link documents>],
        sheets: [...<sheet documents>],
        topics: [...<topic documents>],
        notes: [...<note documents>],
        webpages: [...<webpage documents]
    }

Each key in the result corresponds can be fetched individually using the corresponding API. The return values of these APIs are documented below:

- [Links](https://github.com/Sefaria/Sefaria-Project/wiki/API-Documentation#links-api)
- [Sheets](https://github.com/Sefaria/Sefaria-Project/wiki/Source-Sheets-Document-Format)
- [Topics](https://github.com/Sefaria/Sefaria-Project/wiki/Topics-API#get-apiref-topic-linksref)
- Notes (No individual API as of now)
- Webpages (No individual API as of now)

Below are the features that are in common with each of the keys of the related API result

- anchorRef. The exact ref which is connected to this document. This can be a ranged ref (e.g. Genesis 1:1-3)
- anchorRefExpanded. A list of segment refs which cover the range of `anchorRef`.

Example:

    {
        ...<rest of document>,
        anchorRef: "Genesis 1:31-2:2",
        anchorRefExpanded: [
            "Genesis 1:31",
            "Genesis 2:1",
            "Genesis 2:2"
        ]
    }

## Guide for extending the Related API

As stated above, the related API is a conglomeration of smaller APIs. Each document returned from the related API needs to have anchorRef and anchorRefExpanded fields. This guide will explain how to add a new key to the related API. It is meant for Sefaria engineers, but can be used by contributors or people who want to fork the repo.

### Mongo

The assumption is that the collection that is being queried has some type of ref field on each document. For example, the `sheets` collection has a field `includedRefs` which stores the refs of the sheet. The issue is that these refs can be ranged refs, making it challenging to query.

The convention is to add a field `expandedRefs` which expands all refs on the document down to the segment level. When saving documents to this collection, one should use `Ref.expand_refs(input_refs)` (see documentation in Ref class). One should also add a Mongo index for the `expandedRefs` field to improve query efficiency.

### API

This API takes a ref as query input to be known as `query_ref`. The API is meant to return all documents that include any ref that overlaps `query_ref`. Use the following snippet to query the collection:

```python
    query_ref_object = Ref(query_ref)
    segment_refs = [r.normal() for r in query_ref_object.all_segment_refs()]
    results = MyNewDocumentSet({"expandedRefs": {"$in": segment_refs}}, hint=<expandedRefs_indexName>)
```

where `MyNewDocumentSet` inherits `AbstractMongoSet` and represents a set of documents from your new collection. `expandedRefs_indexName` should be replaced with the name of the Mongo index you created on the `expandedRefs` field. This is necessary since often Mongo has trouble locating the proper index quickly enough.

You will then want to loop through your results and annotate each result with its corresponding `anchorRef` and `anchorRefExpanded`. Below is a snippet which can be used to do this

```python
    api_results = []
    for document in results:
        document_refs = document.refs
        document_expanded_refs = document.expandedRefs
        anchor_ref_list, anchor_ref_expanded_list = query_ref_object.get_all_anchor_refs(segment_refs, document_refs, document_expanded_refs)
        for anchor_ref, anchor_ref_expanded in zip(anchor_ref_list, anchor_ref_expanded_list):
             contents = document.contents()
             contents["anchorRef"] = [r.normal() for r in anchor_ref]
             contents["anchorRefExpanded"] = [r.normal() for r in anchor_ref_expanded]
             api_results += [contents]
```
