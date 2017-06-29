*This page is a place to record useful development notes that need to be passed on to the rest of the team.  At the end of the week, a "secretary" (we'll rotate who this is) will collect and tidy the notes into a more organised form.  (This will probably require talking to the people who added the notes to get extra information.)*

# Current week's notes (2016-10-24 -- 2016-10-28)

## Client-side form validation

[Parley.js](http://parsleyjs.org/) (django-parsley) is being used for client-side form validation.  Right now there are minimal validations with plans to expand in the future.  You can view the client-side vs server-side validation in the [form inventory](https://docs.google.com/a/cadasta.org/presentation/d/1ee7YkgsPzRSAYWOrSKYhC9xaQznEdiYanlmcdHfdVmM/edit?usp=sharing).  Basics:  Add `data-parsley-validate` to the form tag and `data-parsley-required="true"` for required fields (this will add the asterisk). If you aren’t using client-side validation on a specific field but still want to mark a required field with an asterisk, add `class=”required”` to label.

Other form guidelines:
 
- Use “email”, not e-mail or email address
- Don’t use punctuation such as colons or periods after field labels


**[Chandra]**

<br>
<br>
<hr>



# Current week's notes (2016-09-12 -- 2016-09-11)

## View Test Refactoring

A major refactoring of all view tests is npw finished and merged into master. View tests now use [django-skivvy](https://cadasta.github.io/django-skivvy/) for test configration. From now on, all view tests must use the django-skivvy style for consistency. If you have changed any view tests in your working branches, you will get merge conflicts when rebasing. Get in touch with Oliver if you get stuck resolving those conflicts. 

In addition, cadasta-platform's internal test utilities have been tidied. They were all moved to the `core.tests.utils` package:

- `UserTestCase` is now a mixin to make usage alongside other test helpers easier. It was moved to `core.tests.utils.cases`.
- `make_dirs` pytest fixture now lives in `core.tests.utils.files`.
- `version_ns` and `version_url`, two functions to simplify creating versioned URLs, were moved to `core.tests.utils.urls`

**[Oliver]**

<br>
<br>
<hr>

# Notes from 2016-09-05 -- 2016-09-11

## Ordering of database query results

For a long time, we were getting random unit test failures, mostly on Travis.  These were really hard to reproduce reliably in the development VM but sometimes made Travis more or less unusable, because you needed to restart builds again and again to get them to pass.  We eventually tracked it down to a lack of ordering in the `User` class (fixed by adding [this line](https://github.com/Cadasta/cadasta-platform/blob/master/cadasta/accounts/models.py#L47)), which meant that query results were being returned in random order, so tests were failing when we compared the query results to a fixed "known" list from the test setup.  The reason this was so hard to track down was that most of the time, the "unordered" query would return rows from the database in the order that they had been inserted, which matched our test data.  It was only once tests got a bit "busier" and accessed the database more that the RDBMS had to "reuse" storage, leading to the ordering of query results changing.  It was a real bear to work out what was going on here!

A Travis build this morning (https://travis-ci.org/Cadasta/cadasta-platform/jobs/158378075) just turned up another one of these "random result order from the database" bugs.  In this case, the random order is in the `TenureRelationshipType` model.  The tenure relationship type dropdown in forms is populated by doing `TenureRelationshipType.objects.values_list('id', 'label')`, which doesn't impose any explicit ordering on the tenure relationship types, and the `TenureRelationshipType` model has no `ordering` meta option, so the result is that the ordering of the types returned from the database varies randomly, which can cause test failures.  For the moment, I've just added a call to `sorted` in a couple of places to fix this.  One better solution would probably be to add an integer `index` field to the `TenureRelationshipType` model with `ordering = ('index',)`.  I didn't want to do that right now because I'm fixing this in the context of a small PR from Chandra, and I don't really want to introduce a database migration there without talking about it a bit first!

Does anyone have any thoughts on this?  And does anyone have any thoughts about how to deal with these problems more generally?  Should we make it a requirement that all Django models have an `ordering` meta option to make query results deterministic?  Or should we just make it a rule that we normalise query results in tests to avoid these problems?  **[Ian]**

## Sample questionnaires

Sample Excel forms are now stored in S3: bucket name `cadasta-resources`, subdirectory `sample-forms`.  As sample forms are updated, the new forms need to be uploaded to S3 and renamed to replace the current forms (the canonical names for the sample forms are `minimum_cadasta_questionnaire.xlsx` and `standard_cadasta_questionnaire.xlsx`).  **[Chandra]**

<br>
<br>
<hr>

# Notes from 2016-08-29 -- 2016-09-04

## Static data loading changes

The `loadstatic` management command is now safer, in the sense that it will not overwrite existing static data when run without any arguments.  (This fixes a problem where `loadstatic` was deleting all the attribute types whenever it was run during provisioning.)

You can provide a `--force` argument to `loadstatic` to make it delete and recreate all static data, which is useful for development.

Also, there is now an `--update-policies` option to `loadstatic` that causes tutelary policies to be updated from the JSON policy files.  The server should be restarted after running this command in order to pick up the new policies from the database.

<br>
<br>
<hr>

# Notes from 2016-08-08 -- 2016-08-14

## XForms changes

[PR #545](https://github.com/Cadasta/cadasta-platform/pull/545) tidies up a few things in the questionnaires and XForms handling.  *There are database migrations associated with these changes and these will need to be tested before deployment.*

## Downloads for VM setup

There have been a couple of cases recently where downloads needed for setup of the development VM have been coming from websites with intermittent problems (the country boundary data, for example, but also a Firefox install bundle we use for functional testing).  To avoid problems with this, I made an S3 bucket called `cadasta-miscellaneous` to hold copies of these things and hopefully to provide a more reliable route for downloading.  If you find that you need to add any other big downloads for VM setup, this is a good place to put them (and obviously point the provisioning scripts at the S3 bucket).  Combined with the PIP wheelhouse (which is also in an S3 bucket), this should make VM setup a bit quicker.

## Unique organization and project names

Eugene's [PR #526](https://github.com/Cadasta/cadasta-platform/pull/526) adds checks to ensure that organization names are globally unique and that project names are unique within an organization.  This requires a data migration to modify any pre-existing non-unique names in the database.  This migration will need to be checked before deploying this PR to production!  (See the link to the PR for more details.)

<br>
<br>
<hr>

# Notes from 2016-08-01 -- 2016-08-07

## Country data download

The data download from `naturalearthdata.com` that we use for country boundaries suddenly stopped working on Travis today (Monday 1 August).  This stopped all Travis tests from working.  The best idea why I've heard so far is Oliver's suggestion that the `naturalearthdata.com` website throttled Travis because we were downloading the data so often (for every Travis run).  To fix this, I've made an S3 bucket called `cadasta-miscellaneous` with open read-only permissions and have put the country data in there.  I've updated the Travis YAML file and the provisioning scripts to get the country data from the S3 bucket, so this will hopefully stop these problems recurring.  (These changes are in branch `bugfix/https-for-osm-tiles` which fixes another "webby" problem, so the fix will be in master as soon as that PR is merged.)  **[Ian]**

## Permissions policies

I've updated the [Permissioning policies](https://github.com/Cadasta/cadasta-platform/wiki/Permissioning-policies) wiki page based on the current JSON policy documents.  Some of these may be wrong, so it might be a good idea for people to take a look.  The actions listed on that page are taken from the lists of actions registered by Django models enabled for `django-tutelary` permissioning, so they correspond exactly to what is in the code.  **[Ian]** 

## GDAL/OGR installation
[PR#523](https://github.com/Cadasta/cadasta-platform/pull/523) adds Shapefile exports, which in turn requires [GDAL](http://gdal.org/). Make sure you provision your VM to install GDAL.

Or if you want to install GDAL manually:

```
$ sudo add-apt-repository ppa:ubuntugis/ppa
$ sudo apt-get update
$ sudo apt-get install libgdal1-dev
$ export C_INCLUDE_PATH=/usr/include/gdal
$ export CPLUS_INCLUDE_PATH=/usr/include/gdal
$ pip install gdal=1.11.2
```
**[Oliver]** 

<br>
<br>
<hr>

# Notes from 2016-07-25 -- 2016-07-31

## PIP wheelhouse

In order to speed up VM setup, tox and Travis builds, we've set up a "wheelhouse".  This is an S3 bucket that contains binary builds ("wheels") of Python packages that we use that don't have binary builds in the main PyPI package repository.  Until now, these packages were being built from source for every VM setup, and for every tox and Travis build.  A couple of these took a really long time, because they had to build large and complicated C libraries from source every time.

The changes to the platform provisioning scripts to use the wheelhouse are minimal: we add PIP's `--find-links` option in a few places.  This causes PIP to preferentially download packages from the wheelhouse, falling back on the central package index if the package doesn't exist in the wheelhouse.  This makes the wheelhouse a pure optimisation and very conservative: if exactly the required package is in the wheelhouse, it's used from there; in all other cases, the package is downloaded from the central package index.  This means that there's very little that can go wrong: if the wheelhouse packages and the platform requirements get out of step, PIP just falls back on the central package index.

The wheelhouse itself is maintained by code in the `Cadasta/wheelhouse` repository.  This works in a slightly weird way, because it gets Travis to do most of its work for it.  The `wheelhouse` repo contains a copy of the platform requirements files.  Whenever these are updated and committed and a push is done to GitHub, Travis runs -- the Travis script for the `wheelhouse` repo just installs and runs a utility called `mkwheelhouse`, which gets the relevant packages from the central PIP package repository, builds them, and syncs the resulting binary wheels with the S3 bucket.  The main reason for doing this on Travis is that I've had situations in the past where building wheels on very slightly different operating system installations led to mutually incompatible results.  Building the packages on Travis ensures that they work on Travis.  They also appear to work fine in the VM.

Anyway, the end result is that Travis builds are faster, which is something no-one is going to complain about!  Unless you update files in the `requirements` directory, you don't need to do anything extra.  If you do update requirements, then clone the `Cadasta/wheelhouse` repo, copy the requirements files from the `cadasta-platform` repo into the `wheelhouse` repo (you'll see where they should go easily enough), commit and push to GitHub, and everything should get updated.

## Handling files in tests

[PR #514](https://github.com/Cadasta/cadasta-platform/pull/514) changed the handling of files in tests: Files that were created during a test are always removed after the test. That way, we make sure that a file created in one test does not affect another test. For instance, there were cases where a test just passed because a file required for the test was still available from another test. I introduced a pytest fixture that takes care of creating and removing directories (and files) is tests. It's usage is documented in [Best practices for back end testing](https://github.com/Cadasta/cadasta-platform/wiki/Best-practices-for-back-end-testing#handling-files).

<br>
<br>
<hr>

# Notes from 2016-07-18 -- 2016-07-24

## Django debug toolbar

[PR #501](https://github.com/Cadasta/cadasta-platform/pull/501) adds a `--debug` option to the `runserver` script that includes the Django debug toolbar in all page views.  This has a bunch of useful stuff in it, but the most useful thing is probably the list of all SQL queries performed when servicing the page view.  We'll be using this to help with optimising page performance.

You will need to reinstall requirements (just reprovision your VM) to pick up the debug toolbar package to make this work.

# Notes from 2016-06-12 -- 2016-06-17

## Database history logging

[PR #251](https://github.com/Cadasta/cadasta-platform/pull/251) adds support for database history logging using the [django-simple-history](http://django-simple-history.readthedocs.io/en/latest/) package.  This adds history tables for *all* platform models, which should hopefully be enough to reconstruct any database history in the future.  (I need to check that it works correctly for M2M relations, but I think it should be OK.)

Any new models that are added from now on should have history logging enabled, like this:

```
from simple_history.models import HistoricalRecords

...

class MyModel(...):
    ...

    history = HistoricalRecords()
```

The history tables are created by database migrations as usual.


## loadpolicies
In order to make sure that anonymous users have policies, policies are now being loaded along with the test data. This means that when you import test data, you'll need to load policies first.

Once you've rebased onto the latest master run the following commands:
```
./manage.py loadfixtures --delete
./manage.py loadpolicies
./manage.py loadcountries
./manage.py loadfixtures
```

You'll need to run `loadpolicies` any time you rebuild your database. __[Lindsey]__

<br>
<br>
<hr>

# Notes from 2016-05-23 -- 2016-05-27

## ResourceModelMixin

`resources.models` implements `ResourceModelMixin`, which should be added to all model classes to which resources can be assigned to. It adds a property `resources` to the model instance, which provides access to all resources assigned to the model instance. **[Oliver]**

## ResourceViewMixin

`resources.views.mixins` implements `ResourceViewMixin`, which should be added to all views (both for API and UI) that deal with resources. It takes care of initialising the correct form or serialiser with all required parameters and thus allows you to write new resources views with minimal code. 

To write a new resource view, extend the view with `ResourceViewMixin` and overwrite `get_content_object`. `get_content_object` should return the model instance that resources are being assigned to.

Example:

```python
from resources.views.mixins import ResourceViewMixin

class LocationResourceView(ResourceViewMixin, generics.ListView):
    template_name = 'resources/location_list.html'

    def get_content_object(self):
        # Return the location here
```

It’s also recommended to write a specific mixing for the model class (e.g. locations, relationships, party) that can be reused across various view for listing, creating, assigning and editing views. (see [source on Github](https://github.com/Cadasta/cadasta-platform/blob/feature/resources-or/cadasta/resources/views/mixins.py) for examples) **[Oliver]**

<br>
<br>
<hr>

# Sprint #5, week 1: 2016-05-02 -- 2016-05-06

### django-buckets released to PyPI

[django-buckets](https://github.com/Cadasta/django-buckets) was released to the Python Package Index. It's now available to install via pip; type `pip install django-buckets` to get the latest version. **[Oliver]**

### pyxform fork

A [fork of pyxform](https://github.com/Cadasta/pyxform) has been created and released to the Python Package Index under the name `pyxform-cadasta`. So far, no changes to the original code have been added. The reason behind creating our own fork and releasing it to PyPI is simply the latest release dates back to August 2014, even though there have been significant contributions to pyxform since then. While the official release from August 2014 breaks, the latest version on master doesn't. We need a stable releases of all our dependencies and we need to able to track upgrades of our dependencies to develop and run the platform, hence this custom release was created. **[Oliver]**

### Requirements Updates
Initial requirements for the [GeoODK Api](https://github.com/Cadasta/cadasta-platform/wiki/GeoODK-Api) have been posted. It will be submitted to Jon Nordling for feedback and to determine if he can do the integration. **[Kate]** 

<br>
<br>
<hr>

# Sprint #4, week 3: 2016-04-25 -- 2016-04-29

—

<br>
<br>
<hr>

# Sprint #4, week 2: 2016-04-18 -- 2016-04-22

### Policy assignments and user and organization creation

A couple of things here:

1) When users are created, they're now assigned the "default" permissions policy automatically.  This has consequences for how you set up policies in tests and elsewhere -- don't try to create the "default" policy again once you've created a user, because you'll start getting errors about duplicate policies!

2) When organizations are created, the creating user now automatically becomes an organization administrator for the new organization.  This was supposed to be there before, but we forgot to do it.  **[Ian]**

### Countries for projects

When you create a project, the country for the project is determined from the project extent geometry.  This now uses the public domain [Natural Earth](http://www.naturalearthdata.com/) country boundary dataset.  **[Ian]**

### Project visibility
This is now finished, which means that visibility of private projects within organizations is controlled by whether the user has the `project.view_private` permission.  This is given to users who are members of organizations (in whatever role).  This means that private projects should not be visible to users who *aren't* members of the projects' organization, and should be visible to all users who *are* members of the project's organization.  If you detect any variance from this behaviour, let me know!  (At the moment, this is only relevant for tests, because the public/private setting from the UI isn't wired up, but I'll sort that out soon.)  **[Ian]**

<br>
<br>
<hr>

# Sprint #4, week 1: 2016-04-11 -- 2016-04-17

### Core functionality

There is a new mixin in `core.mixins` called `LoginPermissionRequiredMixin`.  This complements `PermissionRequiredMixin`.  Both mixins can be added to any of [Django's class-based views](https://docs.djangoproject.com/en/1.9/topics/class-based-views/) to make sure users have permission to access the view.  In addition to permissions checking, `LoginPermissionRequiredMixin` also checks whether a user is logged in before any permissions are evaluated, i.e. you should use it with any view that requires a user to be authenticated with an incoming request.  This means that there is a slight change in behaviour for unauthenticated users.  Instead of getting a "permission denied" message if they try to access a view with permissions control, they're redirected to the login page (with a marker to redirect the user to the requested page once they've logged in).  **[Oliver]**


### Test tools

There's lots here, all down to **[Ian]**.  I'm trying to atone for my earlier lack of testing activity...

**Test refactoring**  I've done a big refactoring of the test code to try to cut down on the inevitable tendency to "cut & paste coding" there.  From now on, when you write new tests, please try to refactor as you go: **please** don't just cut and paste to make new tests, but look for the common features between tests to try to see how to make a method that you can reuse.  Then end result of doing this is tests that are smaller and more easily understood.  You can see some examples of this in the tests for the template views, where there are lots of `_get` and `_post` private methods that make requests, check response statuses and other things.

**Test coverage**  When I did the test refactoring, I also wrote more tests and removed some unreachable code to bring the test coverage up to 100%.  We want things to stay this way!  That means that from now on, PRs won't be accepted if they reduce test coverage from 100%.  No exceptions, unless you can convince Oliver, our Captain of Testing.  (There are a very few cases where code should be excluded from testing, but you'll need to make the case for those on an individual basis.)  This might seem a bit much, but demanding total coverage is the only way to keep us honest.  If we set a lower threshold, we *will* slip.  To make this really clear, I've added a condition to the Travis tests to make tests *fail* if the test coverage is less than 100%.  No more excuses!

**PEP8 checking**  I've added Flake8 PEP8 checking of all code to the Travis script.  If you check in code that doesn't conform to PEP8, Travis tests will fail.  You can run Flake8 locally (by doing `./runtests.py --lintonly`) to check before you push code.  The Flake8 checker is *really* fussy, but that's actually beneficial for us, because it leads to a very uniform look to the code, which makes reading other people's stuff a lot easier than if everyone used different formatting conventions.

**Travis and tox**  I've slightly changed the way tests are run by setting up the `tox` Python test tool.  You can now run all the tests (unit tests, functional tests and the Flake8 PEP8 checking) in one go just by typing `tox` in the `/vagrant` directory of the VM.  (You'll need to reinstall the development requirements before you do this.)  You should probably only do this during PR preparation to make sure everything works, because it's quite slow (it uses isolated virtual environments to avoid those "well, it works on *my* machine!" problems).  I'm also now using `tox` on Travis, which will make it easier to run tests in parallel in future: you'll see that the Flake8 PEP8 checking, the unit tests and test coverage, and the functional tests all run in parallel now within a single Travis job.  Important note: to make this all work properly, the way that the `DJANGO_SETTINGS_MODULE` environment variable is set up during testing has changed.  Try not to break it, because it leads to very confusing errors...


### Functional testing

We now have functional tests for the user management page and the organization pages that we have so far.  There are some remaining tests to write for the organization members pages, but that's going to be done this week, in conjunction with Lindsey and Eugene refactoring the (slightly shonky) functional test framework that we have.  **[Lindsey & Eugene]**


### Infrastructure

**SASS compilation** SASS files now get automatically compiled into CSS.  This means that some things have moved around a bit: SASS files now go in `core/static/css`, and the CSS and sourcemap files generated from the SASS appears in the same place.  You no longer need to manually compile the SASS files when you make changes to them: they're recompiled at page rendering time whenever they've changed.  The Django package we're using to do this is [django-sass-processor](https://github.com/jrief/django-sass-processor).  **[Ian]**

**Slack notifications** We now have Slack notifications for Travis build for `cadasta-platform`.  This means that a message appears in the `#github` channel on Slack for each Travis build, showing whether it passed or failed.  (This means that if you look in the `.travis.yml` file, you'll see a weird-looking encrypted `secure` block that carries the Slack API key -- you can safely ignore it, but don't delete it!).  **[Ian]**


### Miscellaneous

We now have Arabic language support in the platform. Initial placeholder translations were done using Google Translate.  As well as the Arabic language message files, there's also some fairly rough-and-ready CSS support for RTL languages.  You can see how it looks by selecting Arabic from the language menu at the bottom right of the page.  (This is currently only on the `infrastructure/arabic-language-support` branch, but it should get merged soon.)  This is far from perfect (there are missing translation strings in some of the packages we use and some of the layout is a bit off), but it's interesting to see how far we can get with very little effort.  If we do find that we need to support Arabic or other RTL languages for partners, we'll need to invest a bit of time to clean this up (as well as getting proper translations done, obviously).  **[Ian]**
