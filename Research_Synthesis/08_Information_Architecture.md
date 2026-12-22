
# CareLine – Information Architecture

## 1. Purpose

This document defines the proposed information architecture for CareLine Phase 1. It organizes the system's information and features into logical sections for customers, coordinators, phlebotomists, and diagnostic centre staff.

This structure is a proposal based on the Niramaya Diagnostics BRD. It requires validation with the client before implementation.

---

## 2. User Roles

| User Role | Main Responsibility |
|---|---|
| Customer | Book and manage diagnostic appointments. |
| Family Member | Book appointments on behalf of another patient. |
| Home Collection Coordinator | Manage home collection bookings and daily assignments. |
| Phlebotomist | View assigned visits and update visit status. |
| Centre Front Desk | Manage centre bookings and walk-in registrations. |
| Management | Monitor operational information and performance. |

---

## 3. Customer Information Architecture

### Main Sections

1. Home
2. Book Appointment
3. My Appointments
4. Appointment Details
5. Customer and Patient Details
6. Help and Support

### Proposed Navigation Structure

- **Home**
  - Book a Home Collection
  - Book a Centre Visit
  - View Existing Appointments

- **Book Appointment**
  - Select Appointment Type
  - Enter Patient Details
  - Enter Tests or Prescription Details
  - Select Date and Time
  - Enter Address (for home collection)
  - Review Booking
  - Confirmation

- **My Appointments**
  - Upcoming Appointments
  - Appointment Details
  - Reschedule Appointment
  - Cancel Appointment

- **Help and Support**
  - Preparation Instructions
  - Contact Booking Desk

---

## 4. Coordinator Information Architecture

### Main Sections

1. Dashboard
2. New Booking
3. Appointment Management
4. Daily Assignment List
5. Customer Information
6. Visit Status

### Proposed Navigation Structure

- **Dashboard**
  - Today's Appointments
  - Pending Bookings
  - Confirmed Bookings
  - Failed Visits

- **New Booking**
  - Customer Details
  - Patient Details
  - Test Information
  - Address and Landmark
  - Available Collection Window
  - Booking Confirmation

- **Appointment Management**
  - View Appointments
  - Search Appointment
  - Update Appointment
  - Reschedule Appointment
  - Cancel Appointment

- **Daily Assignment List**
  - View Daily Bookings
  - View Customer Address
  - View Collection Window
  - View Assigned Phlebotomist

- **Visit Status**
  - Scheduled
  - Assigned
  - Reached
  - Completed
  - Failed

Note: The exact status definitions and assignment workflow require client confirmation.

---

## 5. Phlebotomist Information Architecture

### Main Sections

1. My Assignments
2. Appointment Details
3. Customer Contact Information
4. Visit Status Update

### Proposed Navigation Structure

- **My Assignments**
  - Today's Assigned Visits
  - Upcoming Visits

- **Appointment Details**
  - Patient Name
  - Contact Number
  - Collection Address
  - Landmark
  - Collection Window
  - Preparation Instructions

- **Visit Status Update**
  - Reached
  - Completed
  - Failed
  - Failed Visit Reason

The Phase 1 architecture does not include route planning or route optimization.

---

## 6. Centre Front Desk Information Architecture

### Main Sections

1. Centre Dashboard
2. Appointment Search
3. Walk-in Registration
4. Customer Details
5. Queue Management

### Proposed Navigation Structure

- **Centre Dashboard**
  - Today's Appointments
  - Booked Customers
  - Walk-in Customers

- **Appointment Search**
  - Search by Booking Reference
  - Search by Phone Number
  - View Appointment Details

- **Walk-in Registration**
  - Patient Details
  - Test Details
  - Registration Confirmation

- **Queue Management**
  - View Waiting Customers
  - Update Customer Progress

The exact queue-priority rules require confirmation from the client.

---

## 7. Management Information Architecture

### Proposed Sections

1. Operational Overview
2. Appointment Summary
3. Home Collection Summary
4. Centre Activity Summary

These sections are proposed for operational visibility. The specific management dashboard metrics and reporting requirements need client confirmation.

---

## 8. Overall Information Hierarchy

CareLine
│
├── Customer
│   ├── Home
│   ├── Book Appointment
│   ├── My Appointments
│   └── Help and Support
│
├── Coordinator
│   ├── Dashboard
│   ├── New Booking
│   ├── Appointment Management
│   ├── Daily Assignment List
│   └── Visit Status
│
├── Phlebotomist
│   ├── My Assignments
│   ├── Appointment Details
│   └── Visit Status Update
│
├── Centre Front Desk
│   ├── Centre Dashboard
│   ├── Appointment Search
│   ├── Walk-in Registration
│   └── Queue Management
│
└── Management
    ├── Operational Overview
    ├── Appointment Summary
    └── Centre Activity Summary

---

## 9. Phase 1 Scope Considerations

The information architecture focuses on appointment booking and collection coordination.

The following are excluded from Phase 1:

- Diagnostic report generation and delivery.
- Payment processing.
- Route planning and optimization.
- Visual design and branding.

---

## 10. Open Questions

1. Will customers use a web application, mobile application, WhatsApp, or a combination?
2. Will phlebotomists access CareLine through a separate interface?
3. What information should be visible to management?
4. Should centre front desk staff manage queues directly in CareLine?
5. What permissions should each staff role have?
6. Which appointment statuses should be available to customers?

---

## 11. Validation

This information architecture is a proposed structure derived primarily from the Niramaya Diagnostics BRD, Version 1.0.Six customer and staff interviews have been conducted using handwritten notes. Audio recordings were not made because participants did not permit recording.

The interview notes should be reviewed and synthesised before using participant feedback to validate or modify the proposed navigation structure.

The final user roles, permissions, navigation, management requirements, and appointment statuses must be confirmed with the client before 
