This wiki contains a centralized listing of shared tools for working with the edX platform, hosted both in this repository ([edx/edx-tools](https://github.com/edx/edx-tools)) and in other public repositories. 


### List of Tools for Working with the edX Platform

Tools are divided into three categories, based on how ready they are for public consumption, how well they are documented, and how much setup they may require for a new user. 
- GREEN (easy to use) -- plug-and-play. Well documented and tested.
- YELLOW (medium difficulty of use) -- requires some technical skills to set up. Some documentation and testing.
- RED (advanced) -- requires advanced technical skills or domain knowledge to use. Not much documentation or not fully tested; use at your own risk.


----

#### GREEN -- Plug-and-Play

1. **Dump Databases** - https://github.com/sefk/dump-dbs
 * Description:  Nightly database dumps of production databases. Nicely driven by a YML configuration file to control things like dump type (mysql or mongo), compression, sanitizing via sed commands. Intended to be run from a nightly cron job, see the <a href="https://github.com/sefk/dump-dbs/blob/master/README.md">README</a>
 * Link: <a href="https://github.com/sefk/dump-dbs">dump-dbs</a>
 * Repository:  sefk/dump-dbs
 * Author:  Sef Kloninger
 * Date Contributed:  27-October-2013
 

2. **RuQL, a Ruby-embedded question language** - https://rubygems.org/gems/ruql
 * Description: Simple DSL embedded in Ruby for creating multiple-choice and other short-answer questions.  The questions can be rendered to "EdXML", HTML 5, JSON (eg for use with <a href="https://github.com/dose78/moocRP">MOOCrp</a>), <a href="home.gna.org/auto-qcm/‎">AutoQCM</a> (for generating machine-scorable Scantron-style exam sheets), and more.  Requires Ruby >=1.8.6 and Rubygems.
 * Link: <a href="https://rubygems.org/gems/ruql">ruql</a> on RubyGems
 * Repository: <a href="https://github.com/saasbook/ruql">armandofox/ruql</a>
 * Author: Armando Fox
 * Date Contributed: 13-January-2014



3. **Presentation to edXML** - https://github.com/edx/pres2edxml
 * Description: Converts a PDF of a presentation to a sequential in edXML for import into Studio or similar.
 * Link: <a href="https://github.com/edx/pres2edxml">https://github.com/edx/pres2edxml</a>
 * Repository: edX
 * Author: http://mitros.org/p
 * Date Contributed:  26 Feb 2014

3. **Clean Studio XML** - https://github.com/pmitros/edxml-tools/blob/master/clean_studio_xml.py
 * Description: Converts ugly Studio edXML/OLX to pretty edXML/OLX. New XML imports just fine, but replaces Studio hashes with nice names, pretty-prints JSON, and merges many little XML files into a more manageable number of files. Note that url_names should *not* be changed mid-run (everything else it does is okay). 
 * Link: <a href="https://github.com/pmitros/edxml-tools/blob/master/clean_studio_xml.py">https://github.com/pmitros/edxml-tools/blob/master/clean_studio_xml.py</a>
 * Repository: pmitros
 * Author: http://mitros.org/p
 * Date Contributed:  10 Oct 2014

3. **Make course RSS** - https://github.com/pmitros/edxml-tools/blob/master/make_course_rss.py
 * Description: Generate an RSS podcast for the videos from an edX course. Use from mobile apps! Submit to iTunes and hundreds of other aggregators! Get SEO! See http://podcasts.edx.org/ecfs312x/ for an example.  
 * Link: <a href="https://github.com/pmitros/edxml-tools/blob/master/make_course_rss.py">https://github.com/pmitros/edxml-tools/blob/master/make_course_rss.py</a>
 * Repository: pmitros
 * Author: http://mitros.org/p
 * Date Contributed:  10 Oct 2014

4. **Course Content Reader** - https://github.com/zhenzhai/edX_CourseContentReader
 * Description: Generate a detail README.md file to describe the course content exported from edX.
 * Link: <a href="https://github.com/zhenzhai/edX_CourseContentReader/blob/master/makeDoc.py">makeDoc.py</a>
 * Repository: <a href="https://github.com/zhenzhai">zhenzhai</a>
 * Author: Zhen Zhai
 * Date Contributed: Sep 7, 2017

10. **Test Result Summarizer**
 * Description: <i>Summarizes the results of an edx-platform Jenkins test run.</i>
 * Link: <a href="https://github.com/edx/edx-tools/blob/master/test-reports/summarize_test_results.py">summarize_test_results.py</a>
 * Repository: <a href="https://github.com/edx/edx-tools">edx-tools</a>
 * Author: <i>@doctoryes</i>
 * Date Contributed: <i>Oct 3, 2017</i>

10. **<i>Name of Tool</i>** - http://reposito.ry/path/to/script.py
 * Description: <i>Short description of script</i>
 * Link: <a href="http://reposito.ry/path/to/script.py">script.py</a>
 * Repository: <i>Repository or hosting site</i>
 * Author: <i>Author's name, github handle, and/or website</i>
 * Date Contributed: <i>Date script was contributed or last updated</i>


----

#### YELLOW -- Some Setup Required

1. **Course Parser - course.py** - https://github.com/edx/edx-tools/blob/master/analytics/course_events/course.py
 * Description: A tool for interpreting course data from MongoDB
 * Link: <a href="https://github.com/edx/edx-tools/blob/master/analytics/course_events/course.py">course.py</a>
 * Repository: edx/edx-tools
 * Author: David Glance (<a href="https://github.com/dglance">dglance</a>)
 * Date Contributed: Aug 02, 2013

2. **Branch Drift - drift.py** - https://github.com/edx/edx-tools/blob/master/branch-drift/drift.py
 * Description: Within a repo, measure how different two branches are.
 * Link: <a href="https://github.com/edx/edx-tools/blob/master/branch-drift/drift.py">drift.py</a>
 * Repository: edx/edx-tools
 * Author: Sef Kloninger
 * Date Contributed: 11-July-2013

3. **Transcoding helper utilities** - https://github.com/edx/edx-tools/tree/master/transcoding
 * Description: Some simple tools to help drive Amazon's elastic transcoder to get video assets in the right format.  Mostly just thin wrappers around boto.
<ul>
<li><strong>listbucket.py</strong> - dump bucket contents</li>
<li><strong>start-transcodes.py</strong> - given a set of videos, kick off a slew of transcoding jobs with the same settings</li>
<li><strong>set-s3-metadata.py</strong> - to download correctly you need to set the content disposition for videos, otherwise they will be played in-browser.  Given a set of videos, set the disposition for all</li>
</ul>
Unfortunately these have a lot of hardcoding in them, to use you'll need to edit the source.
 * Link: <a href="https://github.com/edx/edx-tools/tree/master/transcoding">transcoding</a>
 * Repository: edx/edx-tools
 * Author: Sef Kloninger
 * Date Contributed: 8-June-2013

4. **clean_cs_users.py** - https://github.com/edx/edx-tools/blob/master/forums/clean_cs_users.py
 * Description: Administrative utility to remove invalid / unreachable user data from the comments service MongoDB instance
 * Link: <a href="https://github.com/edx/edx-tools/blob/master/forums/clean_cs_users.py">clean_cs_users.py</a>
 * Repository: edx/edx-tools
 * Author: Jim Abramson
 * Date Contributed: March 21, 2014

5. **edx_data_scripts** - https://github.com/dcoetzee/edx_data_scripts
 * Description: Scripts to anonymize and import edX data dumps into MySQL/mongodb
 * Link: <a href="https://github.com/dcoetzee/edx_data_scripts">edx_data_scripts</a>
 * Repository: dcoetzee/edx_data_scripts
 * Author: Derrick Coetzee
 * Date Contributed: April 2013

6. **MongoDB conversion scripts** - https://github.com/McGillX/edx-data-research
 * Description: Python Scripts to load all edX data packages into MongoDB for analysis
 * Link: <a href="https://github.com/McGillX/edx-data-research/tree/master/parsing">McGillX/edx-data-research/parsing</a>
 * Repository: McGillX
 * Authors: McGillX, added by <a href=
"https://github.com/petevungoc">Pete Vungoc</a>, <a href=
"https://github.com/ueg1990">Usman Ehtesham Gul</a> 
 * Date Contributed: October 8, 2014

7. **Course Export Broken Link Checker** - https://github.com/McGillX/utilities/blob/master/scripts/broken_link_detector.py
 * Description: A script to check for dead hyperlinks and images within your course. Extract your *.tar.gz file and run the script specifying the path to your extracted folder. 
 * Link: <a href="https://github.com/McGillX/utilities/blob/master/scripts/broken_link_detector.py">McGillX/broken_link_detector.py</a>
 * Repository: McGillX
 * Author: McGillX, added by <a href=
"https://github.com/petevungoc">Pete Vungoc</a>
 * Date Contributed: August 27, 2014

8. **Zeemaps Image Downloader** - https://github.com/McGillX/utilities/blob/master/scripts/zeemaps_downloader.py
 * Description: Download all the images submitted by your students in a map on Zeemaps. Uses the *.csv file generated from Zeemaps to download all images on your computer.
 * Link: <a href="https://github.com/McGillX/utilities/blob/master/scripts/zeemaps_downloader.py">McGillX/zeemaps_downloader.py</a>
 * Repository: McGillX
 * Author: McGillX, added by <a href=
"https://github.com/petevungoc">Pete Vungoc</a>
 * Date Contributed: August 27, 2014

9. **Reporting Scripts**- https://github.com/McGillX/edx-data-research
 * Description: Python Scripts for data analysis on MongoDB data and generating CSV reports
 * Link: <a href="https://github.com/McGillX/edx-data-research/tree/master/reporting_scripts">McGillX/edx-data-research/reporting_scripts</a>
 * Repository: McGillX
 * Authors: McGillX, added by <a href=
"https://github.com/ueg1990">Usman Ehtesham Gul</a> 
 * Date Contributed: October 8, 2014

10. **OpenEdX Course Test** - <https://github.com/mitodl/openedx-course-test>
 * Description: Builds a docker image of a minimal edx-platform install
capable of doing several
[Open Learning XML (OLX)](http://engineering.edx.org/2014/10/open-learning-xml-olx-format/)
(a.k.a. [Open edX course exports](https://code.edx.org)) content checks and validations
 * Link: [mitodl/openedx-course-test](https://github.com/mitodl/openedx-course-test)
 * Repository: mitodl/openedx-course-test
 * Author: [Carson Gee](http://carsongee.com), Engineer, MIT ODL Engineering. Added by Ben Weeks
 * Date Contributed: February 12, 2015

11. **moocRP: Learning Analytics Platform** - https://github.com/kk415kk/moocRP
 * Description: A Learning Analytics Platform from UC Berkeley, hosted from the Computational Approaches to Human Learning (CAHL) Research (<a href="https://github.com/cahlr">cahlr</a>) page.
 * Link: <a href="https://github.com/kk415kk/moocRP">moocRP</a>
 * Repository: moocRP
 * Author: Kevin Kao and Zachary Pardos
 * Date Contributed: August 6, 2015

12. **MOOCczar: A modular system for managing MOOC research data** - https://github.com/UQ-UQx/MOOCczar
 * Description: MOOCczar: A Data Analytics Platform from the University of Queensland for managing MOOC research data. Includes documentation and a Course Report Generator.
 * Link: <a href="https://github.com/UQ-UQx/MOOCczar">MOOCczar</a>
 * Repository: https://github.com/UQ-UQx
 * Author: John Zornig and Aneesha Bakharia
 * Date Contributed: April 23, 2016

13. **ANALYSE: A learning analytics tool** - https://github.com/analyseuc3m/ANALYSE-v1
 * Description: A learning analytics tool from Universidad Carlos III de Madrid for extending the functionality of Open edX with 12 new visualizations, with different statistics and visualizations high level.
 * Link: <a href="https://github.com/analyseuc3m/ANALYSE-v1">ANALYSE</a>
 * Repository: https://github.com/analyseuc3m/
 * Author: https://github.com/analyseuc3m/ANALYSE-v1#developed-by
 * Date Contributed: April 25, 2016

13. **Data upload to a relational db**-https://github.com/McGillX/C_sharp-code 
 * Description: C# app to read the tracking logs (and the mongo discussion logs), parse the relevant lines, and upload to a relational db (mysql). 
 * Link: <a href="mcgillx-research-documentation.readthedocs.io/en/latest/rstfiles/edx_relational_db_migration.html">Documentation</a>
 * Repository: McGillX
 * Authors: McGillX, added by <a href="https://github.com/mel374">Melanie Lyman-Abramovitch</a> 
 * Date Contributed: January 12, 2017

14. **<i>Name of Tool</i>** - http://reposito.ry/path/to/script.py
 * Description: <i>Short description of script</i>
 * Link: <a href="http://reposito.ry/path/to/script.py">script.py</a>
 * Repository: <i>Repository or hosting site</i>
 * Author: <i>Author's name, github handle, and/or website</i>
 * Date Contributed: <i>Date script was contributed or last updated</i>
----

#### RED -- Advanced


1. **Parse and Store edX Tracking Logs as MoocDB** - https://github.com/paepcke/json_to_relation
 * Description: Set of python scripts to load edX tracking logs into a mysql database using the MOOCdb schema.  Currently under active development so likely to change.
 * Link: <a href="https://github.com/paepcke/json_to_relation">json_to_relation</a>
 * Repository: paepche/json_to_relation
 * Author: Andreas Paepcke
 * Date Contributed: ...

2. **edx-bundle** - http://github.com/saasbook/edx-bundle
 * Description: Modify an edX course so videos can be streamed from local storage (vs. the Internet)
 * Link: <a href="http://github.com/saasbook/edx-bundle">edx-bundle</a>
 * Repository: sassbook/edx-bundle
 * Author: <a href="http://github.com/armandofox">Armando Fox</a>
 * Date Contributed: May 20, 2014

3. **Copy and add your tool (RED) here** - http://reposito.ry/path/to/script.py
 * Description: ...
 * Link: <a href="http://reposito.ry/path/to/script.py">script.py</a>
 * Repository: ...
 * Author: ...
 * Date Contributed: ...

10. **<i>Name of Tool</i>** - http://reposito.ry/path/to/script.py
 * Description: <i>Short description of script</i>
 * Link: <a href="http://reposito.ry/path/to/script.py">script.py</a>
 * Repository: <i>Repository or hosting site</i>
 * Author: <i>Author's name, github handle, and/or website</i>
 * Date Contributed: <i>Date script was contributed or last updated</i>





----

### Contributions

These wiki pages are public, and we welcome contributions from the broader community. 

If you have created a tool that you would like to share, please feel free to publish it here.
For more information, see [[How to Contribute]].

You can share tools hosted in external repositories just by editing this page and adding it to the appropriate section (GREEN/YELLOW/RED). 

If you have any questions, please contact <a href="https://github.com/stroilova">Olga Stroilova</a>.


----

### See Also
* description of the edx/edx-tools repository in [[How to Contribute]]
* edx-code mailing list: https://groups.google.com/forum/#!forum/edx-code
* openedx-analytics discussion forum: https://groups.google.com/forum/#!forum/openedx-analytics
