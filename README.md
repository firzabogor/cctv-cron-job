# CCTV snapshot cron runner

Project CodeIgniter 4 khusus CLI untuk menjalankan pemeriksaan snapshot terjadwal. Halaman pemeriksaan manual, riwayat, dan tabel utama tetap berada di project CCTV utama.

Runner memakai database bersama, lock MySQL yang sama, serta endpoint snapshot dari project CCTV utama. Proses batch, worker, pencatatan run, dan perubahan status dijalankan oleh project ini. Endpoint utama tetap menjadi sumber logika pengambilan snapshot kamera.

## Setup

1. Salin `.env.example` menjadi `.env`.
2. Isi koneksi database yang sama dengan project CCTV utama. Gunakan akun database khusus dengan hak `SELECT`, `INSERT`, `UPDATE`, dan `DELETE` untuk tabel `main_camera`, `master_upt`, `cctv_snapshot_check_runs`, `cctv_snapshot_check_results`, dan `cctv_snapshot_check_claims`.
3. Atur `CCTV_MAIN_APP_URL` ke URL project CCTV utama yang dapat dijangkau dari mesin runner.
4. Buat token acak panjang, misalnya dengan `php -r "echo bin2hex(random_bytes(32));"`, lalu isi nilai yang sama pada `CCTV_SNAPSHOT_CHECK_TOKEN` di `.env` project ini dan `.env` project CCTV utama.
5. Dari direktori project ini, jalankan `composer install`.
6. Pastikan tabel pemeriksaan telah dibuat dari project utama dengan `php spark cctv:snapshot-check-install`.
7. Uji runner sekali dari terminal:

   ```powershell
   php spark cctv:snapshot-check
   ```

Runner menulis run bertipe `SCHEDULED` dan hasil tiap kamera ke database bersama. Menu manual tetap membuat run bertipe `MANUAL` dari project utama. Database lock mencegah kedua pemeriksaan berjalan bersamaan.

## Menjalankan otomatis setiap 4 jam di Windows

Runner ini berada di server Windows, jadi gunakan **Task Scheduler** (padanan cron di Windows). Skrip `run-cctv-snapshot-check.cmd` memakai PHP CLI pada `C:\WebServer\PHP84\php.exe` dan menyimpan output/error ke `writable\logs\cctv-snapshot-check.log`.

Pastikan `.env` sudah diisi seperti bagian Setup dan uji dahulu dari PowerShell:

```powershell
& 'C:\WebServer\PHP84\php.exe' spark cctv:snapshot-check
```

Kemudian buat task:

1. Buka **Task Scheduler** > **Create Task**.
2. Tab **General**: beri nama `CCTV Snapshot Check`; pilih akun yang dapat mengakses database dan jaringan kamera, lalu pilih **Run whether user is logged on or not**.
3. Tab **Triggers** > **New**: mulai sesuai waktu yang diinginkan, pilih **Daily**, centang **Repeat task every: 4 hours**, dan set **for a duration of: 1 day**. Aktifkan trigger.
4. Tab **Actions** > **New**:
   - **Action:** Start a program
   - **Program/script:** `C:\WebServer\Apache24\htdocs\cctv-cron-runner\run-cctv-snapshot-check.cmd`
   - **Start in (optional):** `C:\WebServer\Apache24\htdocs\cctv-cron-runner`
5. Tab **Settings**: aktifkan **Run task as soon as possible after a scheduled start is missed**. Atur **If the task is already running** menjadi **Do not start a new instance**.
6. Simpan task, lalu klik kanan task > **Run** untuk uji. Periksa `writable\logs\cctv-snapshot-check.log` dan riwayat task.

Jika PHP dipasang di lokasi lain, ubah nilai `PHP_EXE` di file `.cmd`.

### Jika runner dipindah ke Linux

Skrip `run-cctv-snapshot-check.sh` memakai `/usr/bin/php` dan mencatat output/error ke `writable/logs/cctv-snapshot-check.log`. Setelah menyalin project ke Ubuntu, beri izin eksekusi:

```bash
chmod +x /path/to/cctv-cron-runner/run-cctv-snapshot-check.sh
```

Uji manual sebagai user yang akan menjalankan cron:

```bash
/path/to/cctv-cron-runner/run-cctv-snapshot-check.sh
```

Lalu pasang entri berikut dengan `crontab -e` untuk menjalankan pada menit ke-0 setiap empat jam (00:00, 04:00, 08:00, 12:00, 16:00, 20:00):

```cron
0 */4 * * * /path/to/cctv-cron-runner/run-cctv-snapshot-check.sh
```

Jika PHP CLI tidak berada di `/usr/bin/php`, ubah `PHP_BIN` di skrip atau set variabel `PHP_BIN` pada crontab ke path PHP CLI yang benar.
"# cctv-cron-job" 
"# cctv-cron-job" 
