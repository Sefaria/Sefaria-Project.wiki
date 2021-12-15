There are four testing suites at work in the Sefaria code:

* [pytest](http://pytest.org) for unit tests
* standard UnitTest, with some Django tools, for request/response level API tests.  
* front end end-to-end tests, in a bespoke framework that uses Selenium and Sauce Labs / Browserstack
* front end unit and integration tests that test our frontend functions and React components using Jest and React Testing Library

The wheel script `test.sh` runs both of the first two suites of tests, and currently takes about 5 minutes or so to do its work.  A deeper tests can also be run from the command line, and takes closer to 15 minutes to finish.

# Test Database 
Tests run against a separate Mongo database - named following the current database name followed by the string '_test'.  If that database isn't present, it will be created.  Currently the database doesn't update itself at all following initial creation.  To update the test database from your development database:
```
>>> import sefaria.system.database as d
>>> d.refresh_test()
```

# Pytest
We're using [pytest](http://pytest.org) for [unit testing](http://en.wikipedia.org/wiki/Unit_testing).

## Running Tests
To run tests: from the `Sefaria-Project` directory, run `py.test -m 'not deep'`.  Pytest will discover tests in any subdirectory of the application.  It will run the tests, and give detailed information about any test failure.  There are a handful of tests that are particularly long running.  These are marked as 'deep' tests, and are only run if py.test is invoked with a `-m 'deep'` option or without the `-m 'not deep'` option.

## Where to put tests
Tests should be put in a directory called 'tests', a subdirectory of the area being tested.  The `Sefaria-Project/sefaria` directory has tests in `Sefaria-Project/sefaria/tests`.

## Writing Tests
Ideally, every unit of code should have tests written against it.  Some say that you should write the tests first, as a sort of documentation, and then write code to satisfy them.  We're in a gradual process of writing tests - as we change areas of code, we should write tests to make sure that our changes don't break current behavior.  If a test takes a long time to run, and much of the functionality is tested in other tests, the test function or class should be decorated with a 'deep' marker.  `@pytest.mark.deep`

Basic pytest tests use `assert` to check expected values against returned values.  

See the tests in `Sefaria-Project/sefaria/tests`, and use them as examples. 

# UnitTest
We use [UnitTest](https://docs.python.org/2/library/unittest.html) with some [Django classes](https://docs.djangoproject.com/en/1.4/topics/testing/), particularly `TestCase` and `Client` for API level testing.

## Running Tests
API tests currently are all located in the Reader app, in `sefaria/reader/tests.py`.  Tests are invoked from the command line using `python manage.py test reader`

# Frontend End-to-end Tests
Located in `/reader/browsertest`

In order to run frontend end-to-end tests, you will need to create a Sefaria user locally and set corresponding environment variables SEFARIA_TEST_USER and SEFARIA_TEST_PASS.  For example, for a Sefaria user named that was registered with the email "testy@yoyo.com" and password "abcde", you will need to set the following environment variables, either in your local BASH settings file or on the command line:

```
>>> export SEFARIA_TEST_USER="testy@yoyo.com"
>>> export SEFARIA_TEST_PASS="abcde"
```

You can write your testing class into `/reader/browsertest/basic_tests.py` and then use the `run_one_local.py` script to test it (on chrome).  The script takes the class name as its only arg.  For instance: `python run_one_local.py ClickVersionedSearchResultDesktop`

Remote tests are run with the `run_tests.py` script - soon to be automatically with the deploy flow, from test.sefaria.org.  

Some notes on [[Debugging Selenium Tests]]

# Frontend Unit and Integration Tests

We are currently using:

- [Jest](https://jestjs.io/) for general JS testing
- [React Testing Library](https://testing-library.com/docs/react-testing-library/intro) for React rendering / testing
- [Mock Service Worker](https://mswjs.io/docs/) for mocking API calls

## Running Tests

Tests are located in `/static/js/tests` and mocks are located in `/static/js/__mocks__`

Run tests with `npm run jest`



## Mocking API calls

Currently, any API call which is not mocked will cause a warning to print in the console. There are currently two different ways we are mocking APIs

* Manually. If this API is simple, it is easiest to mock it manually. Edit `/static/js/__mocks__/msw/handlers.js` and add a new handler for this API
* Large data response. Many of our APIs have large responses that are tedious to mock manually. The process for mocking these responses is:
  * Add URL path to `api_map` in `/scripts/generateApiData.py`
  * Start your local server or set SERVER to `'sefaria.org'`
  * `./run scripts/generateApiData.py`
  * If this is a completely new URL path, add it to `dataHandlerInputs` in `/static/js/__mocks__/msw/handlers.js`

If you need to override an existing handler in `handlers.js`, Include the following snippet in your test

```js
    server.use(<My handler>);
```

## Testing practices:

- Integration tests are generally more useful than unit tests. Don't stress about mocking everything; focus on getting the test to run in as natural an environment as possible
- Don't use snapshots. They are brittle and difficult to reason about if they fail.
- React Testing Library does not allow accessing components by CSS selector. Components can be accessed by role, display text, or test ID (among other more obscure methods). You can access a component by test ID by adding the attribute `data-testid=<My test Id>` to the component.

# Next Steps
* Integrate testing into our checkin and deployment flows. 


# Testing Standards

## Pure Functions
(and functions that behave like pure functions, given the stability of our data set)

Unit tests (py.test)

Tests should cover all categories of potential input

## Object Models

Model consistency tests (py.test)

For each model, on these actions, test for these results:

* Create
  * no error
  * normalization
  * validation
  * consistency
  * cascade
* Load/Read
  * no error
  * consistency
* Update
  * normalization
  * validation
  * cascade
* Destroy
  * complete removal
  * cascade 

## API GET endpoints
(UnitTest)

Similar to pure functions, test should cover all categories of potential request/response

## API POST endpoints
Model consistency tests (UnitTest)

Similar to model tests, API POST tests need to validate all intended consequences.  Additionally, APIs need to be tested against purposefully bad data. 

According to the API - test:

* Create
  * **rejection of bad data**
  * no error
  * normalization
  * validation
  * consistency
  * cascade
* Update
  * **rejection of bad data**
  * normalization
  * validation
  * cascade
* Destroy
  * **rejection of bad data**
  * complete removal
  * cascade 

## Frontend	
