Wiki: [[Home]] | [Change Log](https://github.com/Midgetspy/Sick-Beard/wiki/ChangeLog)

***

# Version 494 (3/25/2012)

* Migrate users from nzbs.org to **beta**.nzbs.org
* Modified regex for the **SD.x264** format to include any separator instead of just \. in the filename
* Modified _restart.js_ to support changing the protocol/ip/port for SB behind a reverse proxy
* Added missing config logic for the synology metadata options
* Upgraded _tablesorter-2.0.3.min.js_ to _tablesorter-2.1.5.min.js_
  * Switched tablesorter code to an actively maintained repo by [Mottie](https://github.com/Mottie/tablesorter/)
  * Tweaked CSS and modified which widgets are used within tablesorter on various pages. ** may need to clear browser cache **
  * Rewrote data extraction method to take advantage of several improvements in the new tablesorter
  * Use localStorage (html5) instead of cookies to store sorting preference on home page
  * Fix sorting of empty values (keep null values on the bottom) to make things more logical
* Modified javascript logic to support shift-select operation to select a range on `displayShow` and `mass update` pages
* Modified the logic on how SB searches for new shows on tvdb by splitting words and then aggregating the results
  * Example: searching for `white collar` would return the results for `white collar` & `white` & `collar` -- excluding duplicates

  > This generally returns a wider chance of showing something relevant, with the most specific result at the top\.
  > The consequence of the split word search is that if any of the tvdb xml search results are malformed, it breaks the search\.

* Modified _browser.js_ to use localStorage (html5) rather than cookies
  * This provides better security and saves a http request (no IE6/7 support as you need a html5 capable browser)
  * This affected the manual post-process page only -- we populate/store the last successfully processed path
  * The switch from using cookie reduces the need for: _jquery.cookie.js_, _jquery.cookiejar.js_, and _jquery.json-2.2.min.js_ on this page
* Modified github api url to use http**s** to resolve intermittent issues
* Added logic to match year a show came out if its part of the name without the need for a scene exception
  * For example, the show `Lights Out` will match `Lights.Out.2011`
* Fixed provider **BTN** so it is not always enabled
* Added maxage argument to **NZBMatrix** backlog searches (uses the SB config usenet retention value)
* Fixed unicode error when creating metadata
* Changed the XML lib used from elementTree to minidom, in effort so solve namespace problems
* Fixed minor spelling mistakes and added nowrap class to date related columns
* Modified _init.ubuntu_ script
* Minor code comments and cleanup

***

# Version 493 (2/25/2012)

* Added the ability to use HTTP or HTTPS for SB
  * Add error catching when moving from http to http**s** for SB
* Add support for SD.x264 format
* Added metadata provider **Synology**
* Re-factored WDTV metadata provider, will now create `episode.metathumb` & `episode.xml`
* Added search provider **BTN**
* Modified the autocomplete javascript code to have a bit more intelligence
  * Filter out search results that start with the searched term
  * Highlight the matching term in the results
  * Modified backend logic to ignore invalid paths
  * Ran code through jslint and fixed numerous mistakes
* Fixed XBMC notifier so that the Plex notifier is not called accidentally
* Fixed **Newzbin** logic that caused `Error parsing date from Newzbin RSS feed`
* Added maxage argument to **NZBMatrix** searches (uses the SB config usenet retention value)
* Fixed intermittent Prowl SSL errors
* Modified _init.ubuntu_ script
* Fixed recent CSS change to h1/title #309

***
