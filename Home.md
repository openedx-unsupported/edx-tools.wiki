This wiki contains a centralized listing of shared tools for working with the edX platform, hosted both in this repository ([edx/edx-tools](https://github.com/edx/edx-tools)) and in other public repositories. 

If you would like to share a tool or script you have created, just add it inline below! 
(Click the Edit button at the top right of this page to modify contents, or email olga@edx.org if questions arise.)

### List of Tools for Working with the edX Platform

Tools are divided into three categories, based on how ready they are for public consumption, how well they are documented, and how much setup they may require for a new user. 
- GREEN (easy to use) -- plug-and-play. Well documented and tested.
- YELLOW (medium difficulty of use) -- requires some technical skills to set up. Some documentation and testing.
- RED (advanced) -- requires advanced technical skills or domain knowledge to use. Not much documentation or not fully tested; use at your own risk.


----

#### GREEN -- Plug-and-Play
<table style="width: 100%">
  <tr style="background-color: green; color: green">
    <th>Name of Tool</th><th>Link</th><th>Repository</th><th>Description</th><th>Author</th><th>Date Contributed</th>
  </tr>
  <tr>
    <td>Dump Databases</td>
    <td><a href="https://github.com/sefk/dump-dbs">dump-dbs</a></td>
    <td>sefk/dump-dbs</td>
    <td>Nightly database dumps of production databases. Nicely driven by a YML configuration file to control things like dump type (mysql or mongo), compression, sanitizing via sed commands. Intended to be run from a nightly cron job, see the <a href="https://github.com/sefk/dump-dbs/blob/master/README.md">README</a></td>
    <td><i>Sef Kloninger</i></td>
    <td><i>27-October-2013</i></td>
  </tr>
  <tr>
    <td>RuQL, a Ruby-embedded question language</td>
    <td><a href="https://rubygems.org/gems/ruql">ruql</a> on RubyGems
    <td><a href="https://github.com/saasbook/ruql">armandofox/ruql</a></td>
    <td>Simple DSL embedded in Ruby for creating multiple-choice and other short-answer questions.  The questions can be rendered to "EdXML", HTML 5, JSON (eg for use with <a href="https://github.com/dose78/moocRP">MOOCrp</a>), <a href="home.gna.org/auto-qcm/‎">AutoQCM</a> (for generating machine-scorable Scantron-style exam sheets), and more.  Requires Ruby >=1.8.6 and Rubygems.</td>
    <td>Armando Fox</td>
    <td>13-January-2014</td>
  </tr>
  <tr>
    <td>Presentation to edXML</td>
    <td><a href="https://github.com/edx/pres2edxml">https://github.com/edx/pres2edxml</a></td>
    <td>Repository or hosting site</td>
    <td>Converts a PDF of a presentation to a sequential in edXML for import into Studio or similar. </td>
    <td>http://mitros.org/p</td>
    <td>26 Feb 2014</td>
  </tr>
  <tr>
    <td><i>...</i></td>
    <td><i>...</i></td>
    <td><i>...</i></td>
    <td><i>...</i></td>
    <td><i>...</i></td>
    <td><i>...</i></td>
  </tr>
  <tr>
    <td><i>Name of script</i></td>
    <td><i><a href="http://reposito.ry/path/to/script.py">script.py</a></i></td>
    <td><i>Repository or hosting site</i></td>
    <td><i>Short description of script</i> </td>
    <td><i>Author's name and/or website</i></td>
    <td><i>Date script was contributed or last updated</i> </td>
  </tr>
</table>


----

#### YELLOW -- Some Setup Required

<table style="width: 100%">
  <tr style="background-color: green; color: green">
    <th>Name of Tool</th><th>Link</th><th>Repository</th><th>Description</th><th>Author</th><th>Date Contributed</th>
  </tr>
  <tr>
    <td>Course Parser - course.py</td>
    <td><a href="https://github.com/edx/edx-tools/blob/master/analytics/course_events/course.py">course.py</a> </td>
    <td>edx/edx-tools</td>
    <td>A tool for interpreting course data from MongoDB </td>
    <td>David Glance (<a href="https://github.com/dglance">dglance</a>)</td>
    <td>Aug 02, 2013</td>
  </tr>
  <tr>
    <td>Branch Drift - drift.py</td>
    <td><a href="https://github.com/edx/edx-tools/blob/master/branch-drift/drift.py">drift.py</a></td>
    <td>edx/edx-tools</td>
    <td>Within a repo, measure how different two branches are.</td>
    <td>Sef Kloninger</td>
    <td>11-July-2013</td>
  </tr>
  <tr>
    <td>Transcoding helper utilities</td>
    <td><a href="https://github.com/edx/edx-tools/tree/master/transcoding">transcoding</a></td>
    <td>edx/edx-tools</td>
    <td>Some simple tools to help drive Amazon's elastic transcoder to get video assets in the right format.  Mostly just thin wrappers around boto.
<ul>
<li><strong>listbucket.py</strong> - dump bucket contents</li>
<li><strong>start-transcodes.py</strong> - given a set of videos, kick off a slew of transcoding jobs with the same settings</li>
<li><strong>set-s3-metadata.py</strong> - to download correctly you need to set the content disposition for videos, otherwise they will be played in-browser.  Given a set of videos, set the disposition for all</li>
</ul>
Unfortunately these have a lot of hardcoding in them, to use you'll need to edit the source.</td>
    <td>Sef Kloninger</td>
    <td>8-June-2013</td>
  </tr>
  <tr>
    <td>clean_cs_users.py</td>
    <td><a href="https://github.com/edx/edx-tools/blob/master/forums/clean_cs_users.py">clean_cs_users.py</a></td>
    <td>edx/edx-tools</td>
    <td>Administrative utility to remove invalid / unreachable user data from the comments service MongoDB instance</td>
    <td>Jim Abramson</td>
    <td>March 21 2014</td>
  </tr>
  <tr>
    <td>edx_data_scripts</td>
    <td><a href="https://github.com/dcoetzee/edx_data_scripts">edx_data_scripts</a></td>
    <td>dcoetzee/edx_data_scripts</td>
    <td>Scripts to anonymize and import edX data dumps into MySQL/mongodb</td>
    <td>Derrick Coetzee</td>
    <td>April 2013</td>
  </tr>
  <tr>
    <td>MongoDB conversion scripts</td>
    <td><a href="https://github.com/McGillX/mongo-conversion">McGillX/mongo-conversion</a></td>
    <td>McGillX</td>
    <td>Python Scripts to convert all edX data packages into MongoDB for analysis (still in progress)</td>
    <td>McGillX, added by <a href=
"https://github.com/petevungoc">Pete Vungoc</a></td>
    <td>July 2014</td>
  </tr>
  <tr>
    <td><i>...</i></td>
    <td><i>...</i></td>
    <td><i>...</i></td>
    <td><i>...</i></td>
    <td><i>...</i></td>
    <td><i>...</i></td>
  </tr>
  <tr>
    <td><i>Name of script</i></td>
    <td><i><a href="http://reposito.ry/path/to/script.py">script.py</a></i></td>
    <td><i>Repository or hosting site</i></td>
    <td><i>Short description of script</i> </td>
    <td><i>Author's name and/or website</i></td>
    <td><i>Date script was contributed or last updated</i> </td>
  </tr>
</table>


----


#### RED -- Advanced

<table style="width: 100%">
  <tr>
    <th>Name of Tool</th><th>Link</th><th>Repository</th><th>Description</th><th>Author</th><th>Date Contributed</th>
  </tr>
  <tr>
    <td>Parse and Store edX Tracking Logs as MoocDB</td>
    <td><a href="https://github.com/paepcke/json_to_relation">json_to_relation</a></td>
    <td>paepche/json_to_relation</td>
    <td>Set of python scripts to load edX tracking logs into a mysql database using the MOOCdb schema.  Currently under active development so likely to change.</td>
    <td>Andreas Paepcke</td>
    <td></td>
  </tr>
  <tr>
    <td>edx-bundle</td>
    <td><a href="http://github.com/saasbook/edx-bundle">edx-bundle</a></td>
    <td><a href="http://github.com/saasbook/edx-bundle">edx-bundle</a></td>
    <td>Modify an edX course so videos can be streamed from local storage (vs. the Internet)</td>
    <td><a href="http://github.com/armandofox">Armando Fox</a></td>
    <td>May 20, 2014</td>
  </tr>
  <tr>
    <td><i>...</i></td>
    <td><i>...</i></td>
    <td><i>...</i></td>
    <td><i>...</i></td>
    <td><i>...</i></td>
    <td><i>...</i></td>
  </tr>
  <tr>
    <td><i>Name of script</i></td>
    <td><i><a href="http://reposito.ry/path/to/script.py">script.py</a></i></td>
    <td><i>Repository or hosting site</i></td>
    <td><i>Short description of script</i> </td>
    <td><i>Author's name and/or website</i></td>
    <td><i>Date script was contributed or last updated</i> </td>
  </tr>
</table>


----

### Contributions

These wiki pages are public, and we welcome contributions from the broader community. 

If you have created a tool that you would like to share, please feel free to publish it here. For more information, see [[How to Contribute]].


----

### See Also
* description of the edx/edx-tools repository in [[How to Contribute]]
* edx-code mailing list: https://groups.google.com/forum/#!forum/edx-code
* openedx-analytics discussion forum: https://groups.google.com/forum/#!forum/openedx-analytics
* openedx-studio mailing list: https://groups.google.com/forum/#!forum/openedx-studio