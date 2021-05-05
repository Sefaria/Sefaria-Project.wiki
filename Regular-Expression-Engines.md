Python's native regular expression engine uses Perl style regular expressions that can not be compiled to fast [DFA](http://en.wikipedia.org/wiki/Deterministic_finite_automaton)s.  For regular expressions that don't use Perl style extensions (like look-behinds) the [re2 library](https://code.google.com/p/re2) and its [Python wrapper](https://github.com/axiak/pyre2) can produce code that runs about 100 times faster.  Sefaria uses this library for compiling the regular expression that finds book titles in text.  If 're2' isn't installed on the system, the code will fall back to using the built in 're' module. 

# Installing re2
As of 2021, this has gotten a lot easier. 

On MacOS:

```
brew install re2
pip3 install pyre2
```

On Linux:

```
apt install libre2-dev
pip3 install pyre2
```

Instructions are still below, for other platforms, or in case of trouble.


***

To install the python re2 engine, you will need to install the Python development headers and install a build environment with g++, then install Google's re2, and the python re2 wrapper.

**Linux**:  Use your package manager to install - e.g. `sudo apt-get install python-dev; sudo apt-get install build-essential`

**Mac OS**: You'll likely need to install the [Xcode dev tools](https://itunes.apple.com/us/app/xcode/id497799835?ls=1&mt=12).

**Windows**: ???

## Google's re2
Compile and install Google's re2 code (https://github.com/google/re2/wiki/Install) with the following:

```
git clone https://github.com/google/re2.git
cd re2
make test
make install
make testinstall
``` 

### Pthread Errors
Some systems see pthread errors during compilation. 
If you see this error, change the following in Makefile:
`LDFLAGS?=-lpthread`
In this case, you can ignore the errors in `make testinstall`

## Python re2 wrappers 
Compile and install pyre2 from the repository (https://github.com/axiak/pyre2). The version installable by PIP is out of date, as of this writing. 

```
git clone git://github.com/axiak/pyre2.git
cd pyre2
sudo python setup.py install  # If using a virtualenv, don't use sudo
```
Alternatively, one can install using pip and the git repository:
```
pip3 install https://github.com/andreasvc/pyre2/archive/master.zip
```