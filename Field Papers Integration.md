Field Papers is an existing web platform that allows users to print maps, mark those maps, take a picture and then upload those maps to be automatically georeferenced. 

# Detailed Description
Field Papers allows users to create atlases. Atlases are a collection of maps for printing. Once a user has printed their map they can then collect data by writing directly on the map. Once finished writing on the map the user can take a picture and then upload the map to the Field Papers application for processing. The Field Papers application then processes the map and automatically georeferences it. 

Cadasta is interested in Field Papers because paper maps are already frequently used in mapping of community boundaries and individual property. Currently if those maps are to be georeferenced that would need to occur manually. Field Papers provides and easy way to do that.

# User Stories
- As a user I want to be able to print atlas of various sizes (what Field Papers currently supports: letter, A3, A4)
- As a user I want to be able to create an atlas automatically of my entire project area
- As a user I want to be able to create an atlas of a specific area I select from a map
- As a user I want to be able to print maps with 1/2 the page blank to take notes
- As a user after writing on my map I want to be able to take a picture of my map and upload it
- As a user after uploading my map I want to be able to use it as a background layer within my project to to digitize
- As a user I want to be able to upload the same map multiple times and have each one be saved as a separate resource
- As a user I want to be able to print atlases with different basemaps including custom ones
- As a user I want to be able to select my map orientation to choose between landscape and portrait
- As a user I want to be able to associate my map with the entire project or with a specific location


# Requirements
*A "Collect" area should be created for the user to interact with the atlas creation process (note: use of collect was intentional to avoid use of survey and causing confusion w/licensed surveyor type surveys*

## Atlas Creation Process

1. User clicks on "Collect" tab from within a project
2. User then selects "Make an Atlas" and is brought to a Atlas design map page where they can design their atlas.
3. From within the Atlas design map page the user can select: paper size of their atlas maps, landscape or portrait orientation, define the area of their atlas
4. By default the atlas covers the project extent of the atlas the user can then move the atlas and change the over all size of the atlas to cover more or less then the project extent. 
5. By default OpenStreetMap is used as the atlas basemap. The user can select to use Digital Globe Imagery or a custom basemap from the project
6. Once the user is happy with the atlas they click "make" and the atlas is created. This process should be asynchronous and allow the user to come back to their atlas to print it later. 
7. After the atlas is created the user prints it and goes an annotates the atlas maps within the atlas.

## Atlas Upload Process
1. User takes a picture of a atlas map within their atlas with their smart phone
2. User then uploads the picture as a resource to the relevant project, location, relationship or party. The user selects that the file is a "Field Papers" type and gives the file a name, description (the geographic extent is automatically determined) 
3. The Cadasta platform then georeferences the map and stores the georeferenced file as a geotiff and tiles are created from the atlas map.
4. To use the scanned atlas map the user goes to the map tab in the application. They can then select to add an atlas map as a layer on the map
5. To digitize the information from the uploaded atlas map the user can select from the map tab to view the atlas map as a basemap layer.

## Atlas and Map Management View
*We’re going to need some sort of view to manage atlas and snapshot processing: processing status (waiting, processing with percentages, done, errored, etc.), options to cancel jobs, and so on.*

# Wireframes

# Ancillary Information

- [Live Public Field Papers Site](http://fieldpapers.org/)
- [Main Field Papers Repo with Links to All Repo in Readme](https://github.com/fieldpapers/fieldpapers)
- There should be a specific Field Paper type within Cadasta. It should have a name, description, geographic extent and status for digitized
- Not really a requirement, but we need to think about: are we going to rewrite the CRUD part of Field Papers as a Django app? (Ian says “Yes!”); what are we going to do for the atlas creation and snapshot processing task management (Ian says “AWS Lambda!”).

**atlas** is defined as a single collection of maps. A **atlas map** is a single sheet of paper within an atlas. 

## Features to be added to Field Papers
Field Papers is missing some functionality for it to meet Cadasta's needs. Changes that need to be made to core Field Papers are listed below and should be linked to relevant Field Papers issues in Github. 

- Ability to print Atlases on large size paper (up to A0) [This might help with adding the control points](https://raw.githubusercontent.com/fieldpapers/fp-legacy/modernize/documents/paper_sizes.png)
- Improved scanning architecture, currently scanning fails about 50% of the time
- [#218](https://github.com/fieldpapers/fieldpapers/issues/218) Seperate printing and scanning architecture currently sharing a queue
- [#255](https://github.com/fieldpapers/fieldpapers/issues/255) Ability to specify max zoom for tile providers. Currently the max zoom is 18 which is not sufficient for very high resolution imagery such as from UAVs
- [#248](https://github.com/fieldpapers/fieldpapers/issues/248) Create separate Leaflet Module for the Atlas composer
- [#208](https://github.com/fieldpapers/fieldpapers/issues/208) Field Papers as a Plugin
- [#183](https://github.com/fieldpapers/fieldpapers/issues/183) Support for Digital Globe MapsAPI

# Dependencies

# Initial task breakdown

I'd implement the Field Papers backend as a single Django app
(`django-fieldpapers`?) that provides a Python API for everything
(Django models, task management, etc.), plus some default API views
for accessing and managing Field Papers objects.  This can then be
incorporated into the Cadasta platform.  Platform API view classes can
be derived from the `django-fieldpapers` API views by mixing in the
relevant permissions controls.  Template views can be written using
the `django-fieldpapers` Python API as needed to present Field Papers as
we want.

## Django CRUD

The problem with the current Field Papers platform is that it's very
much tied to the main `fieldpapers.org` site, it's written in Ruby using
Rails, and it's hard-to-impossible to incorporate it into anything
else.

The idea here is thus more or less to replicate the models and API
views of the Rails part of the current version of Field Papers.

Tasks:

 - Detailed data modelling: based primarily on the FP Rails code
   (particularly the data validation rules), but with extras for
   better task management and "mapsets" or whatever equivalent we
   have.

 - Write models: atlas, atlas page, snapshot, mapset, jobs (and
   submodels).

 - Basic REST API with no permissions controls, to manage all domain
   entities, including tasks.  (This will be wired into the task
   manager code as it's written.  For example, creation of a new atlas
   would trigger the generation of the tasks needed to render the
   atlas map and index pages.)


## Task management

At the moment, Field Papers uses a simple task manager written in
Node.js running on (I think) a single processor Heroku instance.
Instead of this, I'd like to use the on-demand scalability offered by
AWS Lambda to deal with generating atlas map and index pages, merging
pages into single atlas PDFs, and processing and georeferencing
snapshot images.  This approach has the benefit of being more or less
infinitely scalable: as more jobs run, AWS provides more computing
resources as needed.  You pay only for the compute resources that you
use.

The best way to do this seems to be using a combination of S3 buckets,
AWS Lambda functions (written in Python, adapted from the current
Field Papers image processing scripts), and SNS notifications (for
task status updates).

The details would need to be worked out, but the basic approach might
look something like this:

 1. Each job will have a unique identifier, used for naming all files,
    referred to as `<job-id>` below.  (This can just be the primary key
    of the Django `Job` model instance representing the task.)

 2. Input data is uploaded to a `<type>/<job-id>` directory in a
    `cadasta-<platform>-tasks` S3 bucket.  Here, `<platform>` is an
    identifier for the platform instance, and `<type>` is the job type,
    e.g. `atlas-page`, `atlas-index`, `merge-atlas`, `process-snapshot`,
    and perhaps some others.

 3. Once input data files are uploaded, a JSON job control file,
    `<job-id>.json`, is uploaded to the `<type>` directory.  The job
    control file provides input and output file names to use,
    parameters for the processing job to use, and so on.

 4. The upload of the JSON job control file to the `<type>` directory
    triggers an AWS Lambda function to run to do the appropriate
    processing.  Which Lambda function to run is determined by the
    `<type>` of the upload, and the execution of the function is
    triggered by the upload of the JSON job file.  (AWS Lambda
    function executions can be conditioned on an S3 directory prefix
    and file type, which fits exactly with this model.  There's an
    additional possibility here, which is to manage resource
    provisioning for Lambda jobs by having `<type>/<size>` directories
    with different Lambda functions keyed on the `<type>/<size>` prefix.
    I need to investigate whether this is really needed, and whether
    it will work the way I think it will.)

 5. Output from the Lambda functions is written to files in the
    `<type>/<job-id>` directory in the `cadasta-<platform>-tasks` bucket.

 6. Job completion, error and progress status is communicated using
    publication of messages via AWS SNS.  As the AWS Lambda functions
    run, they publish progress and status messages to a pre-defined
    SNS topic (called something like
    `cadasta-<platform>-<type>-notifications`).  The SNS topic is set up
    to deliver these notifications to an HTTP (or HTTPS) endpoint.
    This endpoint will just be a Django API view that passes the SNS
    notification message to a `django-fieldpapers` processing function
    responsible for maintaining job status information in the Django
    models, and for passing on job completion and error information
    for user email notification.

Tasks

 - Design interactions between S3, Lambda and SNS notifications of job
   status changes, filling out the details of the basic outline above,
   probably doing experiments to make sure each individual component
   works correctly.

 - Look for a generic Python/Django task management package that can
   use AWS Lambda (I don't think there are any, but it's worth
   looking).

 - Django data models for job management.

 - Python API for task creation, management and status handling.

 - Scripts to set up AWS resources needed for everything to work
   together: S3 buckets, SNS notification topics, AWS Lambda functions
   and event source mappings, etc.


## Image processing

The idea here would be, as far as possible, to use or adapt the
existing atlas image creation and processing scripts.  For the moment,
I'd like to minimise the work needed on this part of things by just
writing the thinnest possible wrappers around the existing scripts
that allow them to be used on AWS Lambda.

Tasks

 - Convert existing atlas page creation, atlas index creation, and
   snapshot processing scripts to run on AWS Lambda.  There are some
   tools around to help with this, and it's relatively easy to test
   that these things work.  The biggest problems here are likely to
   arise from needing to make the right Python packages available in
   the AWS Lambda environment.  There are also some tools around to
   help with that.  The goal here is to end up with adapted scripts
   that run in the AWS Lambda environment, take their inputs from the
   appropriate S3 bucket, write their outputs back to the S3 bucket,
   and publish status and progress messages on a specified SNS topic.
   (All of the configuration and setup information can be derived from
   the initial event data passed to the AWS Lambda function when it's
   started by the AWS Lambda infrastructure.)

 - Decide what to do about presenting images in the front end.  There
   are two options.  We can either load individual whole atlas page
   images as Leaflet ImageOverlays (simplest solution), or we can
   implement proper tiling of collected atlas snapshots.  The current
   Field Papers tiling system isn't complicated, but it relies on a
   lot of Node.js packages written by Stamen, and it's not clear how
   easily it can be made scalable.

 - One possible additional task here is small fixes to atlas page
   layout.  For example, replacing QR codes with DataMatrix codes and
   moving the code outside the map area.  Or allowing different logos
   and styling of maps.  For the second case, Seth Fitzsimmons is
   apparently working on something at the moment, so we can probably
   ride on the back of that.


## User interface

There are lots of questions here and no clear task plan yet, but here
are a few suggestions:

 1. Use the existing Field Papers page composer Javascript module,
    adapted as necessary for "standalone" operation.  When a user
    opens the Field Papers part of the platform, the page composer is
    zoomed to the project extent, or the extent of the spatial units
    in the project if there is no project extent (not sure what to
    zoom to if the project has neither spatial unit data nor a project
    extent).  The initial page composer view is as it is now on
    `fieldpapers.org`, and the grid control buttons appear on the main
    map view, just as they do on `fieldpapers.org`.  The other UI
    controls for setting paper size and layout can appear in whatever
    setup seems best.

 2. When the user is happy with the atlas layout, they press the "Make
    an atlas" button and give the atlas a name (which might just be
    "Default Atlas").  Atlas names have to be unique within a
    project.  When the "Make an atlas" button is pressed, the user
    just gets a message saying that the atlas is being processed, and
    they'll be notified when it's ready for printing.

 3. There is a task management page where users can see the progress
    and status of tasks they initiated or manage (i.e. if data
    collectors can upload snapshots, they should be able to look at
    the status of their snapshot processing tasks, but so should the
    project manager for the project those snapshots belong to).

 4. When atlas generation is complete, the user who created the atlas
    gets an email notification to say that the atlas is ready for
    download and printing.  At this point on fieldpapers.org, it's
    possible to view the atlas pages in a separate view to the main
    atlas composer map view where you can download individual atlas
    pages and the atlas index page as PDFs.  I don't know if we want
    to do that, or just to provide a PDF download of the whole atlas.
    In any case, there needs to be a page where the user can get
    access to atlases that have been generated (probably with some
    sort of "pending..." message for atlases that are still being
    processed).

 5. Once atlases are printed and annotated and users take photos of
    them, the photos can be uploaded to the platform via some sort of
    "Upload atlas snapshots..." button.  This should presumably be
    accessible to anyone who is a data collector, project manager,
    etc. in any project.  Uploading snapshots will be a global
    operation, since the snapshot processing figures out which atlas
    the snapshot comes from, and hence which project it comes from.
    (Alternatively, we might force users to upload snapshots to
    specific atlases in specific projects, which would mean we could
    also ask for the mapset at upload time as well.
    Uploading a snapshot fires off a snapshot processing task that can
    be monitored in the same way as atlas creation tasks.

 6. Once a snapshot has been processed, its atlas can be identified,
    but not its mapset (if we use that idea), so there would need to
    be a way for a user to assign the snapshot to a mapset.

 7. Georeferenced snapshots belonging to a project can be viewed on
    the project map (and the map in the "add location" process).  How
    the user interface for this works depends very much on how the
    "multiple snapshots" question is dealt with.  In any case, the
    snapshot is overlaid on the map, with an opacity slider to control
    how much of the basemap and existing spatial unit data is visible
    through the snapshot.  The user can then trace annotations from
    the snapshot when creating new locations.


## Questions

 - Can projects have multiple Field Papers atlases?  If yes, how does
   that work?  If not, what happens if you change the atlas generation
   parameters (basemap, grid size and location, paper size, etc.) and
   recreate the atlas?  If multiple atlases, are they named?  Are they
   available as separate overlay layers for digitisation?

*Kate*: Yes, since this will mainly be a data collection tool people potentially can print multiple atlases. Yes they should be named. Each atlas would be a separate layer.

 - Who is allowed to create atlases?  Who is allowed to upload
   snapshots?  Who is allowed to view georeferenced snapsnots for
   digitisation?  Who is allowed to view and manage Field Papers
   processing tasks?

*Kate*:
- Data Collectors (and people with more permissions): create, upload and view georeferenced snapshots
- Project Managers: View and Manage Field Papers Processing tasks

 - This "multiple snapshot uploads for a single atlas" question needs
   to be answered definitively before we start, because it affects
   everything from the data modelling to the way that snapshot images
   are presented in the front end.  Kate talked about presenting
   single atlas pages as layers on the map in the front end, but
   that's not quite the way that Field Papers currently works, as far
   as I've been able to tell.  There, all the available snapshots for
   all the pages in an atlas are stitched together and tiled to
   provide a single zoomable image layer for the whole atlas.  That
   obviously becomes a bit more difficult to handle if you allow
   multiple uploads of snapshots for atlas pages to be treated
   independently.

*Kate*: Could you point me at an example atlas on the Field Papers site? Most people currently use a single map for editing. 

## Decisions

 - Tiling/image presentation approach (single images as Leaflet
   ImageOverlays vs. full tiling approach).  (I'd probably go with the
   simple ImageOverlay approach to start with, although it may be
   problematic from a performance point of view.  The tiling approach
   is complicated, and has lots of extra bits that need to be set up
   to make it work.)

*Kate*: Let's start with the simple approach to start

 - How to handle multiple snapshots for atlases (mapsets + snapshot
   versions per atlas page per mapset; select arbitrary individual
   snapshots; some other approach).  These also need to be managed at
   upload time if we use mapsets: the snapshot has to be assigned to a
   particular mapset after its atlas has been determined.  It's not
   obvious to me what the best way to manage this is.)


*Kate*: I think this might benefit from a short brainstorming meeting to discuss options.
