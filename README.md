
# Proyek Kelompok 2: Manajemen Proses dan Monitoring Kinerja Sistem Linux

Repositori/folder ini berisi dokumentasi lengkap praktikum mata kuliah **Sistem Operasi Linux** yang membahas mulai dari persiapan lingkungan, instalasi paket, manajemen proses (hierarki, *thread*, sinyal `kill`, penjadwalan prioritas `nice`/`renice`), pengujian beban (`stress`), hingga pembuatan skrip otomatisasi monitoring kinerja sistem (`monitor_proses.sh`) pada **Debian 13 (Trixie)**.

## 👥 Identitas Kelompok

- **Kelompok:** Kelompok 2
- **Mata Kuliah:** Sistem Operasi (FE305 / TIF502) — Teknik Informatika (Semester 5)
- **Dosen Pengampu:** Donny Maulana, S.Kom., M.M.S.I.
- **Tahun Akademik:** 2026/2027

### Anggota Kelompok

1. M. Hafizh Alfauzi — 312410501 (Koordinator & Pendahuluan)
2. Dira Rohmaeni — 312410465 (Landasan Teori & Perancangan)
3. Leni — 312410442 (Implementasi & Script Bash)

---

## 🖥️ Lingkungan & Spesifikasi VM

- **Hypervisor:** Oracle VM VirtualBox
- **Nama VM / Hostname:** `kelompok2-proses`
- **Sistem Operasi:** Debian 13 (Trixie) Linux
- **Spesifikasi:** 2 vCPU, 2048 MB RAM, Swap ±1.1 GB
- **Utilitas yang Digunakan:** `ps`, `pstree`, `top`, `htop`, `free`, `uptime`, `pgrep`, `kill`, `nice`, `renice`, `stress`, `nano`, dan `bash`

---

## 📁 Struktur Berkas Pengumpulan

```text
Kelompok2_ManajemenProses/
├── Laporan_Kelompok2.pdf
├── monitor_proses.sh
├── hasil_monitoring.log
├── README.md
└── screenshot/
```

---

## ⚙️ Tahap 0: Persiapan & Instalasi Paket

Masuk sebagai administrator (`root`) di terminal VM Debian dan pastikan seluruh paket pengujian tersedia:

```bash
sudo su -
apt update && apt install -y htop stress psmisc
```

---

## 🧪 Panduan Lengkap Skenario Praktikum

### Skenario 1: Analisis Proses, Thread, dan Hierarki

```bash
ps aux --sort=-%cpu | head -n 11
ps -eLf | head -n 15
pstree -p | head -n 20
```

### Skenario 2: Monitoring Kinerja & Pengujian Beban (`stress`)

```bash
free -h
uptime
htop

stress --cpu 2 --vm 1 --vm-bytes 256M --timeout 120s &

htop
uptime
```

### Skenario 3: Manajemen Proses & Sinyal Terminasi (`kill`)

```bash
yes > /dev/null &
yes > /dev/null &

pgrep -a yes

kill -15 <PID_1>
kill -9 <PID_2>

pgrep -a yes
```

### Skenario 4: Pengaturan Prioritas Proses (`nice` & `renice`)

```bash
nice -n 19 stress --cpu 2 --timeout 300s &
nice -n 0 stress --cpu 2 --timeout 300s &

top

renice -n -15 -p <PID_TARGET>

killall stress
```

---

## 🤖 Tahap Akhir: Skrip Otomatisasi Monitoring

Buat file `monitor_proses.sh`:

```bash
nano monitor_proses.sh
```

Isi dengan kode berikut:

```bash
#!/bin/bash
LOG="hasil_monitoring.log"
echo "=== MONITORING $(date) ===" | tee -a $LOG
echo "[1] Uptime & Load Average:" | tee -a $LOG
uptime | tee -a $LOG
echo "[2] Memori (RAM & Swap)" | tee -a $LOG
free -h | tee -a $LOG
echo "[3] 5 Proses CPU Tertinggi:" | tee -a $LOG
ps aux --sort=-%cpu | head -n 6 | tee -a $LOG
```

Jalankan skrip:

```bash
chmod +x monitor_proses.sh
./monitor_proses.sh
```

Periksa hasil log:

```bash
ls -la
cat hasil_monitoring.log
```

---

## ✅ Kesimpulan

Melalui praktikum ini, mahasiswa dapat memahami manajemen proses Linux, melakukan monitoring kinerja sistem, mengatur prioritas proses, serta membuat otomatisasi monitoring menggunakan Bash Script.
