# 09. Feature Specification

## Feature List

| ID | Feature | Priority | Status |
|---|---|---|---|
| F-001 | Data Pasien | Must | Planned |
| F-002 | Rekam Medis | Must | Planned |
| F-003 | Antrean Pemeriksaan | Must | Planned |
| F-004 | Resep & Obat | Should | Planned |
| F-005 | Laporan | Should | Planned |

## Feature Details

### F-001 — Data Pasien

**Objective:**  
Membantu user mencari dan mengakses informasi pasien dengan cepat.

**User:**  
- Dokter
- Perawat

**Input:**  
Nama atau informasi pasien yang ingin dicari.

**Process:**  
Sistem menerima kata kunci pencarian dan menampilkan data pasien yang sesuai.

**Output:**  
Daftar dan detail informasi pasien.

**Business Rules:**
- Data pasien hanya dapat diakses oleh user yang memiliki hak akses.
- Data pasien harus ditampilkan secara terstruktur.

**Acceptance Criteria:**
- [ ] User dapat mencari pasien.
- [ ] Sistem menampilkan hasil pencarian.
- [ ] User dapat membuka detail pasien.

---

### F-002 — Rekam Medis

**Objective:**  
Membantu user melihat riwayat pemeriksaan pasien.

**User:**  
- Dokter
- Perawat

**Input:**  
Data pasien yang dipilih.

**Process:**  
Sistem mengambil dan menampilkan riwayat pemeriksaan pasien.

**Output:**  
Informasi riwayat rekam medis pasien.

**Business Rules:**
- Rekam medis hanya dapat diakses oleh user yang memiliki hak akses.
- Riwayat pemeriksaan ditampilkan berdasarkan data yang tersimpan.

**Acceptance Criteria:**
- [ ] User dapat membuka rekam medis.
- [ ] Sistem menampilkan riwayat pemeriksaan.
- [ ] Informasi pemeriksaan ditampilkan dengan jelas.

---

### F-003 — Antrean Pemeriksaan

**Objective:**  
Membantu user mengelola antrean pasien secara lebih terstruktur.

**User:**  
- Dokter
- Perawat

**Input:**  
Data pasien dan status antrean.

**Process:**  
Sistem menampilkan daftar antrean dan status pemeriksaan pasien.

**Output:**  
Daftar antrean dan status pasien.

**Business Rules:**
- Setiap pasien memiliki status antrean.
- Status antrean diperbarui sesuai proses pelayanan.

**Acceptance Criteria:**
- [ ] User dapat melihat antrean.
- [ ] User dapat melihat status pasien.
- [ ] Status antrean dapat diperbarui.

---

### F-004 — Resep & Obat

**Objective:**  
Membantu user melihat informasi resep dan obat pasien.

**User:**  
- Dokter
- Perawat

**Input:**  
Data resep pasien.

**Process:**  
Sistem menampilkan informasi resep dan obat.

**Output:**  
Nama obat, dosis, dan aturan penggunaan.

**Business Rules:**
- Resep terkait dengan pasien yang dipilih.

**Acceptance Criteria:**
- [ ] User dapat melihat resep.
- [ ] Informasi obat ditampilkan dengan jelas.

---

### F-005 — Laporan

**Objective:**  
Membantu admin melihat ringkasan pelayanan klinik.

**User:**  
- Admin Klinik

**Input:**  
Periode laporan.

**Process:**  
Sistem memproses data pelayanan berdasarkan periode yang dipilih.

**Output:**  
Ringkasan laporan pelayanan.

**Business Rules:**
- Laporan hanya menampilkan data sesuai periode yang dipilih.

**Acceptance Criteria:**
- [ ] User dapat memilih periode laporan.
- [ ] Sistem menampilkan laporan pelayanan.