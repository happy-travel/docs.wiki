## Summary
Paying with credit card typically costs us more than offline or virtual account credit payments and this affects the final price.
Payment system takes 3-5% commission for each payment but we apply a shorter commission - 2% for such payments.

### Credit Card Prices in UI
The system behavior depends on the search step and agency's contract kind. Prices for payments that are supposed to be paid using credit cards adds 2% as well.

#### Wide Availability Search and Accommodation Availability Search Steps
If the agency's contract kind is _Credit card payments_, all prices are shown with a **2% commission** in each search steps.
For other contract kinds price without a commission is shown.

#### Booking Evaluation Step
If the agency's contract kind is _Credit card payments_ the price is shown with commission by default. If agent switches payment method to _Offline_, price is changed to price without commission.
For other contract kinds price is shown without commission by default and is changed to price with commission when switching to _Credit card payment_ method.

#### Paying by Credit Card for Existing Booking
Payment price is calculated as original price + **2% commission**