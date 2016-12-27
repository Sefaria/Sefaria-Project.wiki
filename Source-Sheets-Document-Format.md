# Source Sheets Document Format

Sefaria Source Sheets are stored in a simple, home-grown JSON format which includes some limited uses of HTML. For any source sheet you can access on Sefaria, you can see the JSON which underlies it by adding `/api/` to it the root of its URL path, e.g. http://www.sefaria.org/api/sheets/6.

## Overview

Source sheets include a number of top level fields setting is title, publication status and overall viewing options. The bulk of the sheet is stored in an array of sources objects which may be one of 4 types (Source, Outside Text, Media, Comment). Each source may further have option individual display options. 

Any textual content which a user may edit supports a subset of HTML tags which include: `a`, `b`, `i`, `u`, `em`, `strong`, `small`, `p`, `br`, `div`, `span` and `img`. 

## Top Level Fields
- `title` - HTML of the sheet title. HTML is allowed to format the sheet header, but in UI contexts on the site the title is shown stripped of HTML.
- `options` - object with fields describing general options for how the sheet is viewed. While a user is viewing a sheet, they can change the value of each of their fields to (temporarily) adjust how they see the sheet. The `options` fields are:
    - `numbered` - boolean whether to show a source number before each source.
    - `boxed` - boolean whether to display a box around each source.
    - `bsd` - whether to show `בס"ד` at the top of the sheet.
    - `language` - what language the content of the sheet should appear in, either `english`, `hebrew` or `bilingual`. 
    - `layout` - for bilingual sheets, how languages should lay out, either `stacked` (Hebrew on top of English) or `sideBySide`. 
    - `langLayout` - for side by side bilingual sheets, which language should appear on which side, either `heLeft` (Hebrew on the left) or `heRight` (Hebrew on the right).
    - `divineNames` - what (if any) substitution scheme to use for the four letter name of G-d. Either `noSub` (no substitution), `yy` (substitute `יי`), `ykvk` (substitute `יקוק`) or `h` (substitute `ה'`).
- `tags` - an array of strings each representing a tag which applies to the sheet. 
- `group` - a string naming the Sefaria group to which a sheet belongs. Only members of a given group may set this field to that group name.
- `attribution` - [optional] HTML that stands in place of the authorship line of the sheet. Without this field, sheets include the line "Source Sheet by X" where X is the name and a link to the profile of the sheet owner. 
- `promptedToPublish`- an ISO timestamp representing the date when a user was prompted to publish the sheet. For sheets created external to Sefaria, setting this field to any time in the past will prevent future prompts on non-pubic sheets.  

## Sources

## Collaboration Options

## Fields Set only by the Server

A number of fields are set only internal to Sefaria's database and cannot be set except in the process of saving a sheet within Sefaria. These include:

- `id` - a unique integer ID.
- `_id` - a unique Mongo ID.
- `owner` - user ID of the sheet's owner.
- `views` - integer number of times the sheet has been viewed.
- `likes` - array of integer user IDs of users who like this sheet. 
- `dateCreated` - ISO timestamp when the document was first created.
- `dateModified` - ISO timestamp when the document last changed
- `lastModified` - ISO timestamp of the previous modification time, used to check if a sheet has been updated since the client last received its data.
