Cadasta is participating in Outreachy. For more information about our participation [look here](https://github.com/Cadasta/cadasta-project-ideas/wiki/Outreachy). This page is for brainstorming and discussion of potential internship projects. Projects should be something an individual could do with 12 weeks of full-time work. As part of the application process applicants are also asked to make a first contribution, so please include what a potential initial task is. Ideally this is a task multiple people could do independently, since we are likely to have more than one applicant per project. 

# GUI For Creating XLSForms within Cadasta

Possible mentor: Brian

## Skills Needed
* JavaScript
* Python/Django

## First Task
Find a bug and attempt to fix it. You can find possible bugs [here](https://github.com/Cadasta/cadasta-platform/issues) or you can look for them yourself. 

## Project Description
Cadasta uses the [XLSForm](http://xlsform.org/) standard to both define the data schema of a project and to create forms for data entry. The XLSForm standard can be a bit complicated for some people to use so we'd like to provide a GUI within Cadasta to make that easier. There is [existing software](https://opendatakit.org/use/xlsform/) that already provides GUI to do this you might look at for inspiration. 

## User Stories
* As a user I want to be able to view an XLSForm through a web GUI
* As a user I want to be able to create a new XLSForm through a web GUI
* As a user I want to be able to modify an existing XLSForm through a web GUI
* As a user I want to be able to delete existing fields from the XLSForm
* As a user I want to be able to add new fields to an existing XLSForm
* As a user I want to be able to add new drop down options for select types
* As a user I want to be able to remove drop down options for existing select types

## Requirements

### Existing Form
1. User uploads form
2. System parsing form
3. If required attributes are missing system states "The required attributes for a Cadasta Project are missing, would you like to add them now?"
4. User is then shown the form in the browser
5. User may then add and remove attributes
6. If user tries to remove a required attribute an error is shown ("That attribute is required for a Cadasta Project")

### Starting with a [Basic Cadasta](https://docs.google.com/spreadsheets/d/1gB7lcz4Dr6aqdW_Oesuum2pbI8lzs6EYTLpVZGQMhcQ/edit#gid=2006567796) Form
1. User select they would like to start with the basic form
2. User is shown basic form
3. User may then add attributes
4. If user tries to remove a required attribute an error is shown ("That attribute is required for a Cadasta Project")

## Ancillary Information
The required attributes for a Cadasta project are:

* party_type
* party_name
* location_geometry
* location_type
* tenure_type

# Improve Overall Cadasta Cartography

Possible mentors: Oliver, Chandra

## Skills Needed

* Design skills
* A web map design technology such as CartoCSS


## First Task
Create a user account, organization and project on Cadasta's [demo system](https://demo.cadasta.org). Create a custom questionnaire for your project (documentation to assist is [here](http://docs.cadasta.org/en/08-XLSForms.html)). Once your questionnaire is created enter some data through the website or using ODK. After you have some data design a custom tileset to compliment data you are collecting in your project. You can use any software you would like to design the custom tileset. 

## Project Description
Cadasta provides maps in much of our platform. There is much improvement that can be made in the cartography of our maps. This internship will focus on improving that cartography. Two majors places to start are:

Cadasta currently uses the default OpenStreetMap tiles for our basemap. In the future we'd like to use a custom basemap that compliments the type of features our users are mapping and the regions where we are working. There are examples of other [tile sets](http://wiki.openstreetmap.org/wiki/Tile_servers) using OpenStreetMap data that do this for other uses, such as OpenCycleMap and the HOT Style (which is humanitarian focused). Cadasta needs a design that works well in two conditions that we focus on, urban slums and rural areas with small hold farmers. Though these two areas are very different it should be possible to make an appealing base map for both. 

The Cadasta vector data users are creating. Currently we overlay vector information on top of basemaps. The vector information are typically boundaries or points of interest drawn by users. At the moment the data all looks the same no matter what type of feature is being mapped. We would like to improve how this looks and compliment the overall look and feel of the Cadasta platform. A base cartography for location types should be designed as part of the internship for the Cadasta platform. 

# Create PDFs for Printing from Project Schema

Possible mentor: Oliver, Eugene

## Skills Needed

* Python/Django

## First Task
Find a bug and attempt to fix it. You can find possible bugs [here](https://github.com/Cadasta/cadasta-platform/issues) or you can look for them yourself. 

If fixing the bug went well try the following: Create a user account, organization and project on Cadasta's [demo system](https://demo.cadasta.org). Create a custom questionnaire for your project (documentation to assist is [here](http://docs.cadasta.org/en/08-XLSForms.html)). Once you've created you project design a form to print in HTML.  

## Project Description
Cadasta uses the [XLSForm standard](http://xlsform.org/) to create custom data schemas for projects in our platform. Currently there is no way to print the XLSForms from the Cadasta platform if a user wants to do paper based data collection. This proposed Outreachy project is to add the functionality to create custom printed forms within Cadasta's platform. The idea will be to generate an HTML representation of the form and turn it into a PDF using an existing library. There may be some existing software to do this conversion, so initial research is needed first. 

## User Stories
* As a user I want to be able to download my XLSForm as a PDF
* As a user I want to be able to add instructions to my PDF Form
* As a user I want to be able to upload my logo to my PDF Form
* As a user I want to be able to add a title to my PDF Form
* As a user I want to be able to modify the paper size of my PDF Form
* As a user I want to be able to modify the layout of my PDF Form

## Requirements

### Creating XLSForm
1. User selects "Create XLSForm for Download"
2. Page offers user upload dialogue to upload their logo, text box to enter instructions and text box to enter title. Basic markdown formatting is allowed for the instructions text box
3. User clicks next
4. User is presented with draft of form for download
5. User can move fields to create better workflow for data collection
6. User clicks finish
7. User is presented PDF file to download

## Ancillary Information
The form design where fields are moved should be left for last. The other aspects of the feature are more important. 

# Improve Automated Testing for Cadasta Platform

Possible Mentor: Kate

## Skills Needed

* Knowledge of a programming language
* Basic familiarity with software testing
* Selenium

## First Task

Find a bug and create a [Selenium Test](http://www.seleniumhq.org/) that detects that bug. Extra points if you can point out in Cadasta's code where the bug is occurring. Bonus, bonus points if you fix the bug. 

If that was pretty easy design a Selenium test to completely test one feature of Cadasta's platform. Run your test [here](https://platform-staging-api.cadasta.org), don't worry about messing things up since it is Cadasta's testing site. 

## Project Description
Cadasta currently performs Unit Tests and Functional Tests as part of our development process. Every release we also perform manual testing. We'd like to improve our test coverage by creating test scripts to run against our staging/demo/production servers to confirm that everything is working properly. We've begun creating an inventory of [Manual Test Cases](https://docs.google.com/spreadsheets/d/1JmKVAmdQgjdzg8YhrSDtfBtWckkv7aq4-ZIZCmwbbwU/edit#gid=0) which is incomplete but we plan to eventually automate. This internship will be involved in improving Manual Test Case coverage and converting those test cases to automated tests.  


