## Initial settings
Multicurrency covers every search stage, booking, reports. Multicurrency works with help of such fields as agent's preferred currency and agency's available currencies. First of all, let's sort out these important parts. 

### Available currencies
Available currencies is an agency's list of currencies to which origin supplier's currency can be converted. There are two ways how to (only) admin can set currencies to an agency:
1. During full access verification. Parameter "availableCurrencies" passes with contract kind and depends on his value.
2. During updating settings of contractKind. Parameter "availableCurrenciesWithCreditLimits" depends on agency's contract kind value.

In both cases available currencies required for agencies with contract kind equals to OfflineOrCreditCardPayments or VirtualAccountOrCreditCardPayments. Also important to mention is that each available currency creates a virtual account with the same currency for agencies with contract kind equals VirtualAccountOrCreditCardPayments even if contract kind was changed.

> ❗ Available currencies can be only added. It's impossible to remove them.

### Preferred currency
Agent's preferred currency is the most important field in multicurrency concept. Final converted currency representation defined from this field. Agent's preferred currency is restricted by the available currencies of his agency and has to be chosen from this list.

## Search, booking  and payment flow
Preferred currency affects the end result's currency in all three search steps. Each step takes this field as the target currency during currency conversion. In the end, this currency would be recorded to booking. Booking stores this currency and uses it for many other operations. For example, payment operations, reports, etc.

Payment operation with a credit card allows restricted amount of currencies. These currencies can be set in Consul by now.

Payment operation with virtual accounts uses account with the same currency as booking.

It's impossible to change the currency during the search. In case the agent wants to change the currency - the search will be processed from the first step. 