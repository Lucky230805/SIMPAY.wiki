# 14. API Specification

## Base URL

`/api`

## Endpoints

### GET /api/patients

**Purpose:** Mengambil daftar data pasien.

**Response:**

```json
{
  "data": [
    {
      "id": 1,
      "name": "Nama Pasien",
      "date_of_birth": "1990-01-01",
      "gender": "Male"
    }
  ]
}