   ### Ht Accommodations can be deactivated by the following reasons:

* `InvalidCoordinates` - when coordinates of supplier accommodation are empty or not in valid range.
* `InvalidName` - when name of supplier accommodation is empty or in not valid format.
* `DuplicateInOneSupplier` - when on mapping process we find two same accommodations from one supplier.
* `MatchingWithOther` - when on mapping, comparision algorithm find, that two existing accommodations are the same, one of them needed to deactivate or when manually accommodations marked as matched.
* `DeactivatedOnSupplier` - when accommodation is deactivated on supplier side.