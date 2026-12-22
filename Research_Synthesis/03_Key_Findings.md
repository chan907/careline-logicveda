
# CareLine Phase 1 – Key Findings

## 1. Project Overview

- **Project:** CareLine Phase 1 – Appointment and Queue Service
- **Client:** Niramaya Diagnostics Private Limited, Jaipur
- **Release:** v1.0
- **Document:** Key Research Findings
- **Primary Source:** Business Requirements Document (BRD), Version 1.0

## 2. Introduction

This document summarises the major operational and customer-experience findings identified in the Niramaya Diagnostics Business Requirements Document.

The findings focus on home collection bookings, customer preparation, phlebotomist arrival communication, address accuracy, coordinator operations, and diagnostic centre queues.

The purpose is to identify the areas that should influence the design of CareLine Phase 1.

## 3. Key Business Findings

### Finding 1: Home Collection Is a Significant Part of Daily Operations

**Evidence from BRD:**

- Niramaya handles approximately 1,900 customers daily.
- Approximately 650 customers use home collection.
- The organisation has 34 home collection phlebotomists.
- Home collection bookings are managed by a three-person coordination desk.

**Insight:**

Home collection is a substantial part of the organisation's daily service. Improvements to booking and coordination can therefore have a meaningful operational impact.

**Design Implication:**

CareLine should support a structured home collection booking process and provide coordinators with a centralised view of scheduled visits.

### Finding 2: Failed Home Collection Visits Create Operational Waste

**Evidence from BRD:**

Approximately one in six home collection visits fails.

The documented reasons include:

- Customer unavailable at home.
- Customer has eaten before a fasting test.
- Address cannot be located.
- Customer has visited a diagnostic centre instead.

Each failed visit costs approximately 40 minutes during the busiest part of the morning.

**Insight:**

Unsuccessful visits affect both customer experience and phlebotomist productivity.

**Design Implication:**

The system should provide appointment reminders, preparation guidance, accurate address collection, and structured failed-visit management.

### Finding 3: Customers Need Better Arrival-Time Information

**Evidence from BRD:**

Customers are currently given a one-hour collection window.

The client has raised concerns about customers waiting without knowing when the phlebotomist will arrive.

**Insight:**

Knowing only the appointment window may not provide enough information for customers to plan their morning.

This is particularly important for customers who need to remain fasting.

**Design Implication:**

The customer-facing interface should display the expected arrival information and communicate delays.

The exact level of arrival-time precision remains an open business question.

### Finding 4: Test Preparation Instructions Need Standardisation

**Evidence from BRD:**

Fasting instructions are communicated during booking, but the process may depend on whether the coordinator remembers the requirements for the selected test.

The client requires preparation instructions to be communicated before booking confirmation and again on the evening before the appointment.

**Insight:**

Preparation information should be consistent and available to customers when needed.

**Design Implication:**

CareLine should display test-specific preparation instructions during booking and provide a reminder before the scheduled collection.

### Finding 5: Address Collection Needs Improvement

**Evidence from BRD:**

Customer addresses are currently collected verbally.

Phlebotomists may need to call customers from the lane to obtain directions.

The existing day list also contains incomplete location descriptions.

**Insight:**

Incomplete address information can create unnecessary communication and delay collection visits.

**Design Implication:**

The booking process should collect structured address details and sufficient location information to help phlebotomists find the customer without repeated calls.

### Finding 6: Coordinator Operations Depend on Manual Processes

**Evidence from BRD:**

- Bookings are received through phone calls and WhatsApp.
- Appointment details are maintained in a spreadsheet.
- Phlebotomist assignments are organised manually by area.
- Daily visit lists are shared through WhatsApp.

**Insight:**

The current coordination process relies on multiple communication channels and manual information management.

**Design Implication:**

The coordinator interface should provide a centralised daily visit list with booking information, collection windows, and visit statuses.

### Finding 7: Visit Status Information Needs Better Visibility

**Evidence from BRD:**

The client requires the coordinator to see daily home visits using statuses such as:

- Booked.
- On the way.
- Sample taken.
- Failed, including the reason.

The current process may delay the reporting of unsuccessful visits until the end of the round.

**Insight:**

Timely status information can help coordinators understand collection progress and decide the next action.

**Design Implication:**

CareLine should provide a structured visit status system and record the reason whenever a collection fails.

### Finding 8: Diagnostic Centres Experience Morning Queue Pressure

**Evidence from BRD:**

Diagnostic centres experience higher customer volume between 7 AM and 9 AM.

Many customers arrive during this period for fasting tests.

Both booked and walk-in customers need to be managed.

**Insight:**

Front-desk staff need a clear way to manage customer arrivals and waiting order.

**Design Implication:**

The centre interface should display booked and walk-in customers in an understandable queue.

The priority rule for fasting customers requires confirmation from the client.

## 4. Key Findings Summary

| No. | Finding | Supporting Evidence | Design Implication |
|---|---|---|---|
| 1 | Home collection is a major service | Approximately 650 home collections daily | Structured booking and coordination |
| 2 | Failed visits create operational waste | According to the BRD, approximately one in six home collection visits fails | Reminders and failure management |
| 3 | Arrival-time information is insufficient | One-hour collection windows | Expected arrival updates |
| 4 | Preparation instructions need consistency | Instructions depend on coordinator communication | Standardised test preparation |
| 5 | Address details need improvement | Addresses collected verbally | Structured address capture |
| 6 | Coordination is manual | Spreadsheet and WhatsApp workflow | Centralised coordinator day list |
| 7 | Visit status visibility is limited | Delayed failure reporting | Timely visit status updates |
| 8 | Centre queues become crowded | High volume between 7 AM and 9 AM | Combined queue management |

## 5. Priority Areas for Design

Based on the findings, the following areas should receive priority during CareLine Phase 1 design:

### Priority 1: Reduce Failed Home Visits

- Confirm customer availability.
- Provide preparation reminders.
- Improve address accuracy.
- Record unsuccessful visit reasons.

### Priority 2: Improve Customer Communication

- Confirm appointment details.
- Communicate preparation requirements.
- Display expected arrival information.
- Provide delay notifications.

### Priority 3: Improve Coordinator Efficiency

- Centralise booking information.
- Organise daily home collection visits.
- Display appointment statuses.
- Support phone and WhatsApp bookings through the same list.

### Priority 4: Improve Centre Queue Management

- Display booked customers.
- Register walk-in customers.
- Show queue status.
- Support clear customer ordering.

## 6. Open Questions Requiring Client Confirmation

The BRD identifies the following questions as unresolved:

1. How precisely should customers be informed about the phlebotomist's expected arrival?
2. Until what time can a home visit be cancelled or changed?
3. How should customers specify the tests they require?
4. Should fasting customers receive priority at diagnostic centres?
5. Is a failed home visit chargeable?
6. What does the REACHED status mean when recorded earlier than the collection window?

These questions should be clarified with the client before finalising the relevant design decisions.

## 7. Research Limitations and Validation Status

- Six customer and staff interviews were conducted.
- Interview information was collected through handwritten notes.
- Audio recordings were not made because participants did not permit recording.
- Findings from interviews should be included only after reviewing and synthesising the actual notes.
- No unverified quotations or participant experiences are presented as research evidence.

## 8. Conclusion

The Niramaya Diagnostics BRD identifies important problems in the current booking and collection process.

The most significant areas are unsuccessful home visits, preparation-related issues, uncertain arrival times, incomplete addresses, manual coordination, and crowded diagnostic centre queues.

CareLine Phase 1 should address these challenges through a structured booking experience, better customer communication, a centralised coordinator day list, and improved appointment and queue visibility.

The final design priorities should be validated using the collection register, actual participant interviews, and client clarification.
