When the booking is made, the system saves all markups that were applied to this booking.

1. To the table AppliedBookingsMarkups the following information is saved:

- ReferenceCode - reference code of the booking
- PolicyId - markup policy id from the table MarkupPolicies
- Amount - the amount of money that was applied with this markup (i.e. the booking costs 1000, after applying the markup it costs 1100, the amount is 100)
- Currency
- Paid - the date when the money for markup was paid

2. Then once a day Kanazawa makes this request

GET /api/1.0/internal/bookings/markup-bonuses

This request loads all new records from the table AppliedBookingMarkups and enriches it with the data from the table Bookings, Agencies, MarkupPolicies

It loads all records with this criteria:

- Booking Status - Confirmed (3) or Captured (2)
- Checkout date >= today 
- appliedMarkup.Paid == null
- Markup has SubjectScopeType agent (6) or agency (5)

It returns:

A list of Ids from ApplierBookingMarkups


Then Kanazawa takes all the ids from the previous step and makes this request

POST /api/1.0/internal/bookings/markup-bonuses

During this request to the table AgencyMarkupBonusesAccounts every agency receives a bonus with the amount of markup.

According to these rules:

If a markup has SubjectScopeType = Agency, the bonus is received by its parent agency
If a markup has SubjectScopeType = Agent, the bonus is received by its agency.

If the agency has no parent (as the agency Happy Travel for example) it receives nothing.