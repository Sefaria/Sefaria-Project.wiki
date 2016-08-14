# Working with Sefaria 
There are two primary ways to interact with Sefaria, through the API and through the Python code. 

## API
With the API, you can requests data with GET requests, and change data with POST requests. The API is reasonably well (but not completely) documented in the [[API Documentation]].  In the codebase, URL mapping for API methods are defined at the top of [/sefaria/urls.py](https://github.com/Sefaria/Sefaria-Project/blob/master/sefaria/urls.py) and are generally implemented in [/reader/views.py](https://github.com/Sefaria/Sefaria-Project/blob/master/reader/views.py) and have names that end in `_api`. 

A common use of the write API for a developer is to post a new text.  This involves posting a new [Index record](https://github.com/Sefaria/Sefaria-Project/wiki/Index-Records-for-Simple-%26-Complex-Texts) using the `/api/v2/raw/index` endpoint, and then a new text record using the `api/texts` endpoint.  

## Python Code
The other way to interact with Sefaria is through Python code. Using python code is always faster than using the API, but can only be done with shell access to the server that you're working on.  

### Scripts
Python scripts generally load the Sefaria code base with `from sefaria.model import *`.  That loads the most commonly used classes and methods.  See [the sefaria.model init.py](https://github.com/Sefaria/Sefaria-Project/blob/master/sefaria/model/__init__.py) for exactly what symbols become available with that import. The most commonly used classes of the code base are [documented here](http://sefaria-project.readthedocs.org/en/latest/).

### Command Line Interface
For convenience, there is a [[Command Line Interface]] script, which sets the appropriate environment variables and imports `sefaria.model`.  The command line interface can be executed from the `Sefaria-Project` directory with `cli -i`

# 5 Projects to get you coding on Sefaria

### 1. Parse a simple text and post it to the site with the API.
[[Index Records for Simple & Complex Texts]]

### 2. Parse a complex text and save it to the site via Python. 
[[Index Records for Simple & Complex Texts]]

### 3. Extract a link set from a text and save it to our database.

### 4. Ask a question that spans our whole corpus.

### 5. Build an AI that can make informed halakhic rulings.