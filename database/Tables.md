# Database Tables

This solution uses Microsoft Dataverse as the primary data platform.

---

## Customers

Stores customer information.

Columns:

- Customer ID
- Customer Name
- Phone Number

---

## Branches

Stores AutoCare branch information.

Columns:

- Branch Name
- Address
- City
- Phone Number

---

## Services

Stores available automotive services.

Columns:

- Service Name
- Description
- Price
- Estimated Duration

---

## Branch Services

Represents the relationship between branches and services.

Purpose:

Determines which services are available in each branch.

Relationships:

- Branch → Lookup
- Service → Lookup

---

## Service Appointments

Stores customer appointments.

Columns:

- Appointment Number
- Customer
- Branch
- Service
- Appointment Date
- Appointment Status

---

## Relationships

Customer (1)

↓

Service Appointment (\*)

Branch (1)

↓

Branch Service (\*)

Service (1)

↓

Branch Service (\*)

Branch (1)

↓

Service Appointment (\*)

Service (1)

↓

Service Appointment (\*)
