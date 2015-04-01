# Google Chrome Extension #

| 01 Apr 2015 | 1.5.2 |
| ----------- | ------|

  * Project moved to [Github](https://github.com/StevenGBrown/javadoc-search-frame)

| 23 Jul 2014 | 1.5.1 |
| ------------| ------|

  * Menu mode: Update Ohloh URL to http://code.openhub.net/

| 04 May 2014 | 1.5 |
| ------------| ----|

  * Options will automatically be synced to any Chrome browser that the user is logged into.
  * Redesigned the options page.
  * Menu mode: Update koders URL to http://code.ohloh.net/ ([#7](/StevenGBrown/javadoc-search-frame/issues/7))
  * Menu mode: Add [GrepCode](http://grepcode.com/) search. ([#7](/StevenGBrown/javadoc-search-frame/issues/7))
  * Retain focus when auto-opening a link in Google Chrome. ([#12](/StevenGBrown/javadoc-search-frame/issues/12))
  * The Camel Case search now matches packages in the same way as Eclipse, i.e. "j.l.O" matches "java.lang.Object".
  * Add a "Help" link next to the "Options" link.

| 05 Feb 2014 | 1.4.6 |
| ------------| ------|

  * Recognise the interface links created by the Java 8 Javadoc tool. ([#9](/StevenGBrown/javadoc-search-frame/issues/9))([#10](/StevenGBrown/javadoc-search-frame/issues/10))
  * The keyboard shortcuts can now be configured from the extensions page.
  * Requires Google Chrome 25 or later.

| 21 Aug 2013 | 1.4.5 |
| ------------| ------|

| 30 Dec 2012 | 1.4.4 |
| ------------| ------|

  * The Ctrl+Shift+S and Ctrl+Shift+A shortcuts now work from any frame. ([#3](/StevenGBrown/javadoc-search-frame/issues/3))
  * When viewing a single package, clicking on a class link opens the correct page. ([#5](/StevenGBrown/javadoc-search-frame/issues/5))
  * The `escape` button now removes only the currently displayed portion of the search query in recent versions of Google Chrome, which matches the behaviour of the clear button (x). It would previously clear the entire field.
  * Requires Google Chrome 18 or later.

| 10 Oct 2011 | 1.4.3 |
| ------------| ------|

  * Fixed timing issue that sometimes stopped the links from appearing.
  * Clarify message displayed when the options cannot be configured.
  * Remove the "tabs" permission.
  * Requires Google Chrome 14 or later.

| 25 Jan 2011 | 1.4.2 |
| ------------| ------|

  * Added support for Javadoc pages served from the top level of a domain, e.g. http://javadoc.hudson-labs.org.

| 01 Jan 2011 | 1.4.1 |
| ------------| ------|

  * Reduced occurrence of timing issue that sometimes prevented the links from appearing.

| 27 Dec 2010 | 1.4 |
| ------------| ----|

  * Re-enabled the HTML5 search field.

| 15 Aug 2010 | 1.3.1 |
| ------------| ------|

  * Reverted back to version 1.2 behavior until [Webkit Bug 34393](https://bugs.webkit.org/show_bug.cgi?id=34393) is fixed in the stable channel.

| 15 Aug 2010 | 1.3 |
| ------------| ----|

  * Now uses an HTML5 search field.

| 28 May 2010 | 1.2 |
| ------------| ----|

  * Added support for `https://` Javadoc pages.

| 12 May 2010 | 1.1 |
| ------------| ----|

  * Method search is now supported for `file://` URLs.
  * Added `MEMBER_NAME` and `FIELD_NAME` as synonyms of `METHOD_NAME` in the menu options.
  * Focus is now given to the search field via the HTML5 autofocus attribute, if it is supported by the browser.

| 30 Dec 2009 | 1.0 |
| ----------- | --- |

  * Now available as a Google Chrome Extension, supported by Google Chrome 4.

# Greasemonkey (Mozilla Firefox and Safari)

| 01 Apr 2015 | 1.5.2 |
| ----------- | ------|

  * Project moved to [Github](https://github.com/StevenGBrown/javadoc-search-frame)

| 23 Jul 2014 | 1.5.1 |
| ----------- | ----- |

  * Menu mode: Update Ohloh URL to http://code.openhub.net/

| 04 May 2014 | 1.5 |
| ----------- | --- |

  * Redesigned the options page.
  * Menu mode: Update koders URL to http://code.ohloh.net/ ([#7](/StevenGBrown/javadoc-search-frame/issues/7))
  * Menu mode: Add [GrepCode](http://grepcode.com/) search. ([#7](/StevenGBrown/javadoc-search-frame/issues/7))
  * The Camel Case search now matches packages in the same way as Eclipse, i.e. "j.l.O" matches "java.lang.Object".
  * Add a "Help" link next to the "Options" link.

| 05 Feb 2014 | 1.4.6 |
| ----------- | ----- |

  * Recognise the interface links created by the Java 8 Javadoc tool. ([#9](/StevenGBrown/javadoc-search-frame/issues/9))([#10](/StevenGBrown/javadoc-search-frame/issues/10))

| 21 Aug 2013 | 1.4.5 |
| ----------- | ----- |

  * Compatible with Mozilla Firefox 22. ([#6](/StevenGBrown/javadoc-search-frame/issues/6))

| 30 Dec 2012 | 1.4.4 |
| ----------- | ----- |

  * The clear button (x) is now displayed again in recent versions of Mozilla Firefox. ([#4](/StevenGBrown/javadoc-search-frame/issues/4))
  * When viewing a single package, clicking on a class link opens the correct page. ([#5](/StevenGBrown/javadoc-search-frame/issues/5))

| 10 Oct 2011 | 1.4.3 |
| ----------- | ----- |

  * Clarify message displayed when the options cannot be configured.

| 12 May 2010 | 1.1 |
| ----------- | --- |

  * Added `MEMBER_NAME` and `FIELD_NAME` as synonyms of `METHOD_NAME` in the menu options.
  * Focus is now given to the search field via the HTML5 autofocus attribute, if it is supported by the browser.

| 30 Dec 2009 | 1.0 |
| ----------- | --- |

  * The Options page (previously the Settings page) is now displayed in a separate tab.
  * Menu links are now opened in new tabs.
  * Simplified the syntax used to define the package menu and class menu.

Search functionality:
  * Packages can now be matched by a Camel Case search, i.e. `JLO` will match `java.lang.Object`.
  * Inner classes can now be matched directly, i.e. `StaticPart` will match `org.aspectj.lang.JoinPoint.StaticPart`.

Supported pages:
  * The package links are now displayed even for Javadoc pages that do not have a package frame, e.g. http://www.zentus.com/sqlitejdbc/api/

| 13 Jun 2009 |
| ----------- |

  * Added support for Google Chrome 2 and 3.

| 22 Mar 2009 |
| ----------- |

Search functionality:
  * The package depth is now taken into account when determining the best match. A lower package depth is preferred.

| 21 Mar 2009 |
| ----------- |

  * Added support for Google Chrome 1.
  * Added a setting to control whether the package frame is hidden. If the package frame is not hidden, only the classes list can be searched. This matches the behaviour of the [Javadoc Incremental Search](http://www.teria.com/~koseki/tools/gm/javadoc_isearch/index.html) script.
  * Download progress is now displayed when loading an anchor link, if the browser supports it.
  * It is now possible to open the settings page when an external page is displayed in the summary frame.

Search functionality:
  * The script attempts to select a best match which is displayed at the top of the search list. If there is no obvious best match, it will not be displayed.
  * Headers in the search list are only displayed when at least one item of that type is displayed in the search list.
  * A message is displayed when no search results are found.
  * Fixed timing issues when entering a search query: it is no longer necessary to pause before entering the next part of the search query or opening the item at the top of the search list.
  * When opening the menu for a selected anchor, both the selected package or class and the selected anchor are displayed at the top of the search list.
  * Fixes to the searching behaviour when matching inner classes or classes containing digits.

Supported pages:
  * Can now handle Javadoc pages that are embedded within another frame, i.e. http://publib.boulder.ibm.com/infocenter/ablxhelp/v8r4m0/index.jsp?topic=/com.ibm.db2.abx.java.doc/841doc/blox/index.html
  * Can now handle the Jetty Source XRef pages, i.e. http://jetty.mortbay.org/xref/index.html

| 9 Jan 2009 |
| ---------- |

  * The header for each type (e.g. package, interface, class, etc.) is displayed only when at least one link of that type is found on the page.
  * Added a `Settings` page to allow the `auto_open`, `class_menu` and `package_menu` Firefox user preferences to be configured without using the `about:config` page (the `log` preference has been dropped).

Supported pages:
  * Can now handle Javadoc pages that do not have title attributes for the class anchor tags (e.g. http://www.cise.ufl.edu/~dgoldste/oop/oop-javadoc/) or that have additional whitespace.

| 3 Mar 2008 |
| ---------- |

Supported pages:
  * Can now handle Javadoc pages that do not have package frames, e.g. http://www.zentus.com/sqlitejdbc/api/

| 24 Feb 2008 |
| ----------- |

Initial release. This is a fork of the [Javadoc Incremental Search](http://www.teria.com/~koseki/tools/gm/javadoc_isearch/index.html) user script version 0.5.

Changes made:
  * The packages frame and the classes frame are merged into a single frame. The search field allows searching all packages and classes at once. Classes can be searched for by simple name or canonical name.
  * When the search field has the focus, the `CTRL+Enter` key combination will open the package or class displayed at the top of the search frame in a new tab.
  * The escape key can be used to clear the search field.
  * Added Firefox user preferences to allow the behaviour of the script to be customised: `auto_open`, `class_menu`, `package_menu` and `log`.