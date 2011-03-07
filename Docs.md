# Direct links to headings on the docs page

([[mklabs |https://github.com/mklabs]] wrote this)

Currently, the wiki is already using hash anchor to manage page state. Had quickly worked a [first iteration](//github.com/MkLabs/html5boilerplate-site/commit/4b87700f4beeda28781cfe2c89d39232a5fa190f) to implement this feature. We use a second # to indicate the headings we want to scroll to when the content comes in (we could use another delimiter if we want to).

* The url part after the second # was case sensitive (internally use :contains selector) and had to match the exact heading text you'll want to refer (even with blank spaces leading to urls escaped).


Not confortable with the use of blank spaces on header (most of time got escaped), has changed to something like:

`/docs/#FAQs#no-seriously-its-boilerplate-fault` instead of `/docs/#FAQs#No Seriously, its Boilerplate's fault!`

hash part after the second # stands for the heading we want to refer:

* based on heading's text
* lowercased
* any _special_ character is ignored, must match `/[^a-z|A-Z|\d|\s|-]/` regex (are allowed a-z, A-Z, 0-9, blank spaces and -)
* blank spaces are then replaced by - delimiter: `replace(/\s/g, '-')`  A `-` string would got escaped to `---`

Those generated 'meta' header are added to the data-wiki-hdr attribute for each :header tag.

This is a "start with" pattern meaning that `/docs/#FAQs#what-is` would match the first heading that starts with 'What is' or 'what is'. You can then refine by being more specific.

### Example on FAQs page

<table>
  <thead><tr><th>heading</th><th>anchor</th></tr></thead>
<tbody>
<tr><td>wtf is this thing?</td><td><a href="http://mklabs.github.com/html5boilerplate-site/#FAQs#wtf-is-this-thing">wtf-is-this-thing</a></td></tr><tr><td>Help! My code with Boilerplate is not working!</td><td><a href="http://mklabs.github.com/html5boilerplate-site/#FAQs#help-my-code-with-boilerplate-is-not-working">help-my-code-with-boilerplate-is-not-working</a></td></tr><tr><td>No Seriously, its Boilerplate's fault!</td><td><a href="http://mklabs.github.com/html5boilerplate-site/#FAQs#no-seriously-its-boilerplates-fault">no-seriously-its-boilerplates-fault</a></td></tr><tr><td>Why is the URL for jQuery without "http""?</td><td><a href="http://mklabs.github.com/html5boilerplate-site/#FAQs#why-is-the-url-for-jquery-without-http">why-is-the-url-for-jquery-without-http</a></td></tr><tr><td>Can I integrate 960.gs with HTML5 Boilerplate?</td><td><a href="http://mklabs.github.com/html5boilerplate-site/#FAQs#can-i-integrate-960gs-with-html5-boilerplate">can-i-integrate-960gs-with-html5-boilerplate</a></td></tr><tr><td>If I don't want to support IE6 and I don't want my sites to be IE6 compatible so I can make them lighter, what parts should I remove?</td><td><a href="http://mklabs.github.com/html5boilerplate-site/#FAQs#if-i-dont-want-to-support-ie6-and-i-dont-want-my-sites-to-be-ie6-compatible-so-i-can-make-them-lighter-what-parts-should-i-remove">if-i-dont-want-to-support-ie6-and-i-dont-want-my-sites-to-be-ie6-compatible-so-i-can-make-them-lighter-what-parts-should-i-remove</a></td></tr><tr><td>I can't get EmulateIE8 mode to work in IE9 Beta</td><td><a href="http://mklabs.github.com/html5boilerplate-site/#FAQs#i-cant-get-emulateie8-mode-to-work-in-ie9-beta">i-cant-get-emulateie8-mode-to-work-in-ie9-beta</a></td></tr><tr><td>Why is the analytics code at the bottom? Google recommends we put it in the head</td><td><a href="http://mklabs.github.com/html5boilerplate-site/#FAQs#why-is-the-analytics-code-at-the-bottom-google-recommends-we-put-it-in-the-head">why-is-the-analytics-code-at-the-bottom-google-recommends-we-put-it-in-the-head</a></td></tr><tr><td>How should script.js and plugin.js be used? What should go in these files?</td><td><a href="http://mklabs.github.com/html5boilerplate-site/#FAQs#how-should-scriptjs-and-pluginjs-be-used-what-should-go-in-these-files">how-should-scriptjs-and-pluginjs-be-used-what-should-go-in-these-files</a></td></tr><tr><td>What if I want a different JavaScript Library?</td><td><a href="http://mklabs.github.com/html5boilerplate-site/#FAQs#what-if-i-want-a-different-javascript-library">what-if-i-want-a-different-javascript-library</a></td></tr><tr><td>What is the document.write() catch stuff?</td><td><a href="http://mklabs.github.com/html5boilerplate-site/#FAQs#what-is-the-documentwrite-catch-stuff">what-is-the-documentwrite-catch-stuff</a></td></tr><tr><td>What are print styles and why do you need them?</td><td><a href="http://mklabs.github.com/html5boilerplate-site/#FAQs#what-are-print-styles-and-why-do-you-need-them">what-are-print-styles-and-why-do-you-need-them</a></td></tr><tr><td>The phone numbers are looking twice as large and have a Skype highlight!</td><td><a href="http://mklabs.github.com/html5boilerplate-site/#FAQs#the-phone-numbers-are-looking-twice-as-large-and-have-a-skype-highlight">the-phone-numbers-are-looking-twice-as-large-and-have-a-skype-highlight</a></td></tr><tr><td>Help! IE does not seem to apply styles to :focus?!</td><td><a href="http://mklabs.github.com/html5boilerplate-site/#FAQs#help-ie-does-not-seem-to-apply-styles-to-focus">help-ie-does-not-seem-to-apply-styles-to-focus</a></td></tr><tr><td>Have you considered head.js?</td><td><a href="http://mklabs.github.com/html5boilerplate-site/#FAQs#have-you-considered-headjs">have-you-considered-headjs</a></td></tr><tr><td>What is profiling, and how do I use it, why do I want it?</td><td><a href="http://mklabs.github.com/html5boilerplate-site/#FAQs#what-is-profiling-and-how-do-i-use-it-why-do-i-want-it">what-is-profiling-and-how-do-i-use-it-why-do-i-want-it</a></td></tr><tr><td>edit this page and ask your own questions below and they will be answered.</td><td><a href="http://mklabs.github.com/html5boilerplate-site/#FAQs#edit-this-page-and-ask-your-own-questions-below-and-they-will-be-answered">edit-this-page-and-ask-your-own-questions-below-and-they-will-be-answered</a></td></tr><tr><td>Is this thing HTML4 / XHTML compatible?</td><td><a href="http://mklabs.github.com/html5boilerplate-site/#FAQs#is-this-thing-html4--xhtml-compatible">is-this-thing-html4--xhtml-compatible</a></td></tr>
</tbody>
</table>


Oh, and we can omit the `Home` part to use [##web-server-configuration](http://mklabs.github.com/html5boilerplate-site/##web-server-config), it would request the home file and slide over to matching heading.

### URLs pattern

<table>
   <thead><tr><th>URLs</th><th>Action</th></tr></thead>
   <tbody>
     <tr><td>/docs/</td><td>Loads in default file</td></tr>
     <tr><td>/docs/#filename</td><td>Loads in the the specified file</td></tr>
     <tr><td>/docs/#filename#heading</td><td>Loads in filename, then slides to proper heading if one matches /^heading/ (starts with heading) pattern</td></tr>
     <tr><td>/docs/##heading</td><td>Shortcut to link directly to a heading in the home page</td></tr>
   </tbody>
</table>

### Even more experimental

Use some sort of simple server-side URL rewriting (like mod_rewrite) and a smart use of [the history api](http://developers.whatwg.org/history.html#the-history-interface), namely the pushState/replaceState method (very much like it's done on the new github tree slider). It would make possible to have URLs looking similar to `/docs/FAQs/no-seriously-its-boilerplate-fault/` or `/docs/FAQs#no-seriously-its-boilerplate-fault`.
 