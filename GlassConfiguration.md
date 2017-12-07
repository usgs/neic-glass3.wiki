# GLASS3 Algorithm Configuration

## Example
An example `glass_init.d` configuration file:
```json
{
  "Cmd": "Initialize",
  "HypoMax": 250,
  "PickMax": 10000,
  "SitePickMax": 30,
  "CorrelationMax": 1000,
  "Track": false,
  "PickDuplicateWindow": 2.5,
  "NumNucleationThreads": 5,
  "NumHypoThreads": 5,
  "WebBackgroundUpdate": true,
  "Params": {
      "Thresh": 0.5,
      "Nucleate": 10,
      "sdAssociate": 3.0,
      "expAffinity": 2.5,
      "avgDelta": 0.0,
      "avgSigma": 0.75,
      "dCutFactor": 5.0,
      "dCutPercentage": 0.8,
      "dCutMin": 30.0,
      "iCycleLimit": 25,
      "CorrelationTimeWindow": 2.5,
      "CorrelationDistanceWindow": 0.5,
      "CorrelationCancelAge": 900,
      "BeamMatchingAzimuthWindow" : 22.5,
      "ReportThresh": 0.5,
      "ReportCut":5
  },
  "DefaultNucleationPhase": {
      "PhaseName": "P",
      "TravFile": "./P.trv"
  },
  "AssociationPhases": [
      {
          "PhaseName": "P",
          "Range": [ 0, 0, 120, 180 ],
          "TravFile": "./P.trv"
      },
      {
          "PhaseName": "S",
          "Assoc": [ 10, 90 ],
          "TravFile": "./S.trv"
      },
      {
          "PhaseName": "PcP",
          "Range": [ 0, 0, 45 , 50],
          "TravFile": "./PcP.trv"
      },
      {
          "PhaseName": "PP",
          "Range": [ 90, 95, 175, 180 ],
          "TravFile": "./PP.trv"
      },
      {
          "PhaseName": "PKPab",
          "Range": [ 130, 132, 178, 180 ],
          "TravFile": "./PKPab.trv"
      },
      {
          "PhaseName": "PKPdf",
          "Range": [ 100, 114, 176, 180 ],
          "TravFile": "./PKPdf.trv"
      }
  ]
}
```
## General Configuration
These configuration parameters define overall glasscore variables.

* **HypoMax** - The maximum size of the detection hypocenter list. Once the maximum size is reached, glass will start expiring the oldest detections from this list as new detections are made.
* **PickMax** - The maximum size of the input pick list. Once the maximum size is reached, glass will start expiring the oldest picks from this list as new picks are received.
* **SitePickMax** - The maximum size of the per site pick list. This value is used for computational performance tuning.
* **CorrelationMax** - The maximum size of the input correlation list. Once the maximum size is reached, glass will start expiring the oldest correlations from this list as new correlations are received.
* **Track** - A mostly depreciated flag controlling whether tracking debug statements are logged. 
* **PickDuplicateWindow** - The time window (+/-) within which to consider a pick a duplicate of an existing pick from the same station.
* **NumNucleationThreads** - The number of nucleation/detection threads to run in glass.
* **NumHypoThreads** - The number of hypocenter location threads to run in glass.  In general this value should be equal to **NumNucleationThreads**.
* **WebBackgroundUpdate** - A flag indicating whether to process station updates to grids on a background thread.
 
## Nucleation Parameters
These configuration parameters define and control glasscore nucleation and association.
* **Thresh** - The default viability threshold needed to exceed for a nucleation to be successful. This value can be overridden in a detection grid (Web) if provided as part of a specific [grid configuration](https://github.com/usgs/neic-glass3/wiki/GridConfiguration).
* **Nucleate** - The default number of data that need to be gathered to trigger the nucleation of an event. This value can be overridden in a detection grid (Web) if provided as part of a specific [grid configuration](https://github.com/usgs/neic-glass3/wiki/GridConfiguration).
* **sdAssociate** - The standard deviation cutoff used for associating a pick with a hypocenter.
* **expAffinity** - The exponential factor used when calculating the affinity of a pick with a hypocenter.
* **avgDelta** - The average station distance in degrees.  Used as the defining value for a taper compensate for station density.
* **avgSigma** - The exponent of the gaussian weighting kernel in degrees.  It is used to compensate for station density.
* **dCutFactor** - The distance factor used in calculating a hypocenter's association distance cutoff.
* **dCutPercentage** - The percentage used to calculate a hypocenter's association distance cutoff.
* **dCutMin** - The hypocenter's minimum association distance cutoff.
* **iCycleLimit** - The maximum number of processing cycles a hypocenter can run without having new data associated.
* **CorrelationTimeWindow** - The time window (+/-) used to check for duplicate correlations and to associate a correlation with an existing hypocenter.
* **CorrelationDistanceWindow** - The distance window (+/-) used to check for duplicate correlations and to associate a correlation with an existing hypocenter.
* **CorrelationCancelAge** - The minimum age of a correlations before allowing a hypocenter to cancel.
* **ReportThresh** The viability threshold needed to exceed to report a hypocenter.
* **ReportCut** The default number of data that need to be associated to report a hypocenter.

## DefaultNucleationPhase
This parameter defines the default nucleation phase for glass. This value can be overridden in a detection grid (Web) if provided as part of a specific [grid configuration].
* **PhaseName** - The name of the default nucleation phase
* **TravFile** - The path to the travel-time lookup file for the default nucleation phase.

## Association Phases
A list of phases to use for association.
* **PhaseName** - The name of the association phase
* **Assoc** - The association range [Minimum, Maximum] for this phase.  Mutually exclusive with **Range**
* **Range** - The association taper [Start, RampUpEnd, RampDownStart, End] for this association phase.  Mutually exclusive with **Assoc**
* **TravFile** - The path to the travel-time lookup file for the association phase.
## Grid Configuration

See [Grid Configuration](https://github.com/usgs/neic-glass3/wiki/GridConfiguration).