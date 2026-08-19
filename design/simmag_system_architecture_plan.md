# RANCANGAN SISTEM: SIMMAG STIK INDONESIA JAYA
Sistem Informasi Monitoring dan Manajemen Magang Mahasiswa

## 1. Analisis Kebutuhan Sistem
SIMMAG dirancang untuk mendigitalisasi seluruh siklus magang di STIK Indonesia Jaya, mulai dari pendaftaran hingga penerbitan sertifikat. Sistem ini mengintegrasikan 7 aktor utama dengan Role-Based Access Control (RBAC) yang ketat.

### Daftar Aktor & Peran:
1. **Super Admin**: Manajemen sistem, konfigurasi global, audit log, dan backup.
2. **Admin/Koordinator Magang**: Verifikasi pengajuan, penempatan mahasiswa, manajemen data mitra.
3. **Kaprodi/Pimpinan**: Monitoring dashboard, rekapitulasi data untuk akreditasi, laporan strategis.
4. **Dosen Pembimbing**: Bimbingan online, monitoring progress, validasi laporan, penilaian akademik.
5. **Mahasiswa**: Pengajuan magang, absensi geofencing, pengisian logbook, bimbingan, upload laporan.
6. **Pembimbing Lapangan**: Validasi kehadiran & logbook di lokasi, penilaian lapangan.
7. **PIC Tempat Magang (Mitra)**: Manajemen profil instansi dan kuota penempatan.

---

## 2. User Flow & Sitemap

### User Flow Utama (Happy Path):
1. **Pendaftaran**: Mahasiswa login -> Cek syarat (otomatis) -> Pilih tempat magang -> Upload dokumen -> Submit.
2. **Verifikasi**: Admin cek dokumen -> Approve -> Set Dosen Pembimbing & Pembimbing Lapangan.
3. **Pelaksanaan**: Mahasiswa Check-in (GPS) -> Kegiatan -> Logbook -> Check-out.
4. **Monitoring**: Dosen/Pembimbing Lapangan validasi logbook & bimbingan secara periodik.
5. **Penyelesaian**: Upload Laporan Akhir -> Penilaian (Dosen + Mitra) -> Kelulusan -> Cetak Sertifikat.

### Sitemap:
- **Public**: Landing Page, Panduan, Daftar Mitra, Verifikasi Sertifikat (QR).
- **Auth**: Login (Internal/Google SSO), Lupa Password.
- **Shared**: Profile, Notification Center, Chat/Messages.
- **Mahasiswa**: Dashboard, Pengajuan, Absensi, Logbook, Bimbingan, Laporan, Sertifikat.
- **Dosen**: Dashboard Monitoring, Daftar Mahasiswa Bimbingan, Validasi, Bimbingan, Penilaian.
- **Admin**: Dashboard Statistik, Verifikasi, Penempatan, Master Data (Dosen, Mhs, Prodi, Mitra), Laporan.

---

## 3. ERD & Struktur Database (Key Tables)

### Tabel Utama:
- `users`: ID, username, email, password, role_id, sso_id, status.
- `students`: ID, user_id, nim, name, prodi_id, specialization_id, ipk, total_sks, semester, photo.
- `lecturers`: ID, user_id, nidn, name, prodi_id, quota, phone.
- `internship_places`: ID, name, address, lat, lng, radius, pic_name, pic_contact, quota_total, status.
- `internship_applications`: ID, student_id, period_id, place_id, status (Draft/Pending/Approved/Rejected), documents_path.
- `placements`: ID, application_id, student_id, place_id, lecturer_id, supervisor_id, start_date, end_date.
- `attendance`: ID, placement_id, check_in_time, check_out_time, lat_in, lng_in, photo_in, status (In Area/Out).
- `logbooks`: ID, placement_id, date, activity, description, photo, status (Pending/Approved/Revision).
- `assessments`: ID, placement_id, aspect_id, score, weight, final_score.

---

## 4. Arsitektur Sistem & Folder

### Teknologi:
- **Backend**: PHP 8.2 (CodeIgniter 4)
- **Frontend**: Tailwind CSS + Flowbite UI Components
- **Maps**: Leaflet.js + OpenStreetMap
- **Charts**: Chart.js
- **Database**: MariaDB/MySQL

### Struktur Folder (CI4 Standard):
- `/app`: Logic (Controllers, Models, Views, Filters)
- `/public`: Assets (CSS, JS, Images, Uploads)
- `/writable`: Logs, Session, Cache, Temp Uploads
- `/database`: Migrations & Seeds

---

## 5. Rencana Implementasi (7 Phase)

| Phase | Fokus | Output Utama |
|---|---|---|
| **Phase 1** | Foundation | Auth, RBAC, Master Data (Mhs, Dosen, Prodi), Dashboard Dasar. |
| **Phase 2** | Pre-Internship | Periode Magang, Pendaftaran, Verifikasi, Penempatan. |
| **Phase 3** | Core Activity | Absensi (Geofencing), Logbook Digital, Validasi Lapangan. |
| **Phase 4** | Monitoring | Bimbingan Online, Monitoring Real-time, Kunjungan Dosen, Early Warning. |
| **Phase 5** | Evaluation | Upload Laporan Akhir, Penilaian Multi-Aspek (Dosen + Mitra). |
| **Phase 6** | Completion | Sertifikat Digital + QR, Laporan Rekapitulasi, Dashboard Pimpinan. |
| **Phase 7** | Optimization | AI Assistant, Security Hardening, Integrasi SIAKAD API. |

---
**Status: RANCANGAN SELESAI.**
Siap dilanjutkan ke **PHASE 1: Authentication, Role, Permission, Database, Master Data, dan Dashboard.**