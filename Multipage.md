Sooner or later you will start making multi-page sites, there are many pitfalls, but I tried to simplify the process.

Before creating many pages, i recommend:
* Separate your style and script files for general and specific pages.
* Work with fileInclude to quickly change include files.
This is done like this:
  * On a connection page:
  <pre>
  @@include ('_YOURFILE.htm', {
  'scriptGeneral': true,
  'styleTwo': false,
  })
  </pre>

  **Note. Values ​​must be placed on every page, except for pages like _page.htm.**

  * On a _YOURFILE.htm:
  <pre>
  @@if (scriptGeneral) {
  Markdown won't let me put a link here ¯\_(ツ)_/¯
  }
  @@if (styleTwo) {
    Markdown won't let me put a link here ¯\_(ツ)_/¯
  }
  </pre>

Thus, by changing the true and false values, you can quickly change the include files for the pages.