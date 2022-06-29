**Materialization of Agency Settings**

Agency booking settings are stored in a class:

**AgencyAccommodationBookingSettings**

```
bool IsSupplierVisible
bool IsDirectContractFlagVisible
AprMode AprMode
PassedDeadlineOffersMode PassedDeadlineOffersMode
int CustomDeadlineShift
```

If an agency has no settings and the root agency has no settings then the defaults are used

```
IsSupplierVisible: false
IsDirectContractVisible: false
AprMode: (0) Hide
PassedDeadlineOffersMode: (0) Hide
CustomDeadlineShift: 0
```

If the agency or root agency has settings, then we materialize them:

We load settings of a root agency and an agency. Then verify booleans IsSupplierVisible and IsDirectContractFlagVisible. 
If the agency has these booleans set to true, when root agency has these set to false, then the result will be false.

Then AprMode and PassedDeadlineOffersMode are verified. If agency has AprMode = 3, when root agency has AprMode = 2, then the result will be 2.
If an agency has PassedDeadlineOffersMode = 2, when a root agency has PassedDeadlineOffersMode = 1, then the result will be 1.

If agency has aprMode = null, passedDeadlineOffersMode = null, then the settings are taken from root agency.

**Materialization of agent settings**

Agent booking settings are stored in a class:

**AgentAccommodationBookingSettings**

```
bool IsSupplierVisible
bool IsDirectContractFlagVisible
AprMode AprMode
PassedDeadlineOffersMode PassedDeadlineOffersMode
int CustomDeadlineShift
SearchFilters AdditionalSearchFilters

```

First, we take materialized settings of the agency and use them, if the agent has no settings.

If the agent has settings, then we additionally validate each setting according to the rules above.

Additionally, we can set SearchFilters which will be applied automatically to all search queries for this agent.

They are stored in EdoContracts.Enums.SearchFilters. They can have the following values and can be combined with each other.

```
AvailableOnly
AvailableWeighted
BestPrice
BestContract
BestRoomPlans
ExcludeNonRefundable
ExcludeDynamic
BestArrangement
DirectContractsOnly
```