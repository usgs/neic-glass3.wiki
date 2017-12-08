# GLASS 3 Detection Grid configuration
GLASS 3 uses detection grids (or webs) of nodes to nucleate detections. In general, there are two types of grids, Regional/Local grids, and Global grids.

## General Paramters
These configuration parameters are common to all GLASS 3 Detection grids.

* **Name** - The name of this detection grid
* **Thresh** - The viability threshold needed to exceed for a nucleation in a grid to be successful.  Overrides the default **Thresh** in [Nucleation Parameters](https://github.com/usgs/neic-glass3/wiki/GlassConfiguration#nucleation-parameters)
* **Nucleate** - The default number of data that need to be gathered for a nucleation in a grid to be successful.  Overrides the default **Nucleate** in [Nucleation Parameters](https://github.com/usgs/neic-glass3/wiki/GlassConfiguration#nucleation-parameters)
* **Detect** - The number of closest stations to each detection node to use in a grid.
* **NucleationPhases** - The one or two phases to use for nucleation in a grid
	* **Phase1** - The primary nucleation phase for a grid
		* **PhaseName** - The name of the primary nucleation phase
		* **TravFile** - The path to the travel-time lookup file for the primary nucleation phase.
	* **Phase2** - The optional secondary nucleation phase for a grid
		* **PhaseName** - The name of the secondary nucleation phase
		* **TravFile** - The path to the travel-time lookup file for the secondary nucleation phase.
* **Nets** - A list of network codes to filter the stations available to a grid.
* **Z** - The list of depth layers for a grid
* **Resolution** - The inter-node resolution (or spacing) for a grid.
* **SaveGrid** - A flag indicating whether to save the grid node locations to a file for evaluation.

## Regional / Local Grid
This is a detection grid designed to cover some regional or local area of interest, with the provided depth layers. 
### Example:
```json
{
	"Cmd": "Grid",
	"Name": "Oklahoma",
	"Thresh": 0.5,
	"Nucleate": 6,
	"Detect": 10,
	"NucleationPhases":{
	    "Phase1": {
      		"PhaseName": "P",
      		"TravFile": "./P.trv"
  		},
	    "Phase2": {
      		"PhaseName": "S",
      		"TravFile": "./S.trv"
  		}
	},
	"Nets": ["OK", "US", "N4"],
	"Lat": 36.0,
	"Lon": -97.5,
	"Z": [ 10.0 ],
	"Resolution": 25.0,
	"Rows": 51,
	"Cols": 51,
	"SaveGrid":true
}
```
### Parameters
These parameters are specific to Regional / Local Grids.
* **Lat** - The latitude of the center point of this detection grid
* **Lon** - The longitude of the center point of this detection grid
* **Rows** - The number of rows (height) of this detection grid in nodes.
* **Cols** - The number of columns (width) of this detection grid in nodes. 

## Global Grid
This is a detection grid that is designed to cover the globe with equally spaced detection nodes at the provided depth layers.
### Example
```json
{
	"Cmd": "Global",
	"Name": "Global",
	"Thresh": 0.5,
	"Nucleate": 6,
	"Detect": 24,
	"NucleationPhases":
	{
		"Phase1":
		{
			"PhaseName": "P",
			"TravFile": "./params/P.trv"
		},
		"Phase2":
		{
			"PhaseName": "S",
			"TravFile": "./params/S.trv"
		}
	},
	"Nets": ["IU", "US", "II", "CU", "G", "GE", "IM", "IC", "GT", "C", "AU", "MX", "AT"],
	"Z": [10.0, 30.0, 50.0, 100.0, 200.0, 300.0, 400.0, 500.0, 600.0, 750.0],
	"Resolution": 100.0,
	"SaveGrid":false	
}
```