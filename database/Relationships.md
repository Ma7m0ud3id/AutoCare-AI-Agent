# Database Relationships

This document describes the relationships between the Microsoft Dataverse tables used in the **AutoCare AI Assistant** solution.

---

# Entity Relationship Diagram (ERD)

```text
                    +----------------+
                    |    Branch      |
                    +----------------+
                    | Branch ID      |
                    | Name           |
                    | City           |
                    | Address        |
                    | Phone          |
                    +--------+-------+
                             |
                             | 1
                             |
                             | *
                    +--------v--------+
                    | Branch Service  |
                    +-----------------+
                    | Branch (Lookup) |
                    | Service (Lookup)|
                    +--------+--------+
                             |
                             | *
                             |
                             | 1
                    +--------v--------+
                    |    Service      |
                    +-----------------+
                    | Service ID      |
                    | Name            |
                    | Price           |
                    | Duration        |
                    +-----------------+


                    +----------------+
                    |    Customer    |
                    +----------------+
                    | Customer ID    |
                    | Name           |
                    | Phone Number   |
                    +--------+-------+
                             |
                             | 1
                             |
                             | *
                    +--------v----------------------+
                    |     Service Appointment       |
                    +-------------------------------+
                    | Appointment Number            |
                    | Appointment Date              |
                    | Appointment Status            |
                    | Customer (Lookup)             |
                    | Branch (Lookup)               |
                    | Service (Lookup)              |
                    +-------------------------------+
```

---

# Relationship Details

## Customer → Service Appointment

Relationship Type

One-to-Many (1:N)

Description

One customer can create multiple service appointments.

Lookup Column

```text
Customer
```

---

## Branch → Service Appointment

Relationship Type

One-to-Many (1:N)

Description

Each appointment belongs to a single AutoCare branch.

Lookup Column

```text
Branch
```

---

## Service → Service Appointment

Relationship Type

One-to-Many (1:N)

Description

Each appointment is created for one service.

Lookup Column

```text
Service
```

---

## Branch → Branch Service

Relationship Type

One-to-Many (1:N)

Description

Each branch can provide multiple services.

Lookup Column

```text
Branch
```

---

## Service → Branch Service

Relationship Type

One-to-Many (1:N)

Description

A service can be available in multiple branches.

Lookup Column

```text
Service
```

---

# AI Workflow

The AI assistant follows this workflow when booking an appointment.

```text
User Request
      │
      ▼
Find Customer
      │
      ▼
Create Customer (if not found)
      │
      ▼
Find Branch
      │
      ▼
Find Service
      │
      ▼
Validate Service Availability
      │
      ▼
Create Service Appointment
      │
      ▼
Return Confirmation
```

---

# Data Integrity

The solution uses Dataverse Lookup relationships to maintain referential integrity.

The AI assistant never creates lookup values manually.

Instead, it:

* Retrieves existing Dataverse records.
* Uses the returned lookup records.
* Creates appointments with valid references only.

---

# Security Considerations

Customer information is protected.

The assistant never exposes:

* Customer phone numbers
* Customer records
* Appointment history
* Internal Dataverse identifiers

unless the request is authorized.

---

# Design Goals

* Normalize business data.
* Avoid duplicate records.
* Use Dataverse lookup relationships.
* Support AI orchestration through Microsoft Copilot Studio.
* Ensure scalability for future integrations such as Power Automate and Dynamics 365 Customer Service.
