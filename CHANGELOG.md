# Changelog

## December 2026: go-live

The dashboard moved from test data to the live billing sheet and was handed over to the coach.

### Go-live
- Cleared all test data from the dashboard's storage: invoice copies from the mock sheet, test consultations, tasks and weekly check-ins. The client list and billing now come only from the live billing sheet.
- The live sheet was filled from the coach's existing payment tracker: current monthly rate, payment day, payment method and whether this month's payment has been received.
- Planned price changes were split out of the payment tracker into their own sheet for the coach to manage, and each affected client got a reminder task in **Citi uzdevumi** to tell them about it before their next payment.

### Consultations from Google Calendar
- Consultations are now read from the coach's Google Calendar instead of being kept in the dashboard's own storage. The panel shows the last 2 months and the next 4.
- Only events that look like consultations are shown (the title or description mentions nutrition, consultation, meal plan or measurements, or the event was added from the dashboard), so private appointments stay out.
- **+ Pierakstīt** books the consultation straight into the calendar, with a duration, a Google Meet link for online sessions and an optional invite to the client. No one is notified unless an email is entered.
- Each consultation links to the event in Google Calendar and, for upcoming online sessions, to the Meet call.
- The page now also declares the Google Calendar connector (`list_events`, `create_event`); the `consults` collection is no longer used.

### Weekly check-in notes
- Under each note, **+ Citi uzdevumi** turns it into a task tied to that client, due on their check-in day the following week.
- **Paturēt nākamajai nedēļai** carries the note into the next week, where it shows on the client's row as "↪ No iepriekšējās nedēļas: …" without opening anything.
- The note shows whether it has already been turned into a task or carried over.
