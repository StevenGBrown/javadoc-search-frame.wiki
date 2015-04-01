#summary Changes made for each release.

# Google Chrome Extension #

| 23 Jul 2014 | 1.5.1 |
|:------------|:------|

  * Menu mode: Update Ohloh URL to http://code.openhub.net/

| 04 May 2014 | 1.5 |
|:------------|:----|

  * Options will automatically be synced to any Chrome browser that the user is logged into.
  * Redesigned the options page.
  * Menu mode: Update koders URL to http://code.ohloh.net/ ([issue 7](https://code.google.com/p/javadoc-search-frame/issues/detail?id=7))
  * Menu mode: Add [GrepCode](http://grepcode.com/) search. ([issue 7](https://code.google.com/p/javadoc-search-frame/issues/detail?id=7))
  * Retain focus when auto-opening a link in Google Chrome. ([issue 12](https://code.google.com/p/javadoc-search-frame/issues/detail?id=12))
  * The Camel Case search now matches packages in the same way as Eclipse, i.e. "j.l.O" matches "java.lang.Object".
  * Add a "Help" link next to the "Options" link.

| 05 Feb 2014 | 1.4.6 |
|:------------|:------|

  * Recognise the interface links created by the Java 8 Javadoc tool. ([issue 9](https://code.google.com/p/javadoc-search-frame/issues/detail?id=9))([issue 10](https://code.google.com/p/javadoc-search-frame/issues/detail?id=10))
  * The keyboard shortcuts can now be configured from the extensions page.
  * Requires Google Chrome 25 or later.

| 21 Aug 2013 | 1.4.5 |
|:------------|:------|

| 30 Dec 2012 | 1.4.4 |
|:------------|:------|

  * The Ctrl+Shift+S and Ctrl+Shift+A shortcuts now work from any frame. ([issue 3](https://code.google.com/p/javadoc-search-frame/issues/detail?id=3))
  * When viewing a single package, clicking on a class link opens the correct page. ([issue 5](https://code.google.com/p/javadoc-search-frame/issues/detail?id=5))
  * The `escape` button now removes only the currently displayed portion of the search query in recent versions of Google Chrome, which matches the behaviour of the clear button (x). It would previously clear the entire field.
  * Requires Google Chrome 18 or later.

| 10 Oct 2011 | 1.4.3 |
|:------------|:------|

  * Fixed timing issue that sometimes stopped the links from appearing.
  * Clarify message displayed when the options cannot be configured.
  * Remove the "tabs" permission.
  * Requires Google Chrome 14 or later.

| 25 Jan 2011 | 1.4.2 |
|:------------|:------|

  * Added support for Javadoc pages served from the top level of a domain, e.g. `http://javadoc.hudson-labs.org`.

| 01 Jan 2011 | 1.4.1 |
|:------------|:------|

  * Reduced occurrence of timing issue that sometimes prevented the links from appearing.

| 27 Dec 2010 | 1.4 |
|:------------|:----|

  * Re-enabled the HTML5 search field.

| 15 Aug 2010 | 1.3.1 |
|:------------|:------|

  * Reverted back to version 1.2 behavior until [Webkit Bug 34393](https://bugs.webkit.org/show_bug.cgi?id=34393) is fixed in the stable channel.

| 15 Aug 2010 | 1.3 |
|:------------|:----|

  * Now uses an HTML5 search field.

| 28 May 2010 | 1.2 |
|:------------|:----|

  * Added support for `https://` Javadoc pages.

| 12 May 2010 | 1.1 |
|:------------|:----|

  * Method search is now supported for `file://` URLs.<br>
<ul><li>Added <code>MEMBER_NAME</code> and <code>FIELD_NAME</code> as synonyms of <code>METHOD_NAME</code> in the menu options.<br>
</li><li>Focus is now given to the search field via the HTML5 autofocus attribute, if it is supported by the browser.</li></ul>

<table><thead><th> 30 Dec 2009 </th><th> 1.0 </th></thead><tbody></tbody></table>

<ul><li>Now available as a Google Chrome Extension, supported by Google Chrome 4.</li></ul>

<h1>Greasemonkey (Mozilla Firefox and Safari)</h1>

<table><thead><th> 23 Jul 2014 </th><th> 1.5.1 </th></thead><tbody></tbody></table>

<ul><li>Menu mode: Update Ohloh URL to <a href='http://code.openhub.net/'>http://code.openhub.net/</a></li></ul>

<table><thead><th> 04 May 2014 </th><th> 1.5 </th></thead><tbody></tbody></table>

<ul><li>Redesigned the options page.<br>
</li><li>Menu mode: Update koders URL to <a href='http://code.ohloh.net/'>http://code.ohloh.net/</a> (<a href='https://code.google.com/p/javadoc-search-frame/issues/detail?id=7'>issue 7</a>)<br>
</li><li>Menu mode: Add <a href='http://grepcode.com/'>GrepCode</a> search. (<a href='https://code.google.com/p/javadoc-search-frame/issues/detail?id=7'>issue 7</a>)<br>
</li><li>The Camel Case search now matches packages in the same way as Eclipse, i.e. "j.l.O" matches "java.lang.Object".<br>
</li><li>Add a "Help" link next to the "Options" link.</li></ul>

<table><thead><th> 05 Feb 2014 </th><th> 1.4.6 </th></thead><tbody></tbody></table>

<ul><li>Recognise the interface links created by the Java 8 Javadoc tool. (<a href='https://code.google.com/p/javadoc-search-frame/issues/detail?id=9'>issue 9</a>)(<a href='https://code.google.com/p/javadoc-search-frame/issues/detail?id=10'>issue 10</a>)</li></ul>

<table><thead><th> 21 Aug 2013 </th><th> 1.4.5 </th></thead><tbody></tbody></table>

<ul><li>Compatible with Mozilla Firefox 22. (<a href='https://code.google.com/p/javadoc-search-frame/issues/detail?id=6'>issue 6</a>)</li></ul>

<table><thead><th> 30 Dec 2012 </th><th> 1.4.4 </th></thead><tbody></tbody></table>

<ul><li>The clear button (x) is now displayed again in recent versions of Mozilla Firefox. (<a href='https://code.google.com/p/javadoc-search-frame/issues/detail?id=4'>issue 4</a>)<br>
</li><li>When viewing a single package, clicking on a class link opens the correct page. (<a href='https://code.google.com/p/javadoc-search-frame/issues/detail?id=5'>issue 5</a>)</li></ul>

<table><thead><th> 10 Oct 2011 </th><th> 1.4.3 </th></thead><tbody></tbody></table>

<a href='http://code.google.com/p/javadoc-search-frame/downloads/detail?name=javadoc_search_frame_1_4_3.user.js'>Download</a>

<ul><li>Clarify message displayed when the options cannot be configured.</li></ul>

<table><thead><th> 12 May 2010 </th><th> 1.1 </th></thead><tbody></tbody></table>

<a href='http://code.google.com/p/javadoc-search-frame/downloads/detail?name=javadoc_search_frame_20100512.user.js'>Download</a>

<ul><li>Added <code>MEMBER_NAME</code> and <code>FIELD_NAME</code> as synonyms of <code>METHOD_NAME</code> in the menu options.<br>
</li><li>Focus is now given to the search field via the HTML5 autofocus attribute, if it is supported by the browser.</li></ul>

<table><thead><th> 30 Dec 2009 </th><th> 1.0 </th></thead><tbody></tbody></table>

<a href='http://code.google.com/p/javadoc-search-frame/downloads/detail?name=javadoc_search_frame_20091230.user.js'>Download</a>

<ul><li>The Options page (previously the Settings page) is now displayed in a separate tab.<br>
</li><li>Menu links are now opened in new tabs.<br>
</li><li>Simplified the syntax used to define the package menu and class menu.</li></ul>

Search functionality:<br>
<ul><li>Packages can now be matched by a Camel Case search, i.e. <code>JLO</code> will match <code>java.lang.Object</code>.<br>
</li><li>Inner classes can now be matched directly, i.e. <code>StaticPart</code> will match <code>org.aspectj.lang.JoinPoint.StaticPart</code>.</li></ul>

Supported pages:<br>
<ul><li>The package links are now displayed even for Javadoc pages that do not have a package frame, e.g. <a href='http://www.zentus.com/sqlitejdbc/api/'>http://www.zentus.com/sqlitejdbc/api/</a></li></ul>

<table><thead><th> 13 Jun 2009 </th></thead><tbody></tbody></table>

<a href='http://code.google.com/p/javadoc-search-frame/downloads/detail?name=javadoc_search_frame_20090613.user.js'>Download</a>

<ul><li>Added support for Google Chrome 2 and 3.</li></ul>

<table><thead><th> 22 Mar 2009 </th></thead><tbody></tbody></table>

<a href='http://code.google.com/p/javadoc-search-frame/downloads/detail?name=javadoc_search_frame_20090322.user.js'>Download</a>

Search functionality:<br>
<ul><li>The package depth is now taken into account when determining the best match. A lower package depth is preferred.</li></ul>

<table><thead><th> 21 Mar 2009 </th></thead><tbody></tbody></table>

<a href='http://code.google.com/p/javadoc-search-frame/downloads/detail?name=javadoc_search_frame_20090321.user.js'>Download</a>

<ul><li>Added support for Google Chrome 1.<br>
</li><li>Added a setting to control whether the package frame is hidden. If the package frame is not hidden, only the classes list can be searched. This matches the behaviour of the <a href='http://www.teria.com/~koseki/tools/gm/javadoc_isearch/index.html'>Javadoc Incremental Search</a> script.<br>
</li><li>Download progress is now displayed when loading an anchor link, if the browser supports it.<br>
</li><li>It is now possible to open the settings page when an external page is displayed in the summary frame.</li></ul>

Search functionality:<br>
<ul><li>The script attempts to select a best match which is displayed at the top of the search list. If there is no obvious best match, it will not be displayed.<br>
</li><li>Headers in the search list are only displayed when at least one item of that type is displayed in the search list.<br>
</li><li>A message is displayed when no search results are found.<br>
</li><li>Fixed timing issues when entering a search query: it is no longer neccesary to pause before entering the next part of the search query or opening the item at the top of the search list.<br>
</li><li>When opening the menu for a selected anchor, both the selected package or class and the selected anchor are displayed at the top of the search list.<br>
</li><li>Fixes to the searching behaviour when matching inner classes or classes containing digits.</li></ul>

Supported pages:<br>
<ul><li>Can now handle Javadoc pages that are embedded within another frame, i.e. <a href='http://publib.boulder.ibm.com/infocenter/ablxhelp/v8r4m0/index.jsp?topic=/com.ibm.db2.abx.java.doc/841doc/blox/index.html'>http://publib.boulder.ibm.com/infocenter/ablxhelp/v8r4m0/index.jsp?topic=/com.ibm.db2.abx.java.doc/841doc/blox/index.html</a>
</li><li>Can now handle the Jetty Source XRef pages, i.e. <a href='http://jetty.mortbay.org/xref/index.html'>http://jetty.mortbay.org/xref/index.html</a></li></ul>

<table><thead><th> 9 Jan 2009 </th></thead><tbody></tbody></table>

<a href='http://code.google.com/p/javadoc-search-frame/downloads/detail?name=javadoc_search_frame.user.js'>Download</a>

<ul><li>The header for each type (e.g. package, interface, class, etc.) is displayed only when at least one link of that type is found on the page.<br>
</li><li>Added a <code>Settings</code> page to allow the <code>auto_open</code>, <code>class_menu</code> and <code>package_menu</code> Firefox user preferences to be configured without using the <code>about:config</code> page (the <code>log</code> preference has been dropped).</li></ul>

Supported pages:<br>
<ul><li>Can now handle Javadoc pages that do not have title attributes for the class anchor tags (e.g. <a href='http://www.cise.ufl.edu/~dgoldste/oop/oop-javadoc/'>http://www.cise.ufl.edu/~dgoldste/oop/oop-javadoc/</a>) or that have additional whitespace.</li></ul>

<table><thead><th> 3 Mar 2008 </th></thead><tbody></tbody></table>

Supported pages:<br>
<ul><li>Can now handle Javadoc pages that do not have package frames, e.g. <a href='http://www.zentus.com/sqlitejdbc/api/'>http://www.zentus.com/sqlitejdbc/api/</a></li></ul>

<table><thead><th> 24 Feb 2008 </th></thead><tbody></tbody></table>

Initial release. This is a fork of the Javadoc Incremental Search user script version 0.5 available at <a href='http://www.teria.com/~koseki/tools/gm/javadoc_isearch/index.html'>http://www.teria.com/~koseki/tools/gm/javadoc_isearch/index.html</a>.<br>
<br>
Changes made:<br>
<ul><li>The packages frame and the classes frame are merged into a single frame. The search field allows searching all packages and classes at once. Classes can be searched for by simple name or canonical name.<br>
</li><li>When the search field has the focus, the <code>CTRL+Enter</code> key combination will open the package or class displayed at the top of the search frame in a new tab.<br>
</li><li>The escape key can be used to clear the search field.<br>
</li><li>Added Firefox user preferences to allow the behaviour of the script to be customised: <code>auto_open</code>, <code>class_menu</code>, <code>package_menu</code> and <code>log</code>.