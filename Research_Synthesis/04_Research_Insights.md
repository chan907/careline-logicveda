
# CareLine Phase 1 – Research Insights and Design Recommendations

## 1. Project Overview

- **Project:** CareLine Phase 1 – Appointment and Queue Service
- **Client:** Niramaya Diagnostics Private Limited, Jaipur
- **Release:** v1.0
- **Document:** Research Insights and Design Recommendations
- **Primary Source:** Business Requirements Document (BRD), Version 1.0

## 2. Introduction

This document translates the business problems and findings identified in the Niramaya Diagnostics BRD into design insights and recommendations.

The focus is on improving the customer booking experience, home collection coordination, appointment communication, and diagnostic centre queue management.

The recommendations are intended to guide the design of the CareLine Phase 1 customer and coordinator interfaces.

## 3. Research Insights

### Insight 1: Customers Need Clear Arrival-Time Information

**Business Problem:**

Customers receive a one-hour collection window but may not know when the phlebotomist is expected to arrive.

**Research Insight:**

Appointment confirmation alone is insufficient if customers cannot understand when the collection is likely to happen.

**Design Recommendation:**

- Display the assigned collection window.
- Show the expected arrival information on the collection day.
- Communicate delays to customers.
- Provide a clear appointment status.

**Expected Benefit:**

Customers can plan their morning more effectively and avoid unnecessary uncertainty.

### Insight 2: Preparation Instructions Should Be Part of the Booking Journey

**Business Problem:**

Fasting instructions are communicated verbally and may depend on the coordinator remembering the requirements.

**Research Insight:**

Preparation guidance should be standardised and available at the right stages of the booking journey.

**Design Recommendation:**

- Display test-specific preparation instructions.
- Explain fasting requirements before booking confirmation.
- Send preparation information again on the evening before collection.
- Make the instructions easy to understand.

**Expected Benefit:**

Customers receive consistent preparation information and have an opportunity to review it before the appointment.

### Insight 3: Address Information Must Be Sufficient for Successful Collection

**Business Problem:**

Addresses are collected verbally, and phlebotomists may need to call customers for directions.

**Research Insight:**

A residential address should provide enough information for collection staff to locate the customer without repeated phone calls.

**Design Recommendation:**

- Capture house or flat number.
- Capture building and street details.
- Capture area and PIN code.
- Include a nearby landmark.
- Provide an option to share location information.
- Allow address details to be reviewed before confirmation.

**Expected Benefit:**

Better address information can reduce location-related delays and unsuccessful visits.

### Insight 4: Appointment Reminders Can Help Reduce Failed Visits

**Business Problem:**

Home visits may fail because customers are unavailable, have eaten before fasting tests, or have visited a diagnostic centre instead.

**Research Insight:**

Customers need timely reminders and an opportunity to confirm their availability and preparation status.

**Design Recommendation:**

- Send an appointment reminder on the evening before collection.
- Include preparation instructions in the reminder.
- Display the scheduled collection window.
- Provide an easy way to request a change or cancellation.
- Explain the next steps when a visit cannot proceed.

**Expected Benefit:**

Better customer awareness and preparation may help reduce avoidable unsuccessful visits.

### Insight 5: Coordinators Need a Centralised Appointment View

**Business Problem:**

Bookings are received through phone calls and WhatsApp, recorded in spreadsheets, and assigned manually.

**Research Insight:**

Coordinators need one organised view of appointments and collection progress rather than relying on multiple disconnected records.

**Design Recommendation:**

- Provide a centralised appointment list.
- Allow coordinators to enter phone and WhatsApp bookings.
- Display customer details and collection windows.
- Organise visits by area and time window.
- Provide filters for appointment status.
- Allow booking changes to be updated in the same list.

**Expected Benefit:**

A centralised view can reduce manual coordination and improve appointment visibility.

### Insight 6: Failed Visits Need Immediate Status and Next-Step Information

**Business Problem:**

Information about unsuccessful visits may reach the coordination desk only after the collection round.

**Research Insight:**

A failed visit should be recorded with a clear reason so that the coordinator can decide what action is required.

**Design Recommendation:**

- Provide a failed status.
- Record the reason for failure.
- Display the failure in the coordinator's day list.
- Provide a next-step option for the customer.
- Support rescheduling where appropriate.

**Expected Benefit:**

Coordinators can understand failed visits more quickly and manage customer follow-up more effectively.

### Insight 7: Diagnostic Centres Need Better Queue Visibility

**Business Problem:**

Centres experience crowding between 7 AM and 9 AM, with booked and walk-in customers arriving together.

**Research Insight:**

Front-desk staff need a clear view of customer registration and queue status.

**Design Recommendation:**

- Display booked customers.
- Support walk-in registration.
- Assign and display serial numbers.
- Show customer queue status.
- Provide understandable waiting-time information.

**Expected Benefit:**

Front-desk staff can manage customer arrivals more clearly and respond to waiting-time enquiries.

## 4. Insight-to-Design Mapping

| No. | Research Insight | Design Area | Proposed Feature |
|---|---|---|---|
| 1 | Arrival-time uncertainty | Customer interface | Expected arrival information |
| 2 | Preparation confusion | Booking interface | Test-specific instructions |
| 3 | Address difficulties | Booking interface | Structured address capture |
| 4 | Failed home visits | Customer interface | Reminders and availability confirmation |
| 5 | Manual coordination | Coordinator interface | Centralised day list |
| 6 | Delayed failure reporting | Coordinator interface | Visit status and failure reason |
| 7 | Centre crowding | Centre interface | Combined customer queue |

## 5. Proposed User Experience Improvements

### A. Customer Booking Experience

The booking journey should include:

1. Select diagnostic tests.
2. Choose home collection or centre visit.
3. Select an available date and collection window.
4. Review test preparation instructions.
5. Enter contact and address details.
6. Review appointment information.
7. Confirm the booking.

### B. Customer Appointment Experience

The appointment view should provide:

- Booking reference.
- Test information.
- Preparation instructions.
- Appointment date and collection window.
- Expected arrival information.
- Delay notifications.
- Rescheduling and cancellation options.

### C. Coordinator Experience

The coordinator interface should provide:

- Daily home collection appointments.
- Customer and contact information.
- Test and preparation details.
- Collection window.
- Area and address.
- Appointment status.
- Failed-visit reason.
- Booking changes and updates.

### D. Centre Front-Desk Experience

The centre interface should provide:

- Booked customer list.
- Walk-in registration.
- Serial numbers.
- Customer queue status.
- Waiting-time information.

## 6. Design Principles

The following principles should guide CareLine Phase 1 design:

1. **Simplicity:** Keep booking and coordination tasks straightforward.
2. **Clarity:** Present appointment and preparation information clearly.
3. **Accessibility:** Use readable text and sufficiently large touch targets.
4. **Consistency:** Maintain consistent appointment statuses and terminology.
5. **Efficiency:** Avoid unnecessary steps for customers and staff.
6. **Visibility:** Make important booking and collection information easy to find.
7. **Reliability:** Ensure that important appointment changes and updates are communicated.

## 7. Open Questions for Client Validation

The following questions require clarification before final design decisions:

1. What level of precision is expected for phlebotomist arrival information?
2. What is the cancellation and rescheduling cut-off?
3. How should customers specify their required tests?
4. Should fasting customers receive priority at diagnostic centres?
5. Is a failed home collection visit chargeable?
6. What should the REACHED status mean when recorded before the collection window?

These questions should be discussed with the client rather than resolved through assumptions.

## 8. Expected Outcomes

The proposed design improvements aim to:

- Make home collection booking easier.
- Improve customer understanding of test preparation.
- Provide clearer expected arrival information.
- Improve address accuracy.
- Reduce manual coordinator work.
- Improve visibility of collection progress.
- Support better management of unsuccessful visits.
- Make diagnostic centre queue management clearer.

These are intended outcomes, not measured results.

## 9. Research Limitations

- The recommendations are based primarily on the Niramaya Diagnostics BRD.
- The collection register requires further analysis.
- Recommendations have not yet been validated through actual customer or staff interviews.
- Final design decisions require client confirmation on unresolved business rules.

## 10. Conclusion

The research insights indicate that CareLine Phase 1 should focus on customer communication, test preparation, address accuracy, appointment management, home collection coordination, and diagnostic centre queue visibility.

A well-structured customer booking journey and coordinator interface can address the documented weaknesses in the existing process.

The proposed recommendations provide a foundation for the next design activities, including user journeys, information architecture, task flows, and wireframes.
