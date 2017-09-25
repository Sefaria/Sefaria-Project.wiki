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

2. Use ARIA: If you’re stuck with markup that you can’t change easily or really need to display it differently add the tags in. We’ve now tried to bake as many of these as possible into our existing React Components where we’ve already deployed them, (e.g.: https://github.com/Sefaria/Sefaria-Project/blob/master/static/js/Misc.jsx#L144) and we will be deploying these as we move forward but the general principle is to just tack on a role and and an aria-tag where appropriate. e.g.:

   * Headings -- if you can’t use `h1-h6`: 
      * `<p class="heading1" role="heading" aria-level="1">Fake Level Heading 1</p>`
      * `<p class="heading2" role="heading" aria-level="2">Fake Level Heading 2</p>`
   _[Example](https://github.com/Sefaria/Sefaria-Project/blob/f4fbdd4c1033a0ad77ac5d226b5fc17a8ffc7e1a/static/js/ReaderTextTableOfContents.jsx#L290)_

   * Toggle Button: 
      * `<span tabindex="0" role="button" aria-pressed="false" class="...">Option</span>`
      * `<span tabindex="0" role="button" aria-pressed="true" class="...">Option</span>`

   * Radio Button: 
      * `<span tabindex="-1" role="radio" aria-checked="false" class="...">Yes</span>`
      * `<span tabindex="0" role="radio" aria-checked="true" class="... selected">No</span>`
      * `<span tabindex="-1" role="radio" aria-checked="false" class="...">Maybe</span>`
   _[Example](https://github.com/Sefaria/Sefaria-Project/blob/585935056248a536cccc019d96361f201c906c84/templates/account_settings.html#L32)_

3. `aria-label` is your friend: This ARIA attribute effectively tacks on whatever message you assign to it, to whatever element its associated with, and is automagically read immediately after the content is by the screen reader. We now use this to explain those interactions that are difficult to explain without seeing them (i.e. this is how we notify a user that clicking on a segment [will bring up the connections panel](https://github.com/Sefaria/Sefaria-Project/blob/f4fbdd4c1033a0ad77ac5d226b5fc17a8ffc7e1a/static/js/TextRange.jsx#L444) or how to 
[navigate within a search filter box](https://github.com/Sefaria/Sefaria-Project/blob/785da2b25fa6e354eb29d44285df58614328f9a2/static/js/SearchFilters.jsx#L458) ). If you need to give directions or a little more explanation to a non-sighted user, this is the most effective way to do so, even if the rest of the markup isn’t perfect.

4. Focus, focus, focus: to be usable – all interactive controls must be:
focusable, in the logical tab order, visible when they receive focus, have a clear indication of focus, and operable with the keyboard. The easiest way to do this is by using the proper HTML elements (i.e. `<a>` & `<button>` and forms are focusable natively. In the event you can’t, use tabindex=“0” with the appropriate role. There are times when you need to refocus the user automatically (popping up a modal, opening a new reader panel, etc) -- most of this code should now be baked in, but be aware when creating new interfaces. _[Example of focusing on a newly opened panel in multipanel mode](https://github.com/Sefaria/Sefaria-Project/blob/f4fbdd4c1033a0ad77ac5d226b5fc17a8ffc7e1a/static/js/ReaderApp.jsx#L708)_

5. Keyboard navigation is a requirement. Some of this will happen automatically by setting `tabindex` or again using native elements, but sometimes that isn't possible. The simplest example of this is using 
[escape to close a panel in multipanel mode](https://github.com/Sefaria/Sefaria-Project/blob/f4fbdd4c1033a0ad77ac5d226b5fc17a8ffc7e1a/static/js/ReaderPanel.jsx#L437), and the most complex is the menu navigation on source sheets.

## Current state and known issues
We now believe that users who access Sefaria with the help of assistive technologies should now have a comparable experience throughout the site to those who do so without (excepting editing source sheets). At worst, users should be able to explain to us what is and isn’t working for them so that we can fix it. 

We plan to continue to address these issues and build even richer accessible experiences going forward.
