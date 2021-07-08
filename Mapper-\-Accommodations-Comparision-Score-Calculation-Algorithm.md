*Accommodations can be compared if they are in one country, and accommodation located in `0.01DD` radius.*

### Algorithm for commparision use the following accommodations data:
* `Name` - max score `2`
* `Address` - max score `1`
* `Raiting` - max score `0.5`
* `Contact Info` - max score `0.5`

Accommodations are considered:
* `Not Matched` if score `< 1.5`
* `Uncertain` if score `>= 1.5` and `< 3`
* `Matched` if score `>= 3`

If accommodations names are fully equal, than accommodations considered as `Matched`. Else calculated each data score and gets the sum of them, this score will be the final score.
