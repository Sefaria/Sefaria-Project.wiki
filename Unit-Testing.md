# Pytest
We're using [pytest]( http://pytest.org) for [unit testing](http://en.wikipedia.org/wiki/Unit_testing).

## Running Tests
To run tests: from the `Sefaria-Project` directory, run `py.test`.  Pytest will discover tests in any subdirectory of the application.  It will run the tests, and give detailed information about any test failure.

## Where to put tests
Tests should be put in a directory called 'tests', a subdirectory of the area being tested. Currently, the `Sefaria-Project/sefaria` directory has tests in `Sefaria-Project/sefaria/tests`

## Writing Tests
Ideally, every unit of code should have tests written against it.  Some say that you should write the tests first, as a sort of documentation, and then write code to satisfy them.  We're in a gradual process of writing tests - as we change areas of code, we should write tests to make sure that our changes don't break current behavior. 

Basic tests use `assert` to check expected values against returned values.  

See the tests in `Sefaria-Project/sefaria/tests`, and use them as examples for your tests. 

## Next Steps
* Integrate testing into our checkin and deployment flows. 