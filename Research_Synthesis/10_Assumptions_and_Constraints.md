
# CareLine – Assumptions and Constraints

## 1. Purpose

This document records the assumptions, constraints, dependencies, and unresolved questions for CareLine Phase 1.

It helps the project team identify areas that need clarification before finalizing requirements and beginning implementation.

The information is based on the Niramaya Diagnostics BRD. Proposed assumptions are clearly distinguished from confirmed requirements.

---

## 2. Confirmed Business Context

The following details are documented in the BRD:

| Area | Confirmed Information |
|---|---|
| Organization | Niramaya Diagnostics Private Limited |
| Location | Jaipur |
| Central Laboratory | 1 |
| Collection Centres | 11 |
| Phlebotomists | 34 |
| Customers per Day | Approximately 1,900 |
| Home Collections per Day | Approximately 650 |
| Home Collection Coordinators | 3 |
| Current Booking Channels | Phone calls and WhatsApp |
| Daily Assignment Process | Area-based spreadsheet and WhatsApp sharing |

---

## 3. Project Assumptions

The following assumptions are proposed for planning and require validation.

| ID | Assumption | Validation Required |
|---|---|---|
| A01 | CareLine may support home collection and centre appointment workflows. | Confirm whether customers can directly book centre appointments or whether centre visits are handled through front-desk registration. |
| A02 | Coordinators will continue handling bookings received through phone and WhatsApp. | Confirm whether these channels remain available. |
| A03 | Each appointment will have a unique identifier. | Confirm identifier format. |
| A04 | Customers are expected to receive booking confirmation and preparation instructions. | Confirm communication channels and the method for sending the evening-before preparation reminder. |
| A05 | Phlebotomists will be able to access their assigned visit information. | Confirm device and access requirements. |
| A06 | Appointment statuses will be updated during the collection process. | Confirm status definitions. |
| A07 | Customer and patient details will be stored for appointment management. | Confirm data retention requirements. |
| A08 | Staff access will depend on their assigned responsibilities. | Confirm roles and permissions. |

---

## 4. Business Constraints

The following constraints are documented in the BRD and must be considered during system planning.

### 4.1 Operating Hours

- Home collection: 6:00 AM–11:00 AM.
- Evening home collection: 4:00 PM–6:00 PM.
- Diagnostic centres: 7:00 AM–8:00 PM.

### 4.2 Appointment Constraints

- Home collection appointments use a one-hour collection window.
- Home collection is available from 6:00 AM–11:00 AM and 4:00 PM–6:00 PM.
- Fasting duration should be 8–12 hours, with water allowed.
- Fasting beyond 14 hours is not acceptable.
- Children under 5 years are not eligible for home collection.
- Preparation instructions must be communicated before booking confirmation and again on the evening     before collection.
- The coordinator must not interpret prescriptions or recommend additional tests.
- The reason for the test should not be requested from the customer.

### 4.3 Failed Visit Constraints

- Phlebotomists wait for 5 minutes at the customer's door.
- Phlebotomists call the customer twice before marking the visit as failed.
- Failed visits should include a reason.

### 4.4 Visit Charge Rule

- The home collection visit charge is waived for bookings above ₹800.

---

## 5. Scope Constraints

The following items are outside the current Phase 1 scope:

| Feature | Scope Status |
|---|---|
| Report Generation and Delivery | Excluded |
| Payment Processing | Excluded |
| Route Planning and Optimization | Release 2.0 |
| Visual Design and Branding | Release 2.0 |

The Phase 1 implementation should remain focused on appointment booking and collection coordination.

---

## 6. Operational Constraints

The current operational process has several limitations:

1. Three coordinators manage home collection bookings.
2. Booking information is received through calls and WhatsApp.
3. Prescription information may be shared as photographs.
4. Coordinators manually enter test details and prices.
5. Daily assignments are prepared using spreadsheets.
6. Assignments are shared with phlebotomists through WhatsApp.
7. Phlebotomists may need to call customers for directions.
8. Failed visits may not be reported until the end of the round.
9. Approximately one in six home visits fails.
10. Each failed visit can cost approximately 40 minutes during busy morning operations.

These operational conditions should be considered while designing the Phase 1 workflows.

---

## 7. Technical and Research Dependencies

The following points are not fully specified in the available BRD information and require clarification.

| ID | Dependency | Clarification Required |
|---|---|---|
| D01 | Application Platform | Web application, mobile application, or both? |
| D02 | User Authentication | What login and verification methods are required? |
| D03 | Notifications | Should confirmation be sent through SMS, WhatsApp, or another channel? |
| D04 | Data Storage | What customer and appointment data retention rules apply? |
| D05 | Staff Devices | What devices will coordinators and phlebotomists use? |
| D06 | Existing Systems | Does CareLine need to integrate with an existing laboratory system? |
| D07 | Access Control | What permissions should each staff role receive? |
| D08 | Network Availability | What should happen when a user temporarily loses connectivity? |

---

## 8. Open Questions Requiring Client Confirmation

1. What is the exact expected-arrival-time precision?
2. What is the cancellation and rescheduling cutoff?
3. How should customers specify tests digitally?
4. What priority should fasting customers receive at centres?
5. Are failed visits chargeable in any situation?
6. What does REACHED mean if a phlebotomist arrives before the collection window?
7. What are the data retention and privacy requirements?
8. What communication channels should be used for appointment updates?

---

## 9. Research Limitations

- Audio recordings were not made because participants did not permit recording.
- The actual interview notes must be reviewed and synthesised before participant feedback is used to     validate the proposed personas, user flows, and design recommendations.
- No unverified participant quotations or experiences should be presented as research evidence.
- Client confirmation is still required for unresolved business rules, technical dependencies, and operational questions.

---

## 10. Conclusion

CareLine Phase 1 must be planned around the documented operational requirements, business rules, and constraints of Niramaya Diagnostics.The project team should validate proposed assumptions, resolve open questions, and confirm technical dependencies before finalising the system requirements.

The six completed customer and staff interviews should be synthesised using the original handwritten notes. Verified findings should be incorporated into the relevant research and design documents.This document should be updated whenever new information is confirmed through client discussions, operational clarification, or actual user research.
