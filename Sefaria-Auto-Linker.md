# Sefaria Auto-Linker
The Sefaria auto linker recognizes references on a web page, links them to the corresponding texts on Sefaria, and optionally provides a popup containing the text of the references. 

It can be run either as a bookmarklet from a browser or embedded into page code.  If run as a bookmarklet, a user can find references on any webpage the s/he visits by clicking the bookmarklet.  If embedded into page code, it will find references every time any user loads the page.

## Bookmarklet
You can get browser bookmarklets [here](http://www.sefaria.org/linker)

## Embed Code
Place this code on your web page, just before the `</body>` tag. 
```
	<script type="text/javascript" charset="utf-8" src="http://sefaria.org/linker.js"></script>
	<script>
	    sefaria.link();
	</script>
```

## Options for embed code
Options can be passed to the call to `sefaria.link()` that will change the behavior of the plugin
### `selector`
The `selector` option is used to specify which elements should be checked for references.  The value of selector is a string - a CSS selector.  You can specify an `#id` a `.class` or any other CSS selector.  

If it is not specified, all of the textual content within the `<body>` tag is checked for links. 

### `mode`
The `mode` option affects how the found references behave.  If not specified, the default is "popup-hover" mode.

The value of `mode` is one of the following strings:
* "popup-hover" - when the user's mouse hovers over a reference, a popup with the textual content is displayed.  A click on the reference goes to the content in Sefaria. 

* "popup-click" - when the the user clicks on a reference, a popup is displayed with the textual content.  Within the popup is a link to Sefaria.  

* "link" - The references are turned into links.  There is no popup with textual content. 

### `popupStyles`
The `popupStyles` option allows for custom styling of the popup box - colors, borders, fonts, etc. 
If present, it must be a dictionary of JavaScript style attributes and their values. 
See examples below. 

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


