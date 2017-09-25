## The Problem
It’s relatively easy to make static web content accessible, so long as you use the right HTML tags, and include the proper alt and title tags to help assistive technology identify elements of the page that were are invisible. Using standard HTML web elements also allows for keyboard navigation to work more or less out of the box, and since early websites were essentially styled with a simple document structure to mirror the printed page, they remained relatively easy to navigate for all users.

But complex web applications require structures (e.g. interactive controls) that go beyond what regular HTML offers. We've crafted Sefaria using many divs and spans wrapped with lots of CSS and Javascript in order to get the site to "look" & function the way we might expect it to. However, doing so without paying attention to accessibility means that users who access the site using assistive technology are unable to access large swaths of the information and interactivity we offer.

## An Example
![Screen shot of Sefaria Source Sheet header](https://i.imgur.com/G567peP.png)

Original Code:
`<div id="save" class="button" onclick="...">...</div>`

This example is visible and clickable to sighted-users, but is unselectable by users navigating via the keyboard, and is functionally invisible to a screen reader and other assistive technology which understands this to be identical to just regular text.

Better: 
`<div id="save" class="button" tabindex="0" onkeyup="..." onclick="...">...</div>`

This adds keyboard navigation to the element, but it's still functionally invisible to a screen reader.

Best:
`<div id="save" role="button" class="button" tabindex="0" onkeyup="..." onclick="...">...</div>`

This adds the ARIA role attribute so that assistive technologies can now render it properly.

Another Best Alternative:
`<button id="save" class="button">`
No JS required, however requires additional CSS hacking to get it to look the same cross-browser, and isn't always possible in all situations

## A digression on ARIA
**ARIA =  Accessible Rich Internet Applications** in short it helps assistive technology understand the `role` (what type of widget is this? (e.g. 'slider')), the `state` (what is its situation? (e.g. 'disabled')), and its `identity` (what does it represent? (e.g. 'volume control'))

This information is mapped by the browser to the operating system's accessibility API and exposed to assistive technologies. Which (ideally) will automatically announce widget-specific hints and prompts (e.g. JAWS "... button - to activate, press SPACE bar")

More details: https://www.w3.org/TR/wai-aria/

## Suggestions/Best Practices
_this is a work in progress_ 
1. Don’t use ARIA: That is, if what you are doing can be done using a regular HTML element or attribute do that instead. i.e. use `<button>` above instead. This has the added benefit of assistive tech working immediately and without any additional work required.

1. Use ARIA: If you’re stuck with markup that you can’t change easily or really need to display it differently add the tags in. We’ve now tried to bake as many of these as possible into our existing React Components where we’ve already deployed them, (e.g.: https://github.com/Sefaria/Sefaria-Project/blob/master/static/js/Misc.jsx#L144) and we will be deploying these as we move forward but the general principle is to just tack on a role and and an aria-tag where appropriate. e.g.:

   * Headings -- if you can’t use `h1-h6`:
      * `<p class="heading1" __role="heading"__ __aria-level="1"__>Fake Level Heading 1</p>__`
      * `<p class="heading2" __role="heading"__ __aria-level="2"__>Fake Level Heading 2</p>__`
