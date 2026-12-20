
# Proyek UAS Kelompok 2
## Manajemen Proses dan Monitoring Kinerja Sistem Linux

Proyek ini dibuat untuk memenuhi tugas Ujian Akhir Semester mata kuliah Sistem Operasi. Proyek berfokus pada pengelolaan proses dan pemantauan kinerja sistem Linux menggunakan Debian 13.

### 👥 Anggota Kelompok

| No. | Nama | NIM |
|---|---|---|
| 1 | M. Hafizh Alfauzi | 312410501 |
| 2 | Dira Rohmaeni | 312410465 |
| 3 | Leni | 312410442 |

### 🎯 Tujuan Proyek

- Memahami proses dan thread pada Linux.
- Memantau penggunaan CPU, RAM, dan sistem.
- Mengelola serta menghentikan proses.
- Mengatur prioritas proses menggunakan `nice` dan `renice`.
- Membuat script Bash untuk monitoring otomatis.

### 🖥️ Lingkungan Pengujian

- OS: Debian 13 (Trixie)
- Virtualisasi: Oracle VM VirtualBox
- RAM: 2048 MB
- CPU: 2 Core
- Hostname: `kelompok2-proses`

### 🛠️ Tools yang Digunakan

`ps`, `pstree`, `top`, `htop`, `free`, `uptime`, `pgrep`, `kill`, `nice`, `renice`, dan `stress`.

### ⚙️ Implementasi Proyek

1. **Analisis Proses dan Thread**  
   Mengidentifikasi proses, thread, dan hubungan antarproses.

2. **Monitoring Sistem**  
   Memantau penggunaan CPU, RAM, dan melakukan pengujian beban sistem.

3. **Manajemen Proses**  
   Menjalankan dan menghentikan proses menggunakan perintah `kill`.

4. **Pengaturan Prioritas Proses**  
   Menguji pengaruh `nice` dan `renice` terhadap prioritas proses.

5. **Monitoring Otomatis**  
   Membuat script Bash untuk mencatat informasi penggunaan sumber daya sistem ke dalam file log.

### 📁 File Proyek

- `monitor_proses.sh` — Script monitoring otomatis.
- `hasil_monitoring.log` — Hasil pencatatan monitoring.
- `Laporan_Kelompok2.pdf` — Laporan lengkap proyek.

### ✅ Kesimpulan

Melalui proyek ini, kelompok berhasil mempraktikkan manajemen proses dan monitoring kinerja sistem Linux, mulai dari analisis proses hingga otomatisasi monitoring menggunakan Bash.

---

**Mata Kuliah:** Sistem Operasi (FE305 / TIF502)  
**Dosen Pengampu:** Donny Maulana, S.Kom., M.M.S.I.  
**Program Studi:** Teknik Informatika  
**Tahun Akademik:** 2026/2027
