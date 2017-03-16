mzSearch allows programmatic access to three popular database search engines for peptide identification; [Mascot](http://www.matrixscience.com/), [Comet](http://comet-ms.sourceforge.net/), and [X! Tandem](http://www.thegpm.org/tandem/).  The search interface allows the use of saved parameter files for each search engine, as well as in-program modification of parameters.  All search results are converted to tabular data, able to be manipulated by mzReport or further annotated/processed by routines such as [Pep2Gene](https://github.com/MaxAlex/multiplierz/wiki/mzTools) or [FDR analysis](https://github.com/MaxAlex/multiplierz/wiki/post_process).

### Configuration

Before you can use mzSearch, you must edit the Multiplierz settings to indicate the location of the server (in the case of Mascot) or executable (in the case of Comet or Tandem) to use.  The settings file is located at `C:\Users\<Your Username>\.multiplirez\settings.txt`.

## Search Instances

All three engines are accessed through search objects, which store parameter data and which can trigger search runs:

    multiplierz.mzSearch.MascotSearch
    multiplierz.mzSearch.CometSearch
    multiplierz.mzSearch.TandemSearch

A simple example of use, using the MascotSearch interface (CometSearch and TandemSearch work identically):

    from multiplierz.mzSearch import MascotSearch
    searcher = MascotSearch('C:\Path\To\Parameter\File')
    psm_report = searcher.run_search('C:\Path\To\Data\File')

`psm_report` is now the path of an automatically generated tabular data file (usually an Excel-format file) containing the Peptide Spectral Matches (PSMs) found by the Mascot search.  Also note that Mascot in particular has a security feature, which if enabled requires that a valid username and password be submitted with the call to `.run_search()`:

    psm_report = searcher.run_search('C:\Path\To\Data\File', username = 'Bob', password = 'very_secure_passw0rd')

Search parameters are accessible and settable through lookup syntax, and changes to parameter files can be written back to disk.  The title of a given parameter is typically the name of the parameter in the source parameter format, e.g.;

    searcher = CometSearch('C:\Path\To\Parameter\File.xml') # Comet-format parameter file.
    tolerance_value = searcher['fragment_bin_tol']
    searcher['minimum_peaks'] = 20
    searcher.write('C:\Path\To\Updated\Parameter\File.xml')

Documentation on the [Comet](http://comet-ms.sourceforge.net/) and [X! Tandem](http://www.thegpm.org/tandem/) parameter file formats can be found on their respective websites. 

