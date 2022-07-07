**Types of contracts**

Before explaining the settings, we need to introduce type of contracts.

When agency is created in the system, it receives one of the following types of contract.

```
0 - NotSpecified
1 - OfflineOrCreditCardPayments
2 - CreditCardPayments
3 - VirtualAccountOrCreditCardPayments
```

NotSpecified is set automatically to every new agency. Other types of contracts are set by the office.

On the types of contracts depend booking settings which can be set for an agency or an agent.

We have the following settings:

**AprMode** 

Short for Advanced Purchase Rate Mode.
There are two kinds of bookings:

1) Regular
Must be paid before deadline. This means that you can book it now and pay later.

2) Advanced Purchase
Must be paid immediately. This means that you can book it now and must pay now.

AprMode setting changes how the system treats Advanced Purchae bookings.

It can be set into one of four options:

```
0 - Hide - Don't show these bookings in search results
1 - DisplayOnly - Show these bookings in search results, but don't allow to book
2 - CardPurchasesOnly - Show these booking and allow paying for them with card only
3 - CardAndAccountPurchasesOnly - Show these bookings and allow paying for them with card and from virtual account balance
```

These settings depend on the type of contract of an agency. For example, it's not allowed to set AprMode = CardAndAccountPurchasesOnly for agency with contract type = OfflineOrCreditCardPayments.

**PassedDeadlineOffersMode**

We have two deadlines in the system. Deadline of a supplier and deadline in the system.
Deadline in the system usually is 3 days earlier than deadline of a supplier. 
This made intentionally to allow more room to correct some errors or mistakes in the booking process.

So, technically, supplier still accepts booking requests made after our deadline, but before his deadline.

Sometimes, an agent wants to make a last minute booking for the client. And at this time some of the offers 
already passed our deadline, but still are available on supplier.

This setting allow changing how these offer is processed. It can have following settings:

```
0 - Hide - don't show these bookings
1 - DisplayOnly - only display, but don't allow to book
2 - CardPurchasesOnly - show these booking and allow paying by card only
3 - CardAndAccountPurchases - show these booking and allow paying by card and by virtual account
```

The value of the setting is depended on type of the agency contract too.
For example, if an agency has type of contract OfflineOrCreditCardPayments or CreditCardPayments, we cannot set PassedDeadlineOffersMode to CardAndAccountPurchases.

**Important: both AprMode and PassedDeadlineOffersMode can be changed to any value by request from an office.**

**IsSupplierVisible**

Show or hide the name of supplier

**IsDirectContractFlagVisible**

Show or hide the direct contract flag

**CustomDeadlineShift**

By default it is 0, but can be changed to an integer.

For example, some agencies takes more time to process payments. For such agencies, we shift our deadline even further from default of 3 days.
This setting can be set both for an root agency, for agency and for an agent and they will be combined.

**SearchFilters**

For an agent we can also set SearchFilters that will be applied to all search requests from this agent.

They can have the following values and can be combined with each other.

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

We load the settings of a root agency and an agency. Then verify booleans IsSupplierVisible and IsDirectContractFlagVisible. 
If the agency has these booleans set to true, when the root agency has these set to false, the result will be false.

Then AprMode and PassedDeadlineOffersMode are verified. If an agency has AprMode = 3, when the root agency has AprMode = 2, the result will be 2.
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

If the agent has settings, we validate each setting according to the rules above.

