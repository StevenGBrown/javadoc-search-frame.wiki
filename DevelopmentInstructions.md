# How to Build #

Install:
  * Mercurial (http://mercurial.selenic.com/)
  * Python (http://www.python.org/)
  * Closure Linter (https://developers.google.com/closure/utilities/)

Use Mercurial to create a clone of the repository on your hard drive:
> `hg clone https://code.google.com/p/javadoc-search-frame/`

To build on Linux:
> `python build.py`

To build on Windows, specify the path to Closure Linter:
> `python build.py --linter=<DIR>`

# How to Run #

After building:
  * The `target/greasemonkey` directory will contain the Greasemonkey user script. Open this script in Mozilla Firefox to install it.
  * The `target/googlechrome` directory will contain a ZIP file which can be loaded into Google Chrome. Open the `Tools -> Extensions` page and turn on `Developer Mode`.

# How to Test #

Open `test/test.html` in an internet browser to run the unit tests. The unit tests can be run without building.

When testing manually, see [Features](Features.md) for a list of test cases.

# How to Release #

(These instructions are for my benefit. Only I can upload these files.)

  * Update the version number in the `version.txt` file.
  * Run the build (see How to Build).
  * Perform a final test (see How to Test).
  * Use Mercurial to tag the release changeset. Push the tag.
  * Upload the Greasemonkey user script to Greasy Fork.
  * Upload the Google Chrome extension to the developer dashboard.
  * Update the [Releases](Releases.md) wiki page.