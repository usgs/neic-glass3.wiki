# Glass-Broker-App

Glass-broker-app is an implementation of the neic-glass3 libraries that reads input and configuration updates from a [HazDev Broker](https://github.com/usgs/hazdev-broker) topics, and writes output to a HazDev Broker topic. 

## Building

To build glass-broker-app, set the BUILD_GLASS-BROKER-APP option to true (1) in the cmake command or GUI.

## Configuration

An example configuration for glass-broker-app is available in the [glass-broker-app params directory](https://github.com/usgs/neic-glass3/tree/master/glass-broker-app/params) 

### GLASS3 Algorithm
For neic-glass3 algorithmic configuration, see [GLASS 3 Configuration](https://github.com/usgs/neic-glass3/blob/master/doc/GlassConfiguration.md).

## Running

To run glass-broker-app, use the following command: `glass-broker-app <configfile> [noconsole]` where `<configfile>` is the required path the the glass.d configuration file and `[noconsole]` is an optional command that when present suppresses all console messages from glass-broker-app.