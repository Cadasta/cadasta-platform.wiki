#### Where to put them

Functional tests live in the `functional_tests` directory of the `cadasta-platform` repository.  There is a test runner script called `run.py` there (just a wrapper around py.test that sets up some paths), and tests are divided into "feature" directories.  For example, the `accounts` feature has tests for user login and registration.

#### Test classes

 * There is a base `FunctionalTest` class defined in `functional_tests/base.py`.  Individual functional test classes should be derived from this base class.
 * Functional tests use the [Python Selenium classes](http://selenium-python.readthedocs.org/) to manipulate the browser interface.  The base `FunctionalTest` class starts a PhantomJS instance as part of the test setup process.
 * Functional tests can set up database fixtures by overriding the `setup` method in the test case class.  Platform model classes can be imported and used directly -- the top-level `cadasta` directory is added to the Python search path by the test runner so that you can, for example import `accounts.models` directly from the platform code.
 * Individual tests, written as methods in the functional test classes, should ideally use "application-level" functions from the relevant pages classes (see below).
 * Tests will generally use XPath syntax to locate DOM elements.  This means that DOM elements should be instrumented with suitable `name`, `class` or `id` attributes to allow tests to find them.  Specification of this instrumentation should be done as part of initial page design.

#### The pages pattern

As you write functional tests, you'll find that you repeatedly use the same patterns of interacting with DOM elements.  These interaction patterns should be abstracted out into "page" classes, which are kept in the `functional_tests/pages` directory, one per page of interest (e.g. for the `accounts` tests, `Login`, `Registration` and `Profile`).  These classes are used to encapsulate the common modes of DOM manipulation and interaction (e.g. go to the page in question in the browser, find and return particular DOM elements, and perhaps larger scale interactions).

This pattern maximises reusability of functional testing code.  Writing this stuff is tedious, so you need to do everything you can to make life easier!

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

#### Screenshots

If functional tests are doing mysterious things, it can be hard to debug what's going on, because the browser window is "invisible".  The `screenshot` method in the `FunctionalTest` base class can be called at any point to generate a screenshot of the PhantomJS "window" as an image file (which appears in the `functional_tests/screenshots` directory).
