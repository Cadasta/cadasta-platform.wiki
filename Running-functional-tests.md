#### What is functional testing?

**This is obsolete.  I'll fix it in a day or two.**

The back-end and front-end tests test individual components of the Cadasta platform, ensuring that they work in isolation.  Functional testing is intended to test how all of these components work together, simulating a user's interactions with the platform from the browser through the front-end Javascript code right to the back-end and to a live test database.

We use [Selenium](http://docs.seleniumhq.org/) and [PhantomJS](http://phantomjs.org/) for functional testing.  Selenium is a framework that allows a program to drive a web browser: to click on links, to determine what elements appear on web pages, to wait for new pages to load, and so on.  PhantomJS is a "headless" browser that runs without displaying web pages to a screen, but is otherwise identical in function to a "normal" browser like Firefox or Chrome.  Together, these two utilities allow us to run scripted tests against the platform to determine whether the site behaves as expected from a user's perspective.

#### Workflow for using functional tests

1. Open two windows with SSH sessions in the development VM.
2. Do `npm start` in the `app` directory in one SSH session to start the Webpack dev server.
3. In the other SSH session, activate the Python virtual environment (`/opt/cadasta/env`) and go to the `/vagrant/functional_tests` directory.

In that second SSH session, you can then alternate between:

 * Running the API server:

   ```
   ../cadasta/manage.py runserver
   ```

   which will allow you to connect to the front-end in your browser at `http://localhost:8080` to explore the application manually, and

 * The functional tests, which exercise both the front- and back-end code programmatically.  For example, to run just the `accounts/test_login.py` functional tests, do:

   ```
   ./run.py accounts/test_login.py
   ```

(Don't try to run functional tests at the same time as the API server: they use the same port to make all the nginx plumbing work right, so you'll get a conflict.)

#### VM setup for functional testing

The VM setup for functional testing has some differences and additional complexities compared to the basic development setup.  This diagram shows what's going on:

![Functional testing VM setup](https://github.com/Cadasta/cadasta-platform/wiki/img/functional-testing.png)

 * The Webpack dev server and nginx run as for the normal development setup.
 * The front-end code is served live from the Webpack dev server on port 8080.  You *must* have the Webpack dev server running to be able to run the functional tests!
 * The development Postgres instance is still there, but is not used for functional testing.
 * The normal Django app is absent: DO NOT try to run the functional tests while the Django API server is running!
 * The functional test script run tests using Django's `LiveServerTestCase` class.  This sets up a separate test database instance, runs the Django app server on port 8000 (just like the normal development server) and uses the PhantomJS headless browser to emulate a user's interaction with the platform.
 * The PhantomJS instance accesses the client code by connecting to port 8080 in the VM, which is a connection direct to the Webpack dev server.
 * The client code running inside the PhantomJS instance accesses the API server via port 5000 in the VM, which is reverse proxied to port 8000, which is the port used by the test server run by `LiveServerTestCase`.

This may seem a little complicated, but it's the best way to get the functional test setup close to a "real" deployment setup.

**Travis** Functional tests don't yet work on Travis.  We'll get them working there as well at some point.
