
# CareLine Phase 1 – Problem Statements

## 1. Project Overview

- **Project:** CareLine Phase 1 – Appointment and Queue Service
- **Client:** Niramaya Diagnostics Private Limited, Jaipur
- **Release:** v1.0
- **Document:** Problem Statements
- **Source:** Business Requirements Document (BRD), Version 1.0

## 2. Business Background

Niramaya Diagnostics operates a diagnostic laboratory in Jaipur with:

- One central laboratory.
- 11 collection centres.
- 34 home collection phlebotomists.
- Approximately 1,900 customers per day.
- Approximately 650 home sample collections per day.
- A three-person coordination desk handling home collection bookings.

Currently, home collection bookings are received through phone calls and WhatsApp. Coordinators record appointment details, provide collection windows, and assign phlebotomists using a spreadsheet.

The existing process creates challenges in customer communication, appointment preparation, address accuracy, and visit coordination.

## 3. Identified Problem Statements

### Problem 1: Uncertainty About Phlebotomist Arrival Time

**Problem:**

Customers receive a one-hour collection window but may not know the expected arrival time within that window.

This creates inconvenience, particularly for customers who need to remain fasting before blood collection.

**Business Impact:**

- Customers may wait for extended periods.
- Fasting customers experience unnecessary discomfort.
- Customers have limited visibility into collection progress.
- Customer satisfaction may decrease.

**Proposed Opportunity:**

Provide customers with expected arrival information and updates about delays.

### Problem 2: High Number of Failed Home Collection Visits

**Problem:**

Approximately one in six home collection visits fails.

The reasons identified in the BRD include:

- Customer not available at home.
- Customer has consumed food before a fasting test.
- Phlebotomist cannot locate the address.
- Customer has visited a diagnostic centre instead.

**Business Impact:**

- Wasted phlebotomist time.
- Increased operational costs.
- Delayed collection schedules.
- Additional coordination work.
- Customer inconvenience.

The BRD states that each failed visit costs approximately 40 minutes during the busiest part of the morning.

**Proposed Opportunity:**

Introduce appointment reminders, customer availability confirmation, preparation guidance, and better address collection.

### Problem 3: Inconsistent Test Preparation Instructions

**Problem:**

Fasting instructions are communicated verbally during booking and may depend on whether the coordinator remembers the requirements for the selected test.

Customers may forget or misunderstand preparation instructions.

**Business Impact:**

- Incorrect test preparation.
- Delayed or rescheduled appointments.
- Additional communication with customers.
- Disruption to sample collection.

**Proposed Opportunity:**

Provide standardised, test-specific preparation instructions before booking confirmation and repeat them on the evening before collection.

### Problem 4: Incomplete and Inaccurate Address Information

**Problem:**

Customer addresses are currently collected verbally during phone bookings.

Some addresses may lack sufficient directions or nearby landmarks, requiring phlebotomists to call customers for assistance.

**Business Impact:**

- Difficulty locating customers.
- Repeated phone calls.
- Delayed collection visits.
- Increased chances of unsuccessful visits.

**Proposed Opportunity:**

Introduce structured address collection with complete address details, landmarks, and location information.

### Problem 5: Manual Appointment Assignment and Coordination

**Problem:**

Coordinators manually organise home collection appointments by area and time window using a spreadsheet.

The daily collection list is shared with phlebotomists through WhatsApp.

**Business Impact:**

- Repeated manual data entry.
- Possibility of incomplete information.
- Difficulty tracking appointment progress.
- Additional coordination effort.

**Proposed Opportunity:**

Provide a centralised coordinator day list showing scheduled visits, collection windows, and appointment statuses.

### Problem 6: Limited Visibility of Failed Visit Status

**Problem:**

When a collection visit fails, the coordinator may receive the information only after the phlebotomist completes the round.

The reason for failure may not be immediately available.

**Business Impact:**

- Delayed customer follow-up.
- Difficulty arranging the next step.
- Limited visibility of daily collection performance.
- Additional manual communication.

**Proposed Opportunity:**

Introduce structured visit statuses, including booked, on the way, sample taken, and failed with a recorded reason.

### Problem 7: Crowded Diagnostic Centre Queues

**Problem:**

Diagnostic centres experience increased customer volume between 7 AM and 9 AM, particularly because many customers arrive for fasting tests.

Both booked and walk-in customers need to be managed.

**Business Impact:**

- Increased waiting time.
- Front-desk workload.
- Difficulty managing customer order.
- Repeated enquiries about waiting time.

**Proposed Opportunity:**

Provide a combined queue view for booked and walk-in customers, with clear appointment and customer status information.

## 4. Problem Summary Table

| No. | Problem Area | Main Issue | Proposed Opportunity |
|---|---|---|---|
| 1 | Arrival-time visibility | Customers do not know the expected arrival time precisely | Arrival-time updates |
| 2 | Failed home visits | Approximately one in six visits fails | Reminders and confirmation |
| 3 | Test preparation | Fasting instructions may be inconsistent | Standardised preparation guidance |
| 4 | Address accuracy | Addresses are collected verbally | Structured address capture |
| 5 | Appointment coordination | Assignments are maintained manually | Centralised coordinator day list |
| 6 | Visit status | Failed visits may be reported late | Status tracking and failure reasons |
| 7 | Centre queue management | Morning queues become crowded | Combined booked and walk-in queue |

## 5. Priority Areas for CareLine Phase 1

Based on the BRD, the following areas require particular attention:

1. Customer booking for home collection and centre visits.
2. Clear preparation instructions before confirmation and again the evening before.
3. Accurate address collection.
4. Expected phlebotomist arrival information and delay visibility.
5. Appointment cancellation and rescheduling.
6. Immediate next steps when a home visit fails.
7. Coordinator visibility of the daily home collection list.
8. Management of booked and walk-in customers at diagnostic centres.

## 6. Scope Considerations

The following items are outside the scope of Release 1.0 according to the BRD:

- Diagnostic report delivery.
- Payment processing.
- Phlebotomist route planning.
- Full visual design and branding.

The coordinator's day list is included, but route planning is reserved for a later release.

## 7. Conclusion

The existing Niramaya Diagnostics process relies heavily on phone calls, WhatsApp communication, verbal instructions, and manual spreadsheets.

The main challenges involve customer uncertainty, unsuccessful home collection visits, preparation-related problems, inaccurate addresses, and operational coordination.

CareLine Phase 1 aims to improve the booking and collection experience through structured appointment management, clear customer communication, accurate address collection, and better visibility for coordinators and diagnostic centre staff.

## 8. Evidence and Research Status

The business problems documented in this file are derived from the Niramaya Diagnostics Business Requirements Document (BRD), Version 1.0.

Six customer and staff interviews were conducted as part of the CareLine Phase 1 research. Interview information was captured through handwritten notes. Audio recordings were not made because participants did not permit recording.

The interview findings have not yet been fully synthesised into this problem statement document. Therefore, the problems listed above should be treated as BRD-derived business problems rather than findings independently validated by all six interviews.

No participant quotation or individual experience is attributed to an interview unless it has been verified against the original interview notes.
