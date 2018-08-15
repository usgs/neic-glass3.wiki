# Welcome to the neic-glass3 wiki!

Please note that this wiki is **Under Construction** and not all pages have been completed yet.

## Overview
The third generation GLobal ASSociation algorithm (or GLASS3) is an earthquake event detection and association algorithm.  This algorithm converts a time series of seismic waveform phase arrival times, back-azimuth estimates,  and correlation detections into a catalog of earthquake detections. GLASS3 nucleates detections via a in-memory graph database, a Bayesian affinity function, and a synthetic annealing function. Once a seismic event is found, GLASS3 associates other available data with the seismic event using Bayesian multivariate probability density estimation, affinity statistics, and waveform phase travel-time table lookups. 

## Design
![Glass Design](https://github.com/usgs/neic-glass3/raw/master/glass3-design.png)

GLASS3 is designed around the core association and nucleation libraries (glasscore).  All communication with the core libraries is by JSON formatted messages or interfaces. It is the purpose of the process library to monitor the input interface for new data, send data to glasscore, dispatch queries to the station lookup interface, and to pass results to the output interface.  The config library is used to parse the configuration for the libraries.

The util and logger libraries are support libraries used by the others for various functions, logging, and message formatting.

Various external libraries, including SuperEasyJSON, RapidJSON, spdlog, librdkafka, etc., are stored in the lib directory.
 
## Application Documentation
* [Glass-App](https://github.com/usgs/neic-glass3/wiki/GlassApp)
* [Glass-Broker-App](https://github.com/usgs/neic-glass3/wiki/GlassBrokerApp)
* [Gen-Travel-Times-App](https://github.com/usgs/neic-glass3/wiki/GenTravelTimesApp)

## DOxygen Library Documentation

* [GlassCore](https://usgs.github.io/neic-glass3/glasscore/html/annotated.html)
* [Output](https://usgs.github.io/neic-glass3/output/html/annotated.html)
* [Input](https://usgs.github.io/neic-glass3/input/html/annotated.html)
* [Parse](https://usgs.github.io/neic-glass3/parse/html/annotated.html)
* [Process](https://usgs.github.io/neic-glass3/process/html/annotated.html)
* [Util](https://usgs.github.io/neic-glass3/util/html/annotated.html)

## External Libraries
* GLASS3 utilizes [rapidjson](https://github.com/miloyip/rapidjson)
to format, parse, and write JSON.  A copy of rapidjson is included in
this project.
* The glass core library utilizes [SuperEasyJSON](https://sourceforge.net/projects/supereasyjson/)
to format, parse, and write JSON.  A copy of SuperEasyJSON is included in
this project.
* GLASS3 uses uuid on linux for unique identifiers, this package may need to be
installed via the `sudo yum install libuuid libuuid-devel` command.
* GLASS3 uses the [earthquake-detection-formats](https://github.com/usgs/earthquake-detection-formats)
library for input and output formatting. A copy of earthquake-detection-formats is
downloaded as part of the build.
* GLASS3 optionally uses the [hazdev-broker](https://github.com/usgs/hazdev-broker)
library for input and output processing. A copy of hazdev-broker is
downloaded as part of the build.
* GLASS3 optionally uses the [librdkafka](https://github.com/edenhill/librdkafka)
library for input and output processing. A copy of librdkafka is included in
this project.
* GLASS3 optionally uses [doxygen](http://www.stack.nl/~dimitri/doxygen/) for
documentation generation.  A copy of doxygen is optionally downloaded as part of
the build.
* GLASS3 optionally uses [cpplint](https://github.com/google/styleguide/tree/gh-pages/cpplint)
to check coding style. A copy of cpplint is included in this project.
* GLASS3 optionally uses [cppcheck](http://cppcheck.sourceforge.net/)
for static code analysis.
* GLASS3 optionally uses [googletest](https://github.com/google/googletest) for
unit testing.  A copy of googletest is optionally downloaded as part of the
build.
* GLASS3 optionally uses lcov/gcov for code coverage analysis.

## Formats
GLASS3 supports several input and output formats.  Glass uses the [earthquake-detection-formats](https://github.com/usgs/earthquake-detection-formats) library for formatting (except the legacy formats).

### Supported input formats:
* [Pick Format](https://github.com/usgs/earthquake-detection-formats/blob/master/format-docs/Pick.md)
* [Correlation Format](https://github.com/usgs/earthquake-detection-formats/blob/master/format-docs/Correlation.md)
* [Detection Format](https://github.com/usgs/earthquake-detection-formats/blob/master/format-docs/Detection.md)
* [Station Info Format](https://github.com/usgs/earthquake-detection-formats/blob/master/format-docs/StationInfo.md)
* [Station Info List Format](https://github.com/usgs/neic-glass3/blob/master/doc/internal-formats/StationInfoList.md)

### Internal formats:
* [Event Format](https://github.com/usgs/neic-glass3/blob/master/doc/internal-formats/Event.md)
* [Cancel Format](https://github.com/usgs/neic-glass3/blob/master/doc/internal-formats/Cancel.md)
* [Expire Format](https://github.com/usgs/neic-glass3/blob/master/doc/internal-formats/Expire.md)
* [Hypo Format](https://github.com/usgs/neic-glass3/blob/master/doc/internal-formats/Hypo.md)
* [Site Lookup Format](https://github.com/usgs/neic-glass3/blob/master/doc/internal-formats/SiteLookup.md)
* [Site List Format](https://github.com/usgs/neic-glass3/blob/master/doc/internal-formats/SiteList.md)
* [Request Hypo Format](https://github.com/usgs/neic-glass3/blob/master/doc/internal-formats/ReqHypo.md)
* [Request Site List Format](https://github.com/usgs/neic-glass3/blob/master/doc/internal-formats/ReqSiteList.md)

### Supported output formats:
* [Detection Format](https://github.com/usgs/earthquake-detection-formats/blob/master/format-docs/Detection.md)
* [Retraction Format](https://github.com/usgs/earthquake-detection-formats/blob/master/format-docs/Retract.md)
* [Station Info Request Format](https://github.com/usgs/earthquake-detection-formats/blob/master/format-docs/StationInfoRequest.md)



### Legacy testing formats:
* globalpick - A space delimited seismic arrival time pick format used at the NEIC.
* ccdata - A space delimited cross-correlation pick/detection format used by a prototype cross-correlation algorithm being developed at the NEIC. 

## Building
The steps to get and build GLASS3 using CMake are as follows:

1. Clone neic-glass3.
2. Open a command window and change directories to neic-glass3
3. Make a build directory `mkdir build`
4. Make a distribution directory `mkdir dist`
5. Change to the build directory `cd build`
6. Run the the appropriate CMake command:<br>
a. `cmake .. -DCMAKE_INSTALL_PREFIX=../dist -DRAPIDJSON_PATH=../lib/rapidjson -DBUILD_GLASS-APP=0`
to build just the glass core libraries <br>
b. `cmake .. -DCMAKE_INSTALL_PREFIX=../dist -DRAPIDJSON_PATH=../lib/rapidjson`
to build the glass core libraries and glass-app application. <br>
c. `cmake .. -DCMAKE_INSTALL_PREFIX=../dist -DRAPIDJSON_PATH=../lib/rapidjson -DBUILD_GEN-TRAVELTMES-APP=1`
to build the glass core libraries, glass-app, and gen-traveltimes-app applications. <br>
d. `cmake .. -DCMAKE_INSTALL_PREFIX=../dist -DRAPIDJSON_PATH=../lib/rapidjson -DBUILD_GLASS-BROKER-APP=1 -DLIBRDKAFKA_C_LIB=/usr/local/lib/librdkafka.a -DLIBRDKAFKA_CPP_LIB=/usr/local/lib/librdkafka++.a -DLIBRDKAFKA_PATH=/usr/local/include/librdkafka`
to build the glass core libraries, glass-app, and glass-broker-app applications. <br>**NOTE:** Requires that librdkafa be built and installed.
7. If you are on a \*nix system, you should now see a Makefile in the current
directory.  Just type 'make' to build the glass libraries and desired applcations.  
8. If you are on Windows and have Visual Studio installed, a `Glass.sln` file
and several `.vcproj` files will be created.  You can then build them using
Visual Studio.  
9. Note that for \*nix you must generate seperate build directories for x86 vs
x64 compilation specifying the appropriate generator `cmake -G <generator> ..`.

Note that example configuration files are included in the project, including an example station list file. Input  data examples are included in testdata. 

## Configuration
See [GLASS3 Configuration](https://github.com/usgs/neic-glass3/blob/master/doc/GlassConfiguration.md) for help in configuring GLASS3.

## Backlog
* [Issues](https://github.com/usgs/neic-glass3/issues)

