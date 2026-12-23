# CareLine Phase 1 – Prototype Testing Checklist

## 1. Objective

To verify that the CareLine Phase 1 clickable prototype supports the expected customer home collection booking journey and front-desk appointment management workflow.

## 2. Customer Booking Flow

| Test ID | Test Scenario | Expected Result |
|---|---|---|
| TC01 | Open home screen | Customer can identify the home collection option |
| TC02 | Select a diagnostic test | Selected test is displayed correctly |
| TC03 | Select a morning collection slot | Eligible one-hour slot is available |
| TC04 | Select an evening collection slot | Eligible evening slot is available |
| TC05 | Enter customer and patient details | Details are captured correctly |
| TC06 | Enter address and landmark | Address information is displayed correctly |
| TC07 | Review preparation instructions | Applicable instructions are visible before confirmation |
| TC08 | Confirm booking | Booking confirmation and booking ID are displayed |
| TC09 | Open appointment details | Booking, address and collection information are visible |
| TC10 | Reschedule appointment | Customer can select and confirm another eligible window |
| TC11 | Cancel appointment | Cancellation confirmation is displayed |

## 3. Front-Desk Day List

| Test ID | Test Scenario | Expected Result |
|---|---|---|
| TC12 | Open front-desk day list | Scheduled home collections are displayed |
| TC13 | Filter by visit status | Matching appointments are displayed |
| TC14 | Open an appointment | Customer and collection details are visible |
| TC15 | View failed visit | Failure reason is visible |
| TC16 | Review collection window | Correct one-hour window is displayed |

## 4. Business Rule Validation

- Home collection: 6 AM–11 AM and 4 PM–6 PM.
- Home collection appointments use one-hour windows.
- Fasting requirement: 8–12 hours; plain water permitted.
- More than 14 hours of fasting is not acceptable.
- Children under five are not eligible for home collection.
- Visit statuses must align with the BRD.

## 5. Testing Record

| Test ID | Result | Observation |
|---|---|---|
| TC01–TC16 | Pending | To be completed after prototype is available |

## 6. Limitations

This checklist evaluates the clickable prototype and its visible interactions. It does not establish that backend functionality, notifications, or live appointment availability have been implemented.

## 7. Conclusion

The checklist will help verify the customer booking and front-desk workflows against the CareLine Phase 1 requirements before submission.
