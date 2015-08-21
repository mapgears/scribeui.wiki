# GSoC 2015

ScribeUI is back for another Google Summer of Code! My objectives for this summer are to improve the error detection of ScribeUI, add an import/export workspace feature, add automatic classes based on data and fix bugs. To see my application, [click here.](http://www.google-melange.com/gsoc/proposal/public/google/gsoc2015/samuellapointe/5629499534213120)

## Detailed Timeline

1 - Improve the error detection of ScribeUI

Weeks 1 - 4:

* Start with bugfixing on ScribeUI to get used to the codebase
* Allow scribe.py to take in parameter a line from the error output of Mapserver and output the line and zoom-level where the error is located in the Scribe files
* Display the location of the errors in the editor
* Test and solve any issues that arise
* Public alpha release #1

2 - Import and export workspaces

Weeks 5 - 8:

* Export a workspace
  * Output the Scribe files using the existing folder organisation
  * Output an header file containing the remaining workspace data
  * Compact all of the above into a zip file
* Import a workspace
  * Open the zip file
  * Read the header to prepare the importation of the Scribe files
  * Read and import the Scribe files into their appropriate file structure
* Test the feature thoroughly, fix any issues
* Public alpha release #2

3 - Classify the data

Assuming there is no lingering problems, there should be about a month left before the summer of code is over.

Weeks 9 - 12

* Create a set of empty classes based on a column of data and a user-defined scale
* Add the possibility to automaticly create color scales (like in http://colorbrewer2.org/)
* Final debugging
* Public alpha release #3
* Create documentation for the new features
* Announce and release the update (ScribeUI 1.3)

If there is time left, add some features proposed by the users such as:

* Mini-template shortcuts

## Links to the weekly reports

Week 1: http://blog.scribeui.org/gsoc2015/week1/index.html

Week 2: http://blog.scribeui.org/gsoc2015/week2/index.html

Week 3: http://blog.scribeui.org/gsoc2015/week3/index.html

Week 4: http://blog.scribeui.org/gsoc2015/week4/index.html

Week 5: http://blog.scribeui.org/gsoc2015/week5/index.html

Week 6: http://blog.scribeui.org/gsoc2015/week6/index.html

Week 7: http://blog.scribeui.org/gsoc2015/week7/index.html

Week 8: http://blog.scribeui.org/gsoc2015/week8/index.html

Week 9: http://blog.scribeui.org/gsoc2015/week9/index.html

Week 10: http://blog.scribeui.org/gsoc2015/week10/index.html

Week 11: http://blog.scribeui.org/gsoc2015/week11/index.html

Week 12: http://blog.scribeui.org/gsoc2015/week12/index.html

Week 13: http://blog.scribeui.org/gsoc2015/week13/index.html

## Additional links

[Scribe Blog](http://mapgears.github.io/scribe-blog/)

[ScribeUI.org](ScribeUI.org)