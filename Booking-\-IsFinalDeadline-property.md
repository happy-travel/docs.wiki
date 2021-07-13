### Deadline and IsFinal
Deadline is a date, after which a client can not return the full price when they cancel a booking. Though, it may be possible to refund partially. (this depends on [cancellation policies](https://github.com/happy-travel/edo/wiki/Booking-%5C-Deadline-and-Cancellation-Policies))

The flag `isFinal` is set when we know for sure that the displayed deadline date is correct.

### When a deadline may be not final
When we perform a search, many things are cached, so that the values shown are roughly same, but not always exactly. 
Differences may occur if something have changed since last time the data was cached.

### What this flag does
The flag is used by front end. If `isFinal` is false, then a button is shown, which retrieves a final exact deadline.

![](https://ht-docs.s3.eu-west-1.amazonaws.com/BookingEditing%5CIsFinalDeadlineProperty%5CDeadline_isFinal_false.jpg)
![](https://ht-docs.s3.eu-west-1.amazonaws.com/BookingEditing%5CIsFinalDeadlineProperty%5CDeadline_isFinal_true.jpg)
