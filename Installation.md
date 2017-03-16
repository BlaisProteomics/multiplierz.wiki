Multiplierz has been packaged to be as easy to install as possible.  To ensure that the MS file interface modules work correctly, however, please follow the directions below.

Multiplierz was developed for Python version 2.7, 64-bit.  Not all features will function in Python 2.6 or with 32-bit versions.  You must have [installed Python](https://www.python.org/) before installing the Multiplierz library.  (The [mzDesktop standalone environment](https://sourceforge.net/projects/multiplierz/), however, does not require a Python installation.)

### 1. Installing the Library

The easiest way to install the Multiplierz library is through the Python package manager, Pip.  First, download the pre-packaged Multiplierz wheel file from our [Sourceforge page](https://sourceforge.net/projects/multiplierz/files/multiplierz/multiplierz/) and run the following command (modifying the file path as appropriate):

    c:\Python27\scripts\pip install C:\path\to\downloads\directory\multiplierz-2.0-py2-none-any.whl

This will automatically install multiplierz along with the other Python libraries it requires in order to run.

Alternately, to install from source, [clone this repository to your computer](https://help.github.com/articles/cloning-a-repository/).  **Before installing the code**, install [matplotlib](http://matplotlib.org/) (if not previously installed) either via Pip or the [Python Windows extensions page](http://www.lfd.uci.edu/~gohlke/pythonlibs/); this library is required for Python to run, and presently due to limitations of the PyPi repository it will not install correctly through the automatic distutils request.  To install the code, navigate to your multiplierz repository and run the command:

    python setup.py install

