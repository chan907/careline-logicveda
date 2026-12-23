
# CareLine Phase 1 – Customer Journey Map

## 1. Project Overview

- **Project:** CareLine Phase 1 – Appointment and Queue Service
- **Client:** Niramaya Diagnostics Private Limited, Jaipur
- **Release:** v1.0
- **Document:** Customer Journey Map
- **Journey Type:** Current-State Home Blood Collection
- **Primary Source:** Business Requirements Document (BRD), Version 1.0

## 2. Introduction

A customer journey map represents the stages a customer goes through while using a service.

This document maps the existing home blood sample collection process at Niramaya Diagnostics, from the initial booking request to sample collection.

The purpose is to identify the activities, communication channels, problems, and improvement opportunities at each stage.

## 3. Customer Journey Overview

The current home collection journey consists of the following stages:

1. Booking enquiry.
2. Test and price confirmation.
3. Appointment scheduling.
4. Preparation instructions.
5. Phlebotomist assignment.
6. Phlebotomist arrival and location confirmation.
7. Sample collection or failed visit.

## 4. Detailed Customer Journey Map

### Stage 1: Booking Enquiry

**Customer Activity:**

- Contacts the diagnostic centre through a phone call or WhatsApp.
- Shares the test requirement.
- May send a prescription photograph through WhatsApp.

**Touchpoints:**

- Phone call.
- WhatsApp.
- Diagnostic centre coordination desk.

**Current Process:**

The coordinator receives the booking request and checks the requested tests.

**Identified Problems:**

- Booking information arrives through multiple channels.
- Customer information needs to be handled by the coordinator.
- Booking details may require manual entry.

**Design Opportunity:**

Provide a structured booking interface that supports both direct customer bookings and bookings entered by coordinators.

### Stage 2: Test and Price Confirmation

**Customer Activity:**

- Explains the required tests.
- Provides prescription information where applicable.
- Receives information about test availability and price.

**Touchpoints:**

- Phone call.
- WhatsApp communication.
- Coordination desk.

**Current Process:**

The coordinator reads out or types the tests and their prices.

**Identified Problems:**

- Test information is handled manually.
- Customers depend on coordinator communication for booking details.


### Stage 3: Appointment Scheduling

**Customer Activity:**

- Requests home sample collection.
- Selects an available collection window.
- Provides contact and address information.

**Touchpoints:**

- Phone call.
- WhatsApp.
- Coordination desk.

**Current Process:**

The coordinator offers a one-hour collection window within the available home collection operating hours.

**Identified Problems:**

- Customers may not know the expected arrival time within the collection window.
- Addresses may be incomplete.
- Appointment information is maintained manually.

**Design Opportunity:**

Provide structured appointment scheduling with a clear collection window and accurate address fields.

### Stage 4: Test Preparation

**Customer Activity:**

- Receives fasting and preparation instructions.
- Prepares for the scheduled blood collection.
- Needs to follow the applicable test requirements.

**Touchpoints:**

- Phone call.
- Appointment communication.
- Reminder message.

**Current Process:**

**Current Process:**

The coordinator communicates applicable fasting and preparation instructions during the booking process. The BRD requires preparation instructions before confirmation and again on the evening before collection.

**Identified Problems:**

- Preparation instructions may not be communicated consistently.
- Customers may forget verbal instructions.
- Incorrect preparation can result in an unsuccessful collection visit.

**Design Opportunity:**

- Display test-specific preparation instructions before booking confirmation.
- Communicate preparation information again on the evening before collection.
- Clearly explain fasting duration and permitted water consumption where applicable.

### Stage 5: Phlebotomist Assignment

**Customer Activity:**

- Waits for the scheduled collection.
- Remains available at the registered address.

**Touchpoints:**

- Appointment confirmation.
- Phone or WhatsApp communication.

**Current Process:**

In the evening, the coordinator assigns home collection visits to phlebotomists according to area using a spreadsheet.

The daily visit list is shared with phlebotomists through WhatsApp.

**Identified Problems:**

- Appointment assignments are managed manually.
- Information is shared through separate communication channels.
- Customers have limited visibility into the assignment and collection progress.

**Design Opportunity:**

Provide a centralised coordinator day list showing:

- Collection window.
- Customer details.
- Contact information.
- Area and address.
- Required tests.
- Visit status.

### Stage 6: Phlebotomist Arrival

**Customer Activity:**

- Waits for the phlebotomist.
- Responds to a phone call if additional directions are needed.
- Makes arrangements for the collection.

**Touchpoints:**

- Phone call.
- Residential address.
- Phlebotomist communication.

**Current Process:**

The phlebotomist calls the customer after reaching the lane to ask for directions.

**Identified Problems:**

- Address information may be insufficient.
- Repeated calls may be required.
- Customers do not have sufficient visibility into expected arrival.

**Design Opportunity:**

- Capture complete address information.
- Include landmarks and useful location details.
- Display expected arrival information.
- Communicate delays to customers.

### Stage 7: Sample Collection or Failed Visit

**Customer Activity:**

- Makes the customer available for sample collection.
- Completes the required preparation.
- Provides the sample to the phlebotomist.

**Touchpoints:**

- Phlebotomist.
- Home collection slip.
- Diagnostic centre coordination desk.

**Current Process:**

If the customer is available and prepared, the phlebotomist collects the sample.

If the customer has eaten before a fasting test or is unavailable, the visit may be abandoned. Other documented failure reasons include an unlocatable address or the customer visiting a centre instead.

The coordinator may receive failed-visit information at the end of the round.

**Identified Problems:**

- Unsuccessful collection visits.
- Delayed reporting of failure reasons.
- Additional coordination work.
- Need for customer follow-up.

**Design Opportunity:**

Provide structured visit statuses:

- Booked.
- On the way.
- Sample taken.
- Failed with reason.

Provide an appropriate next step when a collection visit fails.

## 5. Current-State Journey Summary

| Stage | Customer Activity | Current Touchpoint | Main Problem |
|---|---|---|---|
| Booking enquiry | Requests home collection | Phone / WhatsApp | Multiple booking channels |
| Test confirmation | Confirms required tests | Phone / WhatsApp | Manual test and price communication |
| Scheduling | Selects collection window | Phone call | Limited arrival-time visibility |
| Preparation | Follows fasting instructions | Verbal communication | Inconsistent preparation guidance |
| Assignment | Waits for collection | Appointment communication | Limited assignment visibility |
| Arrival | Coordinates with phlebotomist | Phone call | Address difficulties |
| Collection | Gives sample or visit fails | Home visit | Unsuccessful visits and delayed updates |

## 6. Major Pain Points Across the Journey

1. Booking information is received through multiple communication channels.
2. Customers may not know the expected arrival time.
3. Preparation instructions depend on verbal communication.
4. Addresses may not provide sufficient location information.
5. Phlebotomist assignments are maintained manually.
6. Failed visits may not be reported immediately.
7. Customers may need additional communication to arrange the next step.

## 7. Operational Evidence from the BRD

| Operational Metric | BRD Figure | Relevance |
|---|---:|---|
| Daily customers | Approximately 1,900 | Overall service volume |
| Daily home collections | Approximately 650 | Home collection workload |
| Home collection failure rate | Approximately 1 in 6 | Unsuccessful visits |
| Time lost per failed visit | Approximately 40 minutes | Operational inefficiency |
| Collection centres | 11 | Service coverage |
| Phlebotomists | 34 | Collection workforce |
| Coordination desk staff | 3 | Booking and coordination workload |
| Peak centre hours | 7 AM–9 AM | Queue pressure |

## 8. Proposed Future-State Improvements

| Journey Stage | Proposed Improvement |
|---|---|
| Booking enquiry | Structured digital booking and coordinator entry |
| Test confirmation | Clear test and price information |
| Scheduling | Appointment date and collection window |
| Preparation | Standardised preparation instructions |
| Assignment | Centralised coordinator day list |
| Arrival | Expected arrival and delay information |
| Collection | Clear status tracking and failed-visit next steps |

## 9. Important Business Rules

The following rules are documented in the BRD:

- Home collection operates from 6 AM to 11 AM and 4 PM to 6 PM.
- A home visit is provided as a one-hour window.
- Fasting means 8 to 12 hours without food, with water permitted.
- More than 14 hours of fasting is also not acceptable.
- A phlebotomist waits five minutes at the door and phones twice before marking a visit as failed.
- If a customer has eaten, a non-fasting test may be offered where the doctor allows, or a new collection window may be arranged.
- Children under five are not collected at home.

These rules should guide the design of the booking and collection workflow.

## 10. Open Questions Requiring Client Confirmation

1. How precisely should the customer be informed about the phlebotomist's arrival?
2. Until what time can a home visit be cancelled or changed?
3. How should customers specify their required tests?
4. Should fasting customers receive priority at diagnostic centres?
5. Is a failed home collection visit chargeable?
6. What does REACHED mean when recorded earlier than the collection window?

## 11. Conclusion

The current home collection journey involves several manual activities and communication steps.

The major problems occur during appointment scheduling, test preparation, address collection, phlebotomist arrival, and failed-visit reporting.

CareLine Phase 1 should improve the experience through structured booking, preparation reminders, accurate address collection, expected arrival information, and better coordinator visibility.

## 12. Evidence and Research Status

- Six customer and staff interviews were conducted using handwritten notes.
- Audio recordings were not made because participants did not permit recording.
- The current-state journey is based on the BRD and has not yet been individually validated against all six interview notes.
- Customer emotions and satisfaction levels have not been systematically measured.
- Proposed future-state improvements require validation against the interview findings and client requirements.
