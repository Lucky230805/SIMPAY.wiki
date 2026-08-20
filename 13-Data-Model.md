# 13. Data Model

## Entities

### User

| Field | Type | Required |
|---|---|---|
| id | INTEGER | Yes |
| name | TEXT | Yes |
| role | TEXT | Yes |
| email | TEXT | Yes |
| password | TEXT | Yes |

### Patient

| Field | Type | Required |
|---|---|---|
| id | INTEGER | Yes |
| name | TEXT | Yes |
| date_of_birth | DATE | Yes |
| gender | TEXT | Yes |
| address | TEXT | No |
| phone | TEXT | No |

### Medical Record

| Field | Type | Required |
|---|---|---|
| id | INTEGER | Yes |
| patient_id | INTEGER | Yes |
| examination_date | DATE | Yes |
| complaint | TEXT | No |
| diagnosis | TEXT | No |
| treatment | TEXT | No |
| notes | TEXT | No |

### Queue

| Field | Type | Required |
|---|---|---|
| id | INTEGER | Yes |
| patient_id | INTEGER | Yes |
| queue_number | INTEGER | Yes |
| status | TEXT | Yes |
| date | DATE | Yes |

### Prescription

| Field | Type | Required |
|---|---|---|
| id | INTEGER | Yes |
| patient_id | INTEGER | Yes |
| medical_record_id | INTEGER | Yes |
| medicine_name | TEXT | Yes |
| dosage | TEXT | Yes |
| instructions | TEXT | No |

## Relationships

```text
User
  │
  └── manages
        ↓
      Patient
        │
        ├── Medical Record
        │
        ├── Queue
        │
        └── Prescription