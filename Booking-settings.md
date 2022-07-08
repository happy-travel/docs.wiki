## Types of contracts

Before explaining the settings, we need to introduce type of contracts.

`NotSpecified` is set automatically to every new agency. 

Other types of contracts are set by the office and are depended on the agreement made with a specific agency.

`OfflineOrCreditCardPayments` means that the agency can pay by credit card or offline (e.g. wire transfer)

`CreditCardPayments` means that the agency can pay by credit card only

`VirtualAccountOrCreditCardPayments` means that the agency can pay by credit card and from virtual account in the system

## Booking Settings

**AprMode**

Short for Advanced Purchase Rate Mode.
There are two kinds of bookings:

1) **Regular**. Must be paid before deadline. This means that you can book it now and pay later.

2) **Advanced Purchase**. Must be paid **immediately**. This means that you can book it now and must pay now.

AprMode changes how the system process Advanced Purchase bookings.

It can be set into one of four options:

`Hide`  Don't show these bookings in search results

`DisplayOnly` Only show these bookings in search results. Don't allow to book!

`CardPurchasesOnly` Show these booking and allow paying for them with a credit card only

`CardAndAccountPurchasesOnly` Show these bookings and allow paying for them with a credit card and from virtual account balance

**PassedDeadlineOffersMode**

We have two deadlines in the system. The deadline of a supplier and the deadline in our system.

The deadline in the system comes before or at the same time as the deadline in a supplier.

It was introduced as a buffer to correct mistakes made during booking and to give more time to process
payment (e.g. wire transfer, cash)

The value of the deadline in the system depends on the type of the contract of the agency. 

-2 days for `OfflineOrCreditCardPayments` contract

-1 day for every other contract

Sometimes, an agent wants to make a last minute booking for the client. At this point some of the offers
already passed our deadline, but still are available on supplier.

This setting allows booking these offers. It can have one of the following values:

```
0 - Hide - don't show passed deadline offers
1 - DisplayOnly - only display, but don't allow to book
2 - CardPurchasesOnly - show these offers and allow paying by card only
3 - CardAndAccountPurchases - show these offers and allow paying by card or by virtual account
```

The value of this setting is depended on the type of the contract too.
For example, if an agency has type of contract `OfflineOrCreditCardPayments` or `CreditCardPayments`, we cannot set PassedDeadlineOffersMode to `CardAndAccountPurchases`.

**IsSupplierVisible**

Show or hide the name of supplier

**IsDirectContractFlagVisible**

Show or hide the direct contract flag

**CustomDeadlineShift**

The default is 0, but can be changed to an integer.

For example, some agencies takes more time to process payments. For such agencies, we shift our deadline even further from default to allow more time for processing.

This setting can be set for a root agency, for an agency and for an agent and they will be combined with each other.
If the sum of these CustomDeadlineShifts is more than 0, it will be automatically changed to 0.

**SearchFilters**

An agent can also have additional SearchFilters set. They will be applied to all his search requests.

Available search filters:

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

Search filters can be combined with each other and are passed down to suppliers. 

Support of each filter depends on each individual supplier.

## Materialization of settings

The booking settings can be set for a root agency, for child agencies and for agents working in these agencies.

They are hierarchical and are linked with each other. Root agency settings are more important than child agency settings, which in turn are more important than agent's settings.

So, during *materialization* we

- combine settings with each other
- fill defaults if some settings are missing
- validate results and make them appropriate for a specific type of contract
- 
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

We load the settings of a root agency and an agency. Then verify booleans `IsSupplierVisible` and `IsDirectContractFlagVisible`.
If the agency has these booleans set to `true`, when the root agency has these set to `false`, the result will be `false`.

Then `AprMode` and `PassedDeadlineOffersMode` are verified. If an agency has `AprMode` = `CardAndAccountPurchasesOnly`, when the root agency has `AprMode` = `CardPurchasesOnly`, the result will be `CardPurchasesOnly`.
If an agency has `PassedDeadlineOffersMode` = `CardPurchasesOnly`, when a root agency has `PassedDeadlineOffersMode` = `DisplayOnly`, then the result will be `DisplayOnly`.

If agency has `AprMode` = `null`, `PassedDeadlineOffersMode` = `null`, then the settings are taken from root agency.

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

If the agent has settings, we validate each setting according to the rules above.

