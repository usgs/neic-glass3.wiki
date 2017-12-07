# GLASS 3 Detection Grid configuration

## Regional / Local Grid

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
* **Name** - The name of this detection grid
* **Thresh** - The viability threshold needed to exceed for a nucleation in this grid to be successful.  Overrides the default **Thresh** in [Nucleation Parameters](https://github.com/usgs/neic-glass3/wiki/GlassConfiguration#nucleation-parameters)
* **Nucleate** - The default number of data that need to be gathered for a nucleation in this grid to be successful.  Overrides the default **Nucleate** in [Nucleation Parameters](https://github.com/usgs/neic-glass3/wiki/GlassConfiguration#nucleation-parameters)
* **Detect** - The number of closest stations to each detection node to use in this grid.



## Global Grid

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
	"Z": [
		10.0,
		30.0,
		50.0,
		100.0,
		200.0,
		300.0,
		400.0,
		500.0,
		600.0,
		750.0
	],
	"Resolution": 100.0,
	"SaveGrid":false	
}
```

### Parameters