The Sefaria Linker recognizes references on a web page, links them to the corresponding texts on Sefaria, and optionally provides a popup containing the text of the references. 

It can be run either as a bookmarklet from a browser or embedded into page code.  If run as a bookmarklet, a user can find references on any webpage s/he visits by clicking the bookmarklet.  If embedded into page code, it will find references every time any user loads the page.  (You can get browser bookmarklets [here](http://www.sefaria.org/linker))

## Embed Code
Place this code on your web page, just before the `</body>` tag. These lines will work for a static HTML page. If your site dynamically loads content after the page loads (e.g. Single Page Applications) see [here](https://github.com/Sefaria/Sefaria-Project/wiki/Sefaria-Auto-Linker#dynamic-sites)
```
	<script type="text/javascript" charset="utf-8" src="https://www.sefaria.org/linker.js"></script>
	<script>
	    sefaria.link();
	</script>
```

## Options
Options can be passed in an object to the call to `sefaria.link()` that will change the behavior of the plugin
### `selector`
The `selector` option is used to specify which elements should be checked for references.  The value of selector is a string - a CSS selector.  You can specify an `#id` a `.class` or any other CSS selector.  

If it is not specified, all of the textual content within the `<body>` tag is checked for links. 

### `mode`
The `mode` option affects how the found references behave.  If not specified, the default is "popup-click" mode.

The value of `mode` is one of the following strings:
* "popup-click" - when the the user clicks on a reference, a popup is displayed with the textual content.  Within the popup is a link to Sefaria.  

* "link" - The references are turned into links, which open in a new browser tab when clicked.  There is no popup with textual content. 

### `contentLang`
Sets the language used to display the textual content in the popup. Options are `bilingual`, `english`, and `hebrew`. The default value is `bilingual`.

### `interfaceLang`
Sets the language of the popup interface which controls the text in the bottom bar as well as the orientation from left to right or right to left. Options are `english` or `hebrew`. The default value is `english`.

### `excludeFromLinking`
Sets a CSS selector that defines elements on the page that you do *not* want to be linked. This may be useful for example if you have page headers where having links or a popup could be distracting. Anything within an existing <a> tag will be excluded by default. Citations that are found but excluded are still tracked for usage in the Web Pages section on Sefaria. The value of the parameter is a string which is any valid CSS selector.

### `excludeFromTracking`
Sets a CSS selector that defines elements on the page that you do *not* want to be tracked to display on the Web Pages section on Sefaria. This may be useful if you have recurring citations on your page that are not specifically relevant to that page in particular, for example a widget that always shows todays daf in Daf Yomi. The value of the parameter is a string which is any valid CSS selector.

### `quotationOnly`
This option only affects references in Hebrew. It has no effect on English references. If `true`, will only catch Hebrew references that use gershayim in the gematriya part of the reference. Use this option to limit false links created by the linker. A common example of a false positive is דברים לא. This phrase often doesn't refer to Deuteronomy 31. See the table below for examples where `quotationOnly: true` will link:

| Reference| Will Link? |
| ----------- | ----------- |
| בראשית יב      | NO       |
| בראשית י"ב   | YES        |
| בראשית א| YES |
| בראשית י"ב:א| YES |
| בראשית י"ב:יא| NO |

Notice that quotationOnly has no effect when the reference has only one letter in the gematriya (e.g. בראשית א).

### `parenthesesOnly`
Will limit search for references to text in parentheses (`()`) or brackets (`[]`). This is useful if you know references on your site tend to only exist in parentheses or brackets.

### `dynamic`
Set to `true` if you are calling the linker dynamically when content on your page changes after the initial page load. The tracking signal that the linker sends back to Sefaria so that pages can be included in our sidebar sends will normally look first canonical link tag on your page to set its URL. Since most dynamic pages don't update this tag as they change, setting `dynamic` to `true` will cause the linker to look to `window.href` for the URL instead.

### `popupStyles`
The `popupStyles` option allows for custom styling of the popup box - colors, borders, fonts, etc. 
If present, it must be a dictionary of JavaScript style attributes and their values. 
See examples below. 

### `hidePopupsOnMobile`
By default, for a better user experience, on small screens the Linker won't attempt to create popups, and instead will fall back to the `link` mode. If you want to use popups on all screen sizes, set this parameter to `false`.

## Dynamic Sites
The linker code searches for citations and creates links once when `sefaria.link()` is called. If you have a dynamic page where content changes after page load, you can make additional calls to `sefaria.link()` any time your content changes. You should pass the parameter `{dynamic: true}` to ensure the linker can recognize the correct URL for the page if it has changed.

## Versions
Now and again we may update the linker to provide additional functionality or modify the interface. If you plan on injecting custom styles, you may prefer to use a specific version of the linker. To do so, just simply append the version number to the base file name of the linker. e.g. `linker.v2.js`. the unversioned `linker.js` file will always be the most up to date. 

## Examples of calling the plugin with options
Only look for references in paragraphs with a "Torah" class.
```
	sefaria.link({selector: ".Torah"});
```

Invoke plugin in click-to-popup mode
```
	sefaria.link({mode: "popup-click"});
```

Add some custom styling to the popup box
```
	sefaria.link({
		popupStyles: {
			color: "#e3fc11",
			border: '4em solid black' 
		}
	});
```

Do all of the above, together
```
	sefaria.link({
		mode: "popup-click",
		selector: ".Torah",
		popupStyles: {
			color: "#e3fc11",
                	border: '4em solid black' 
		}
	});
```
Use only Hebrew for the interface and content
```
	sefaria.link({
		contentLang: "hebrew",
		interfaceLang: "hebrew"
	});
```

## Citation Format
We've worked pretty hard to help the linker capture as many references as possible.  In general, if the title is written out in full, followed by the numeric references, it will work well.  Every text on Sefaria can be referenced, but some of them are trickier than others. 

Going into a bit more detail:

* Punctuation shouldn't be an issue - space, comma, period, and colon in a reference will all be fine. 

* Dash has special meaning - it indicates a range (see the examples, below.)  Any extra dash will trip us up.  

* For each text, we recognize a number of common spelling variants.  For example, for "2 Kings", we'll recognize the titles: Melachim Bet, Melachim II, Second Kings, 2 Kings, II Melachim, Kings II, II Melakhim, and II Kings.  

* We'll recognize chapter level and verse level references, as well as ranges, so all of these are valid:

  * `Second Kings 2`
  * `II Kings, 2:5`
  * `II Kings 2 5`
  * `Kings II 2-4`
  * `2 Kings 2:3-6`
  * `Melachim II 2:3-3:3`

* Some texts use Talmudic numbering (not just the Talmud), for those, we expect the references in that form.  For example:

  * `Shabbat 7b`
  * `Zohar 2, 20b`  (That means volume 2, page 20b)
  * `Rif Shabbat 7b` (Refers to 7b in 'dapei ha Rif')

* You can make Talmud citations more specific by adding segments numbers to that, matching Sefaria's segmentation of the Talmud. These citations will look like `Shabbat 3b:6` and can also support ranges like `Shabbat 3b:5-11`. You can find Sefaria's segment numbers in the margins of the text on Sefaria. When you click a segment or highlight a range of segments, you will also see the segments reflected in the page URL. When you have a more specific citation, we'll be able to show users more relevant text in the popup, the links will point to a more precise location. More precise links are also prioritized above more general links in the Web Pages section pointing to your site on Sefaria as well.

Where we will fail to capture the reference is when the title is interwoven in the text.  For example:
`Mishnah Taanit 4:3` would work well, but `In the 3rd Mishnah of Taanit, chapter 4` would fail to match.  The general rule is - cite completely, and don't mix anything into the citation.  That will work well for most of the core canon - Tanakh, Mishnah, Tosefta, Talmud, Midrash, Zohar, etc. 

Where it gets trickier is with texts that have a complex structure.  For example, to cite the Four Questions in the Haggadah, this citation would work: `Haggadah, Magid, Four Questions`, as would a number of variants.  Still - it's unlikely that a citation like that will occur on its own.  The Mishneh Torah is a similar situation - we record many variants of section names of the Mishneh Torah, but citations are hard to get right without looking at exactly how its recorded in our system.  A foolproof way of always getting a good reference is to navigate to the text on Sefaria, select the text, and copy the citation from the URL.

### Testing Citations

If you are trying to create a citation in a way that Sefaria understand you can use the Sefaria search bar to test. If you type a recognized citation into the search bar and hit enter, it will navigated you directly to the text. If it performs a keyword search instead the citation was not recognized. As you start typing into the search bar you can use the autocomplete suggestions to see all of the spelling variations that Sefaria understands, which can help you get o the valid citation.

Alternatively, if you can find the text you are citing in Sefaria, the URL will include its citation just as Sefaria understands, where you will just want to replace "_" with " ", and "." with ":".
