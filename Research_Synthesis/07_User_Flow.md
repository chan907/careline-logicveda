
# CareLine – User Flows

## 1. Purpose

This document describes the proposed user flows for the CareLine system. It explains how customers and staff can interact with the system during appointment booking, rescheduling, cancellation, and sample collection.

These flows are based on the requirements and current operational process documented in the Niramaya Diagnostics BRD. They are proposed flows and must be validated with the client and actual users.

---

## 2. Customer Flow – Home Collection Booking

**Primary user:** Customer or family member

**Goal:** Book a home sample collection appointment.

### Proposed steps

1. Customer opens CareLine or contacts the booking desk.
2. Customer selects home collection.
3. Customer provides patient details and contact number.
4. Customer provides the required tests or shares a prescription.
5. Booking staff verifies the requested tests and prices.
6. Customer provides the complete collection address and landmarks.
7. Customer selects an available one-hour collection window.
8. System records the booking.
9. Customer receives booking confirmation and preparation instructions.
10. Booking appears in the coordinator's daily appointment list.

### Possible exceptions

- If no suitable slot is available, the customer should be offered another available window.
- If required details are missing, the booking should be marked incomplete until they are provided.
- If the network is unavailable, the user should be informed that the booking has not yet been confirmed.
- If a possible duplicate booking is detected, the user or coordinator should verify it before proceeding.

---

## 3. Customer Flow – Centre Visit

**Primary user:** Customer

**Goal:** Visit a diagnostic centre and provide a sample.

### Proposed steps

1. Customer chooses a diagnostic centre.
2. Customer provides patient details and required tests.
3. Customer receives applicable preparation instructions.
4. Customer visits the selected centre.
5. Front desk verifies the booking or registers the walk-in customer.
6. Customer joins the appropriate queue.
7. Customer waits for their turn.
8. Sample collection is completed.

### Possible exceptions

- Customer arrives without a booking.
- Customer has not followed fasting instructions.
- Customer reaches the centre during a busy period.
- Customer has incomplete booking or patient information.

The exact queue-priority rules for fasting and booked customers require confirmation from the client.

---

## 4. Coordinator Flow – Phone or WhatsApp Booking

**Primary user:** Home collection coordinator

**Goal:** Record and manage customer bookings.

### Proposed steps

1. Coordinator receives a call or WhatsApp message.
2. Coordinator collects patient and contact details.
3. Coordinator records the requested tests or prescription information.
4. Coordinator confirms test details and prices.
5. Coordinator collects the complete address and landmarks.
6. Coordinator checks the available collection window.
7. Coordinator confirms the booking with the customer.
8. Coordinator adds the appointment to the daily list.
9. Coordinator prepares the daily assignment list for phlebotomists.

### Important rule

The coordinator must not interpret prescriptions or suggest additional tests. The reason for the test should not be requested.

---

## 5. Customer Flow – Reschedule Appointment

**Primary user:** Customer or coordinator

**Goal:** Change an existing appointment.

### Proposed steps

1. Customer contacts the booking desk or uses the proposed rescheduling option.
2. Customer provides the booking reference or registered phone number.
3. System or coordinator retrieves the existing appointment.
4. Customer requests a new collection window.
5. Available slots are checked.
6. Customer confirms the new window.
7. Appointment details are updated.
8. Customer receives updated confirmation.

### Possible exceptions

- The requested slot is unavailable.
- The booking cannot be identified.
- The appointment is already completed or cancelled.
- The rescheduling cutoff has not yet been defined by the client.

---

## 6. Customer Flow – Cancel Appointment

**Primary user:** Customer or coordinator

**Goal:** Cancel an existing appointment.

### Proposed steps

1. Customer contacts the booking desk or uses the proposed cancellation option.
2. Customer provides booking details.
3. Existing appointment is retrieved.
4. Customer confirms the cancellation.
5. Appointment status is updated to Cancelled.
6. Customer receives cancellation confirmation.
7. The coordinator's daily list reflects the cancellation.

### Possible exceptions

- Booking details cannot be found.
- Appointment has already been completed.
- Cancellation is requested after the permitted cutoff.

**Open question:** The cancellation cutoff and any applicable charges must be confirmed by the client.

---

## 7. Home Collection Flow – Phlebotomist

**Primary user:** Phlebotomist

**Goal:** Reach the customer and complete sample collection.

### Proposed steps

1. Coordinator prepares the daily assignment list.
2. Phlebotomist receives assigned appointments.
3. Phlebotomist travels to the customer's address.
4. Phlebotomist contacts the customer if directions are needed.
5. Phlebotomist reaches the customer's location.
6. Phlebotomist contacts the customer and waits according to the business rules.
7. Customer confirms availability and preparation requirements.
8. Sample collection is completed.
9. Visit status is updated.

### Failed visit handling

According to the BRD:

- The phlebotomist waits for 5 minutes at the door.
- The phlebotomist calls the customer twice.
- If the customer is unavailable, the visit is marked as failed.
- The reason for the failed visit should be recorded.

Possible reasons include:

- Customer is not at home.
- Customer has eaten before a fasting test.
- Address cannot be located.
- Customer has already visited the centre.

The current process may delay reporting failed visits until the end of the round. CareLine should support timely status updates.

---

## 8. Important Error and Exception States

| Situation | Expected system response |
|---|---|
| No available slot | Show that the requested slot is unavailable and allow another slot to be considered. |
| Network unavailable | Inform the user that the booking is not confirmed. |
| Wrong phone number | Ask the user or coordinator to verify the contact number. |
| Possible duplicate booking | Ask for verification before creating another booking. |
| Incomplete address | Request missing address details or landmarks. |
| Customer not available | Allow the phlebotomist to record a failed visit. |
| Customer has eaten before fasting test | Follow the BRD rule: offer a non-fasting test only where the doctor allows, or arrange a new window. |
| Customer cannot be located | Record the failed visit reason. |
| Appointment cancelled | Update the appointment status and coordinator list. |

---

## 9. Key Business Rules Affecting User Flows

- Home collection hours: 6:00 AM–11:00 AM and 4:00 PM–6:00 PM.
- Centre operating hours: 7:00 AM–8:00 PM.
- Home collection appointments use a one-hour time window.
- Fasting duration: 8–12 hours, with water allowed.
- Fasting beyond 14 hours is not acceptable.
- Children under 5 years are not eligible for home collection.
- Phlebotomist waits 5 minutes and calls twice before marking a visit as failed.
- Home collection visit charge is waived for bookings above ₹800.

---

## 10. Open Questions for Client Confirmation

1. What is the exact expected-arrival-time precision customers should receive?
2. What is the cancellation and rescheduling cutoff?
3. How should customers specify tests when booking digitally?
4. What priority should fasting customers receive at diagnostic centres?
5. Are failed visits chargeable in any situation?
6. What does the REACHED status mean if the phlebotomist arrives before the appointment window?

---

## 11. Scope and Limitations
These flows focus on appointment booking and sample collection for CareLine Phase 1.

The following are outside the current Phase 1 scope:

Diagnostic report generation and delivery.

Payment processing.

Phlebotomist route planning and optimisation.

Visual design and branding.

The proposed flows are primarily based on the Niramaya Diagnostics BRD, Version 1.0.

Six customer and staff interviews have also been conducted using handwritten notes. Audio recordings were not made because participants did not permit recording.

The interview notes must be reviewed and synthesised before their findings are used to validate or modify these proposed flows. Open business questions must be confirmed with the client before finalising the relevant design decisions.
