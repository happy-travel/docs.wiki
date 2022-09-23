## Initial settings
Multicurrency covers every search stages, booking, reports. Multicurrency works with help of such fields as agent's preferred currency and agency's available currencies. First of all lets sort out this important parts. 

### Available currencies
Available currencies is an agency's list of currencies to which origin supplier's currency can be converted. There are two ways how to (only) admin can set currencies to an agency:
1. During full access verification. Parameter "availableCurrencies" passes with contract kind and depends on his value.
2. During updating settings of contractKind. Parameter "availableCurrenciesWithCreditLimits" depends on agency's contract kind value.

In both cases available currencies required for agencies with contract kind equals to OfflineOrCreditCardPayments or VirtualAccountOrCreditCardPayments. Also important to mention that each available currency creates virtual account with the same currency for agencies with contract kind equals VirtualAccountOrCreditCardPayments even if contract kind was changed.

> ❗ Available currencies can be only added. It's impossible to remove them.

### Preferred currency
Agent's preferred currency is the most important field in multicurrency concept. Final converted currency representation defined from this field. Agent's preferred currency restricted by available currencies of his agency and have to be chosen from this list.

## Search, booking  and payment flow
Preferred currency affects the end result's currency in all three search steps. Each step takes this field as target currency during currency conversion. In the end this currency would be recorded to booking. Booking stores this currency and uses it for many other operations. For example: payment operations, reports, etc.

Payment operation with credit card allows restricted amount of currencies. This currencies can be set in Consul by now.

Payment operation with virtual accounts uses account with the same currency as booking.

