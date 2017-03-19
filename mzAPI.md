mzAPI is a unified interface into a variety of machine-native data formats (as well as the general-purpose XML format mzML), allowing code to directly access unprocessed MS data while remaining cross-instrument compatible.  The principles and motivations behind mzAPI are detailed in [this publication](http://www.nature.com/nmeth/journal/v6/n4/full/nmeth0409-240.html), although some details of the interface have changed since then.

Due to the limitations or particular capabilities of different instruments, additional functions are available with some formats; see the help page for each format for a description of format-specific methods.


***

### Installation\Troubleshooting Note

The mzAPI interface relies on several proprietary code modules kindly provided by the instrument manufacturers.  Installation of these modules requires special steps beyond the standard Python package installation procedure; to make setup as easy as possible, most of these steps have been encapsulated in a module included with mzAPI, which is to be run as part of [installation](https://github.com/MaxAlex/multiplierz/wiki/Installation).  If you find that mzAPI is failing to work with a supported format, the first troubleshooting step should be to re-run the registerInterfaces() function.

Open an elevated command prompt (in most versions of Windows, this can be done by right-clicking the Terminal icon and selecting "Run as Administrator") and execute the following two commands in a Python console:

	from multiplierz.mzAPI.management import registerInterfaces
	registerInterfaces()

The routine should display a readout describing the status of the mzAPI interface modules, and possibly additional steps that need to be taken to enable certain formats.

***

## mzFile

The core of mzAPI is the mzFile object; this is used to open a data file, and provides all the interface functionality available to the file type used.

	from multiplierz.mzAPI import mzFile
	data = mzFile(r'C:\path\to\my\data\file')

The `data` variable now provides access to all the methods described below.  mzFile automatically detects the file type (by looking at the file extension, such as '.raw' or '.mzml'), so opening `mzFile('foo.raw')` will open a Thermo RAW File mode mzFile object, where as opening `mzFile('foo.mzml')` will open an mzML access object.  File extensions are not case-sensitive.

### Basic Functions

The following functions are available to all formats.

* `mzFile.scan(target_scan)`
	Returns an MS spectrum, according to the specified scan number.  Scan numbering differs depending on the file 	format and instrument methods used to collect the data; it is always in sequential order of scan time.  The 	spectrum is returned as a list of (mz, intensity) pairs.
	
	IMPORTANT NOTE: Usually, target_scan should be an integer.  When opening some formats (notably, Thermo RAW files), 		target_scan can *also* be a floating-point value, in which case it is interpreted as a retention time.  This has 	the unfortunate side-effect that `data.scan(50)` and `data.scan(50.0)` may refer to different scans.

* `mzFile.xic(start_time, stop_time, start_mz, stop_mz)`:
	Returns an eXtracted Ion Chromatogram over the data.  Time and MZ limits may be specified for most formats 	(excepting mzML, at present) or omitted to generate the Total Ion Chromatogram over the entire data range.  The XIC 	is returned as a list of (time, intensity) pairs.

* `mzFile.scan_info(start_time, stop_time, start_mz, stop_mz)`:
Generates a list of available scans in the file.  Time and MZ limits may be omitted to return info on all scans.  The return value is a list of (time, mz, scan number, scan level, scan mode) tuples.

* `mzFile.scan_time_from_scan_name(scan)` and `mzFile.scan_from_time(scan)`:
Synonymous functions, which return the time of a scan specified by its scan number.

* `mzFile.scan_name_from_scan_time(time)` and `mzFile.time_from_scan(scan)`:
Synonymous functions, which return the scan number corresponding to the specified time.  When there is no exact match, the closest scan is selected, if applicable.

* `mzFile.scan_range()`:
Returns the scan numbers of the first and last scans in the file.

* `mzFile.time_range()`:
Returns the first and last time value stored in the file.

