## Code structure
### Where everything lives

Functional tests live in the `functional_tests` directory of the `cadasta-platform` repository.  There is a test runner script called `run.py` there (just a wrapper around py.test that sets up some paths), and tests are divided into "feature" directories.  For example, the `accounts` feature has tests for user login and registration.

### Test classes

There is a base `FunctionalTest` class defined in `functional_tests/base.py`.  Individual functional test classes should be derived from this base class.

Functional tests use the [Python Selenium classes](http://selenium-python.readthedocs.org/) to manipulate the browser interface.

Functional tests can set up database fixtures by overriding the `setup` method in the test case class.  Platform model classes can be imported and used directly -- the top-level `cadasta` directory is added to the Python search path by the test runner so that you can, for example import `accounts.models` directly from the platform code.

Individual tests, written as methods in the functional test classes, should ideally use "application-level" functions from the relevant pages classes (see below).

Tests will generally use XPath syntax to locate DOM elements.  This means that DOM elements should be instrumented with suitable `name`, `class` or `id` attributes to allow tests to find them.  Specification of this instrumentation should be done as part of initial page design.

### Base - Page - Test Structure
Functional tests are divided into three types of files: base file, page files, and test files.
```
|functional_tests/
|    base.py
|
|____pages/
|     |____Organization.py
|     |____OrganizationList.py
|     |____OrganizationMember.py
|     |____OrganizationMemberList.py
|
|____organizations/
      |____test_organization.py
      |____test_organization_list.py
      |____test_organization_member.py
      |____test_organization_member_list.py
       
```
#### General Rule of Thumb
* If a piece of logic is only used once, then it can stay in test files.
* If it is used more than once, then they go into page files.
* If it is used more than once in multiple pages, then they should go into the base file.

#### Base file
The `base.py` file in the main `functional_tests` folder __declares the base class for all functional tests__. It also contains the common helper functions that can be used in multiple tests and pages. This includes helper functions for quickly creating broad sets of test data.

If a helper function is used in multiple pages and could be useful later, it should go in `base.py`.

#### Page files
All page files go into `functional_tests/pages/`. 

For __each UI page type__, there should be __one page file__ with the filename being the short name of the page type:<br/>
`Organization.py`, `OrganizationList.py`.

Each page file contains a __single class__ with the same name as the file + `Page`. 
```
class OrganizationListPage(Page):
```
These classes should inherit from the Page class found in pages/base.py. Each class should have several functions that provide the tests with abstracted access to the page HTML elements and actions for manipulating those elements (such as clicking a button or a link, or filling out a text field).

__All XPath related code goes in the page file.__

Ideally, the tests should not be concerned with the implementation of each page, so implementation-specific data such as XPaths, CSS classes, and element IDs should only be seen in page files.

#### Test files
Test cases should be grouped into test classes with each class having its own test file. Test files are roughly grouped into features with each feature having its own directory named after the feature.

```
|____organizations/
      |____test_organization.py
      |____test_organization_list.py
      |____test_organization_member.py
      |____test_organization_member_list.py
```

Each test class should inherit from the base test class in the base file and should be named “<GroupCategory>Test”. The corresponding file should be named “test_<group_category>.py”. 
```
[test_organization_list.py]

class OrganizationListTest(FunctionalTest):
```
Ideally each test file should have one set of test data, so test cases that use different test data should be in different files. Test cases are represented as functions named “test_<case>” and must contain assertions or actions that throw exceptions in cases of error.
```
[test_organization_list.py]

class OrganizationListTest(FunctionalTest):
    def test_organizations_view_without_permission(self):
        """ Unregistered users cannot see organizations."""

        page = OrganizationListPage(self)
        page.go_to()

        empty_table = page.get_empty_table()
        assert empty_table == 'No data available in table'
```

## Test fixtures
### Creating test data
Since test data is more prone to have repeated code (such as creation of the default Policies and Roles), there is a wrapper factory functions in the base file (or base class) that enables easy creation of the most common types of test data. For example, many tests needs a superuser so there should be a “create_superuser()” helper function that generates a superuser with default or random properties. If the test needs a property to be a fixed value, then this should be passed to the helper function as arguments. And unless the test needs specific Policies and Roles (in the future), then the base class should load the default Policies and Roles so that these are already transparent to the test.

These are defined inside the test file under `setUp`
```
from accounts.tests.factories import UserFactory

class OrganizationListTest(FunctionalTest):
    def setUp(self):
        super().setUp()

        # use to add in the standard test data
        self.add_all_test_data()

        # if you want to add extra data, use a factory.
        UserFactory.create(
            username='wyldstyle',
            password='password')
```

#### The interact/wait pattern

Browser interactions with Selenium are asynchronous.  This means that if you call the `click` method on a button, you do **not** know at what point in the future the button click will have been processed.  The same goes for clicking on links to move between pages.  DO NOT write tests that interact with DOM elements then immediately check other DOM elements to see if the effect of the interaction was successful.  These tests may or may not work or may fail intermittently.  Not what you want from your testing infrastructure!

Instead, use an interact/wait pattern: after interacting with a DOM element, *wait* for a DOM element to appear that indicates that the page has refreshed, before checking results.  For example, you can use the `click_through` method from the base `FunctionalTest` class.  For example, from `accounts/test_login.py`:

```
    def test_unregistered_user(self):
        """An unregistered user cannot log in."""

        sign_in = LoginPage(self).setup('baduser', 'password')
        self.click_through(sign_in, self.BY_ALERT)

        self.assert_has_message('alert', "Unable to login")
```

This first uses the `setup` method of `Login` page class to load the login page and fill in the username and password fields.  The `setup` method returns the a reference to the "sign in" button on the login page.  This is then passed to `click_through`, along with a Selenium `By` selector (defined in the `FunctionalTest` base class) that is used to identify the presence of an element in the page with the `alert` CSS class (which is used for the "toast" alerts displayed in the front-end).  Once the alert panel has appeared, the test can check for the presence of the expected alert message.

### Minimal database access
Ideally, functional tests must never directly access the database via the model APIs. This mimics the information scope that is available to the platform user, which is the point of view of the functional tests. However, tests have to have prior knowledge of the test data (e.g., “What is the username of the superuser?” “What is the slug of this organization?”). To solve this dilemma. Use class variables. During the setUp() of the test class, any pertinent test data needed by the test cases should be copied to class variables so these are accessible to the tests. This solution is the pure solution because the data is never accessed directly from the database.

#### Screenshots

If functional tests are doing mysterious things, it can be hard to debug what's going on, because the browser window is "invisible".  The `screenshot` method in the `FunctionalTest` base class can be called at any point to generate a screenshot of the PhantomJS "window" as an image file (which appears in the `functional_tests/screenshots` directory).


## Future considerations/concerns
### Random testing
It may be worthwhile to consider adding randomized elements in the tests. For example, for the pagination tests, there can be a random number of entities that will be listed. Or the algorithm will have randomized steps such as if there are a few interchangeable tests those steps will be executed in random order.

The value of random testing is that it increases the test surface with minimal additional code. It is possible (though somewhat unlikely) that a test passes with a particular set of test data, but would fail if the data was a little bit different due to a weird corner-case bug.

#### The additional problems with random testing
__Repeatability__ If a random test encountered an error, it should be possible to completely recreate the randomly generated data or scenario for debugging purposes and to verify that the bug is fixed. One usual way is to record somewhere the random seed that was used during testing and then to use the same seed to recreate the random data or scenario.

__Debugging__ Debugging random tests is somewhat harder. This can be alleviated by having the random data dumped into a temporary file somewhere.
