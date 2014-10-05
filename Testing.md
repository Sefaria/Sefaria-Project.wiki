There are two testing suites at work in the Sefaria code, pytest for unit tests, and standard UnitTest, with some Django tools, for request/response level API tests. 

# Pytest
We're using [pytest]( http://pytest.org) for [unit testing](http://en.wikipedia.org/wiki/Unit_testing).

## Running Tests
To run tests: from the `Sefaria-Project` directory, run `py.test -m 'not deep'`.  Pytest will discover tests in any subdirectory of the application.  It will run the tests, and give detailed information about any test failure.  There are a handful of tests that are particularly long running.  These are marked as 'deep' tests, and are only run if py.test is invoked with a `-m 'deep'` option or without the `-m 'not deep'` option.

## Where to put tests
Tests should be put in a directory called 'tests', a subdirectory of the area being tested.  The `Sefaria-Project/sefaria` directory has tests in `Sefaria-Project/sefaria/tests`.

## Writing Tests
Ideally, every unit of code should have tests written against it.  Some say that you should write the tests first, as a sort of documentation, and then write code to satisfy them.  We're in a gradual process of writing tests - as we change areas of code, we should write tests to make sure that our changes don't break current behavior.  If a test takes a long time to run, and much of the functionality is tested in other tests, the test function or class should be decorated with a 'deep' marker.  `@pytest.mark.deep`

Basic pytest tests use `assert` to check expected values against returned values.  

See the tests in `Sefaria-Project/sefaria/tests`, and use them as examples. 

## Next Steps
* Integrate testing into our checkin and deployment flows. 