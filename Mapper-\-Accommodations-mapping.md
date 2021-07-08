### The purpose of this step is:

* Merge accommodations from different suppliers
* Have unique(ideally) accommodations with according htId - s.
* Find similar accommodatations and store, for the future data analysis and manual merging.

*Accommodations mapping must be run periodically - always to have in mapper changed data in supplier side.*

### Mapping modes

* `Full Mapping` - mapping all raw accommodations. This mode needed, when comparison algorithm is changing.
* `Incremental Mapping` - mapping only changed accommodations from supplier side.

### Mapping description in general

* Mapping work for each provider separately
* For mapping we get raw accommodations of specified supplier and compare with already formed accommoadions with unique htId-s.
* For each raw accommodation we find nearest ht accommodations (in the same country and with nearest coordinates)
* Calculate [Comparision Score](https://github.com/happy-travel/docs/wiki/Mapper-%5C-Accommodations-Comparision-Score-Calculation-Algorithm) between selected raw accommodation each nearest accommodation
* Find accommodation with largest score
* If score corresponds `Match` score range, add supplier accommodation Code to ht accommodation - this means match accommodations
* If score corresponds `Uncertain Match` score range, add this information to `UncertainMatches` and add new accommodation, or check if exists this accommodation - ignore.
* If score corresponds `Not Match` score add new accommodation, or check if exists this accommodation - ignore.

