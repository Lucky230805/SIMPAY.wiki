# 05. Product Requirements Document

## Background

Dokter dan perawat masih menghadapi pengelolaan administrasi dan informasi pasien yang dilakukan secara manual. Kondisi ini membuat pencarian data membutuhkan waktu, meningkatkan beban administrasi, dan meningkatkan risiko kesalahan pencatatan.

SIMPAY dibuat untuk membantu mengelola informasi pasien dan pelayanan klinik secara lebih cepat dan terstruktur.

## Objective

Membantu dokter dan perawat mengakses informasi pasien dengan lebih cepat sehingga proses pelayanan menjadi lebih efisien dan terstruktur.

## Target User

- Dokter
- Perawat

## User Needs

1. Mencari data pasien dengan cepat.
2. Mengakses informasi dan rekam medis pasien dengan mudah.
3. Mengelola data dan antrean pasien secara lebih terstruktur.

## Functional Requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-001 | User dapat mencari data pasien | Must |
| FR-002 | User dapat melihat detail pasien | Must |
| FR-003 | User dapat melihat rekam medis pasien | Must |
| FR-004 | User dapat melihat dan mengelola antrean pemeriksaan | Must |
| FR-005 | User dapat mengelola data pasien | Must |
| FR-006 | User dapat melihat resep dan obat | Should |
| FR-007 | User dapat melihat laporan pelayanan | Should |

## Non-Functional Requirements

- Performance: Informasi utama harus dapat ditampilkan dengan cepat.
- Security: Data pasien harus hanya dapat diakses oleh user yang memiliki hak akses.
- Accessibility: Interface mudah dipahami dan digunakan.
- Reliability: Data yang disimpan harus konsisten dan dapat diakses saat dibutuhkan.

## MVP Requirements

MVP minimal harus memiliki:

- Dashboard
- Data Pasien
- Pencarian Pasien
- Detail Pasien
- Antrean Pemeriksaan
- Rekam Medis

## Acceptance Criteria

Product dianggap memenuhi requirement apabila:

- User dapat mencari pasien.
- User dapat membuka detail pasien.
- User dapat melihat rekam medis.
- User dapat melihat antrean pemeriksaan.
- User dapat menyelesaikan core user flow tanpa bantuan.
- Informasi pasien ditampilkan secara jelas dan terstruktur.

## Out of Scope

- Payment
- Integrasi BPJS
- Integrasi dengan rumah sakit atau sistem eksternal
- Mobile application
- Fitur di luar core experience