# 06. Product Specification

## Feature

Data Pasien & Rekam Medis

## Objective

Membantu dokter dan perawat mencari serta mengakses informasi pasien dengan cepat dan terstruktur.

## User

- Dokter
- Perawat

## User Story

> Sebagai dokter atau perawat, saya ingin mencari dan melihat data pasien agar dapat mengakses informasi pasien dengan cepat.

## User Flow

1. User membuka menu Data Pasien.
2. User mencari pasien berdasarkan nama atau informasi pasien.
3. Sistem menampilkan hasil pencarian.
4. User memilih pasien.
5. Sistem menampilkan detail pasien.
6. User membuka Rekam Medis.
7. Sistem menampilkan riwayat pemeriksaan pasien.

## Business Rules

- Hanya user yang memiliki akses yang dapat melihat data pasien.
- Data pasien harus tersimpan secara terstruktur.
- User hanya dapat melakukan tindakan sesuai hak aksesnya.

## UI Requirements

- Menampilkan daftar pasien.
- Menyediakan kolom pencarian.
- Menampilkan detail pasien dalam layout yang jelas.
- Menampilkan riwayat rekam medis.
- Menggunakan navigasi yang konsisten.

## Data Requirements

Data pasien minimal mencakup:

- ID Pasien
- Nama
- Tanggal Lahir
- Jenis Kelamin
- Alamat
- Nomor Telepon

Data rekam medis minimal mencakup:

- Tanggal Pemeriksaan
- Keluhan
- Diagnosis
- Tindakan
- Catatan

## Acceptance Criteria

- [ ] User dapat membuka menu Data Pasien.
- [ ] User dapat mencari pasien.
- [ ] Sistem menampilkan hasil pencarian yang sesuai.
- [ ] User dapat membuka detail pasien.
- [ ] User dapat melihat riwayat rekam medis.
- [ ] Informasi pasien ditampilkan dengan jelas.

## Edge Cases

- Data pasien tidak ditemukan.
- Kolom pencarian kosong.
- Data pasien belum memiliki rekam medis.
- Terjadi kesalahan saat mengambil data.