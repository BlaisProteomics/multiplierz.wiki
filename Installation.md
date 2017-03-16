Multiplierz has been packaged to be as easy to install as possible.  To ensure that the MS file interface modules work correctly, however, please follow the directions below.

Multiplierz was developed for Python version 2.7, 64-bit.  Not all features will function in Python 2.6 or with 32-bit versions.  You must have [installed Python](https://www.python.org/) before installing the Multiplierz library.  (The [mzDesktop standalone environment](https://sourceforge.net/projects/multiplierz/), however, does not require a Python installation.)

### 1. Installing the Library

The easiest way to install the Multiplierz library is through the Python package manager, Pip.  First, download the pre-packaged Multiplierz wheel file from our [Sourceforge page](https://sourceforge.net/projects/multiplierz/files/multiplierz/multiplierz/) and run the following command (modifying the file path as appropriate):

    c:\Python27\scripts\pip install C:\path\to\downloads\directory\multiplierz-2.0-py2-none-any.whl

This will automatically install multiplierz along with the other Python libraries it requires in order to run.

Alternately, to install from source, [clone this repository to your computer](https://help.github.com/articles/cloning-a-repository/).  **Before installing the code**, install [matplotlib](http://matplotlib.org/) (if not previously installed) either via Pip or the [Python Windows extensions page](http://www.lfd.uci.edu/~gohlke/pythonlibs/); this library is required for Python to run, and presently due to limitations of the PyPi repository it will not install correctly through the automatic distutils request.  To install the code, navigate to your multiplierz repository and run the command:

    python setup.py install

After installing via either method, check that multiplierz installed successfully by running Python in console mode and executing

    import multiplierz

This will also initialize the multiplierz data directory, used to store settings files and persistent data.

### 2. Activating the MS Data Access Modules

Instrument data file access through [mzAPI](https://github.com/MaxAlex/multiplierz/wiki/mzAPI) relies on several pre-compiled link library modules kindly provided by the instrument manufacturers.  These modules need to be registered with the Windows OS in order to function.  For easy installation, the steps of this process have been encapsulated into a Python function included with Multiplierz.

**Important Note:**  If you have already installed non-vendor software which uses the AB Sciex Clearcore library or the Agilent MassHunter library, consider uninstalling these modules through the provided uninstall utilities before proceeding.  Pre-existing installations may cause the modules required by Multiplierz to not install correctly.

[Open an administrator command prompt](https://technet.microsoft.com/en-us/library/cc947813(v=ws.10).aspx) and run Python in console mode.  Execute the following commands:

    from multiplierz.mzAPI.management import registerInterfaces
    registerInterfaces()

Multiplierz will display a chart showing the status of each data format interface, and/or prompt for what additional steps are required to activate interfaces that aren't working.

### 3. Configure Multiplierz

When you first run Multiplierz, it will initialize a settings file that saves default information for searches and other utilities.  This file is unique for each user profile on the computer, so that different users on, e.g., a central bioinformatics server can maintain their own settings.  The settings file is located at:

    C:\Users\<Username>\.multiplierz\settings.txt

Of particular interest are the 'comet directory', 'xtandem directory', and 'mascot server' parameters; these tell [mzSearch](https://github.com/MaxAlex/multiplierz/wiki/mzSearch) where to find the respective search engines.  