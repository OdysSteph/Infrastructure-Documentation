# #4 Operate running systems

## Operate Running Systems (RHCSA)

> **Prinsip Utama Ujian RHCSA:** Di domain ini, soal **reset root password (interrupt boot)** dan **persistent journald** hampir selalu muncul. Pastikan kamu hafal langkah-langkahnya tanpa ragu, terutama `touch /.autorelabel` untuk SELinux.

### A. Boot, Reboot, and Shut Down a System Normally

#### Penjelasan

Di RHEL modern berbasis **systemd**, seluruh manajemen power sistem dikendalikan melalui `systemctl`. Perintah lama seperti `reboot`, `poweroff`, dan `shutdown` tetap bisa dipakai (sebagai symlink ke `systemctl`), dan `shutdown` berguna jika ingin menjadwalkan waktu atau mengirim pesan peringatan ke user yang sedang login.

#### Syntax

```
# 1. Menggunakan systemctl (langsung dieksekusi)
systemctl reboot                        # Restart sistem
systemctl poweroff                      # Matikan sistem dan putus daya
systemctl halt                          # Hentikan CPU tanpa memutus daya

# 2. Menggunakan shutdown (bisa terjadwal + pesan broadcast)
shutdown -r now                         # Reboot sekarang
shutdown -h +5 "Maintenance 5 menit"    # Poweroff dalam 5 menit dengan pesan
shutdown -c                             # Batalkan shutdown yang sedang terjadwal

```

#### Contoh

```
# Jadwalkan reboot 10 menit lagi dengan pesan ke semua user
shutdown -r +10 "Server akan direboot untuk update kernel"

# Batalkan jadwal reboot
shutdown -c

```

#### Practice

1. Jadwalkan shutdown dalam 15 menit menggunakan `shutdown -h +15 "Uji coba"`.
2. Batalkan jadwal tersebut menggunakan `shutdown -c`.
3. Lakukan reboot normal menggunakan `systemctl reboot`.

#### Common Mistakes

* **Menutup/mematikan VM paksa (hard power-off):** Bisa merusak filesystem dan tidak menguji apakah konfigurasi `/etc/fstab` atau service boot dengan benar. Selalu gunakan `systemctl reboot`.

### B. Boot Systems into Different Targets Manually

#### Penjelasan

Di systemd, **Target** adalah pengganti _runlevel_ SysVinit. Target menentukan kumpulan service apa saja yang dijalankan saat sistem boot.

| **Target**          | **Fungsi**                                               | **Setara Runlevel** |
| ------------------- | -------------------------------------------------------- | ------------------- |
| `multi-user.target` | Mode CLI multi-user + jaringan (standar server)          | Runlevel 3          |
| `graphical.target`  | Mode GUI + semua fitur multi-user                        | Runlevel 5          |
| `rescue.target`     | Mode perbaikan single-user (root + filesystem ter-mount) | Runlevel 1          |
| `emergency.target`  | Mode paling minimal (root filesystem read-only)          | Emergency           |

#### Syntax

```
# 1. Cek dan ubah default target (PERMANEN untuk boot berikutnya)
systemctl get-default
systemctl set-default multi-user.target
systemctl set-default graphical.target

# 2. Pindah target saat ini juga (RUNTIME / sementara)
systemctl isolate multi-user.target
systemctl isolate rescue.target

# 3. Boot ke target tertentu satu kali saja lewat menu GRUB saat startup:
# Tekan 'e' di menu GRUB -> cari baris 'linux' -> tambahkan di akhir baris:
# systemd.unit=rescue.target   (atau systemd.unit=emergency.target)
# Lalu tekan Ctrl + X untuk boot.

```

#### Contoh

```
# Cek target default saat ini, lalu ubah permanen ke CLI (multi-user)
systemctl get-default
systemctl set-default multi-user.target

# Langsung pindah ke multi-user.target tanpa reboot
systemctl isolate multi-user.target

```

#### Practice

1. Cek default target sistem saat ini dengan `systemctl get-default`.
2. Ubah default target menjadi `multi-user.target` menggunakan `systemctl set-default`.
3. Reboot sistem dan pastikan mesin masuk ke mode CLI (non-GUI).

#### Common Mistakes

* **Hanya menjalankan `systemctl isolate` saat soal meminta perubahan permanen:** `isolate` hanya mengubah target saat itu juga; setelah reboot, sistem akan kembali ke `get-default`. Gunakan `set-default` untuk permanen.

### C. Interrupt the Boot Process in Order to Gain Access to a System

#### Penjelasan

Teknik ini digunakan untuk **mereset password `root`** yang lupa atau memperbaiki sistem yang gagal boot dengan cara menginterupsi proses boot di menu **GRUB** sebelum kontrol diserahkan ke `systemd`.

Metode standar RHCSA adalah menggunakan parameter kernel **`rd.break`** (berhenti di fase _initramfs_ sebelum root filesystem asli di-mount sebagai read-write).

#### Syntax

```
# Langkah 1: Di menu GRUB saat boot, pilih kernel teratas lalu tekan 'e'
# Langkah 2: Cari baris yang diawali 'linux' (atau 'linuxefi')
#            Tambahkan di paling akhir baris: rd.break
#            (Di RHEL 9+, jika console tidak muncul, pastikan hapus 'rhgb quiet' jika perlu)
# Langkah 3: Tekan Ctrl + X untuk melanjutkan boot ke prompt switch_root:/#

# Langkah 4: Jalankan perintah berikut di prompt switch_root:/#
mount -o remount,rw /sysroot            # Mount ulang /sysroot menjadi read-write
chroot /sysroot                         # Masuk ke lingkungan root sistem asli
passwd root                             # Set password root baru
touch /.autorelabel                     # WAJIB! Trigger SELinux relabeling saat boot
exit                                    # Keluar dari chroot
exit                                    # Keluar dari initramfs & lanjutkan boot otomatis

```

#### Contoh

Alur lengkap di prompt `switch_root:/#`:

```
switch_root:/# mount -o remount,rw /sysroot
switch_root:/# chroot /sysroot
sh-5.1# passwd root
New password: 
Retype new password: 
passwd: all authentication tokens updated successfully.
sh-5.1# touch /.autorelabel
sh-5.1# exit
switch_root:/# exit

```

#### Practice

1. Reboot VM lab kamu dan tekan tombol panah di menu GRUB agar countdown berhenti.
2. Tekan `e`, tambahkan `rd.break` di akhir baris `linux`, lalu tekan `Ctrl + X`.
3. Remount `/sysroot`, `chroot /sysroot`, ganti password `root`, buat file `/.autorelabel`, lalu ketik `exit` dua kali.
4. Tunggu proses relabeling SELinux selesai dan pastikan kamu bisa login dengan password `root` yang baru.

#### Common Mistakes

* **Lupa `touch /.autorelabel` (Kesalahan Paling Fatal):** Karena `/etc/shadow` diubah di luar SELinux, konteks SELinux-nya hilang. Tanpa `/.autorelabel`, kamu **tetap tidak akan bisa login** dengan password baru setelah reboot!
* **Salah ketik nama file `/.autorelabel`:** Perhatikan tanda titik (`.`) di depan `autorelabel` dan lokasinya harus di root (`/`).
* **Menjalankan `reboot` di dalam `chroot`:** Jangan jalankan `reboot` dari dalam chroot; cukup ketik `exit` dua kali agar sistem melanjutkan boot dengan bersih.

### D. Identify CPU/Memory Intensive Processes and Kill Processes

#### Penjelasan

Untuk memantau proses yang memakan CPU atau RAM tinggi, gunakan `ps` (snapshot statis) atau `top` (real-time interaktif). Untuk menghentikan proses, kirimkan **Signal** menggunakan `kill`, `pkill`, atau `killall`.

| **Signal** | **Nomor** | **Fungsi**                                                    |
| ---------- | --------- | ------------------------------------------------------------- |
| `SIGTERM`  | `15`      | Default. Meminta proses berhenti dengan rapi (clean shutdown) |
| `SIGKILL`  | `9`       | Memaksa proses mati seketika (tidak bisa diabaikan proses)    |
| `SIGHUP`   | `1`       | Hangup / memerintahkan daemon me-reload konfigurasi           |

#### Syntax

```
# 1. Identifikasi proses berat (CPU & Memory)
ps aux --sort=-%cpu | head -n 10        # Top 10 proses pemakan CPU tertinggi
ps aux --sort=-%mem | head -n 10        # Top 10 proses pemakan RAM tertinggi
top                                     # Monitor real-time (tekan P=sort CPU, M=sort MEM, k=kill, q=quit)
pgrep -a <nama-proses>                  # Cari PID beserta command lengkapnya

# 2. Hentikan proses
kill <PID>                              # Kirim SIGTERM (15)
kill -9 <PID>                           # Kirim SIGKILL (9) paksa
pkill -9 <nama-proses>                  # Kill berdasarkan nama proses
pkill -u <username>                     # Kill semua proses milik user tertentu

```

#### Contoh

```
# Jalankan proses dummy di background
sleep 300 &

# Cari PID-nya dan hentikan
pgrep -a sleep
pkill -15 sleep

```

#### Practice

1. Jalankan 2 proses background: `sleep 600 &` dan `sleep 601 &`.
2. Cari kedua PID tersebut dengan `pgrep -a sleep`.
3. Hentikan proses pertama menggunakan `kill <PID>`, dan hentikan proses kedua menggunakan `pkill -9 sleep`.
4. Cek 5 proses dengan penggunaan RAM tertinggi menggunakan `ps aux --sort=-%mem | head -n 6`.

#### Common Mistakes

* **Langsung pakai `kill -9` tanpa coba `SIGTERM` dulu:** Biasakan `kill <PID>` dulu agar aplikasi bisa menutup file/database dengan aman; gunakan `-9` hanya jika proses hang.
* **Salah ketik nama di `pkill`:** `pkill` mencocokkan substring (misal `pkill sh` bisa mematikan `sshd`!). Selalu cek dulu dengan `pgrep -a <pola>` sebelum `pkill`.

### E. Adjust Process Scheduling

#### Penjelasan

Prioritas penjadwalan CPU proses reguler diatur oleh **Nice Value** dengan rentang **`-20` (prioritas tertinggi)** hingga **`+19` (prioritas terendah)**. Default-nya adalah **`0`**.

* User biasa hanya boleh **menaikkan** angka nice (menurunkan prioritas: `0` ke `19`).
* Hanya **`root`** yang boleh memberikan angka nice **negatif** (menaikkan prioritas: `-1` sampai `-20`).

#### Syntax

```
# 1. Jalankan proses baru dengan nice value tertentu
nice -n <nilai> <perintah>

# 2. Ubah nice value dari proses yang SUDAH berjalan
renice -n <nilai> -p <PID>              # Berdasarkan PID
renice -n <nilai> -u <username>         # Semua proses milik user tertentu

# 3. Verifikasi nice value (kolom NI)
ps -eo pid,comm,ni,pri | grep <nama>

```

#### Contoh

```
# Jalankan perintah sleep dengan prioritas rendah (nice +10)
nice -n 10 sleep 300 &

# Cek PID dan nilai NI-nya
ps -eo pid,comm,ni | grep sleep

# Ubah prioritas proses tersebut menjadi sangat tinggi (nice -5, butuh root)
renice -n -5 -p $(pgrep sleep)
ps -eo pid,comm,ni | grep sleep

```

#### Practice

1. Jalankan `sleep 500 &` dengan nice value `15` menggunakan `nice -n 15`.
2. Verifikasi nilai `NI` menggunakan `ps -eo pid,comm,ni | grep sleep`.
3. Ubah nilai nice proses tersebut menjadi `-10` menggunakan `renice`, lalu verifikasi kembali dan matikan prosesnya.

#### Common Mistakes

* **Terbalik memahami angka nice:** Angka **lebih kecil / negatif (`-20`) = prioritas LEBIH TINGGI**; angka **lebih besar (`+19`) = prioritas LEBIH RENDAH**.

### F. Manage Tuning Profiles

#### Penjelasan

**`tuned`** adalah daemon optimasi performa sistem di RHEL yang menerapkan pengaturan kernel, CPU, disk, dan jaringan secara otomatis berdasarkan **profil** (misal: `throughput-performance`, `virtual-guest`, `balanced`, `powersave`). Konfigurasi `tuned-adm` otomatis **persisten** setelah reboot.

#### Syntax

```
# 1. Pastikan service tuned aktif
systemctl enable --now tuned

# 2. Inspeksi profil
tuned-adm list                          # Lihat semua profil tersedia & profil aktif
tuned-adm active                        # Lihat profil yang sedang aktif
tuned-adm recommend                     # Lihat profil yang direkomendasikan sistem untuk hardware/VM ini

# 3. Ubah profil
tuned-adm profile <nama-profil>         # Terapkan profil tertentu
tuned-adm off                           # Nonaktifkan tuning

```

#### Contoh

```
# Cek rekomendasi profil sistem dan terapkan
tuned-adm recommend
tuned-adm profile throughput-performance

# Verifikasi
tuned-adm active

```

#### Practice

1. Pastikan service `tuned` berjalan dan enabled.
2. Cek profil yang direkomendasikan oleh sistem dengan `tuned-adm recommend`.
3. Ubah profil aktif ke `balanced`, verifikasi dengan `tuned-adm active`, lalu kembalikan ke profil yang direkomendasikan.

#### Common Mistakes

* **Lupa memastikan service `tuned` running:** Jika `tuned.service` mati, perintah `tuned-adm` akan gagal atau profil tidak diterapkan saat boot.

### G. Locate and Interpret System Log Files and Journals

#### Penjelasan

Di RHEL, pencatatan log ditangani oleh dua komponen yang bekerja sama:

1. **`systemd-journald` (`journalctl`):** Mengumpulkan log kernel, boot, dan semua service systemd dalam format biner terindeks.
2. **`rsyslog` (`/var/log/`):** Menulis log dalam format teks biasa agar mudah dibaca atau diteruskan ke log server.

File log teks penting di `/var/log/`:

* `/var/log/messages` — Log sistem umum (kecuali auth & mail).
* `/var/log/secure` — Log keamanan, otentikasi SSH, `sudo`, dan `su`.
* `/var/log/cron` — Log eksekusi scheduled jobs (`cron`).
* `/var/log/boot.log` — Log pesan saat proses booting.

#### Syntax

```
# 1. Membaca log dengan journalctl
journalctl -n 20                        # 20 baris terakhir
journalctl -f                           # Follow (pantau real-time seperti tail -f)
journalctl -u <service>                 # Filter berdasarkan unit systemd (misal sshd)
journalctl -p <priority>                # Filter berdasarkan level: emerg, alert, crit, err, warning, notice, info, debug
journalctl --since "2026-12-11 09:00:00" --until "10:00:00"
journalctl --since "1 hour ago"
journalctl -b                           # Log dari boot saat ini (-b -1 untuk boot sebelumnya)

# 2. Membaca log teks biasa
tail -n 30 /var/log/secure
tail -f /var/log/messages

```

#### Contoh

```
# Cek semua error (priority err ke atas) dari service sshd sejak 1 jam terakhir
journalctl -u sshd -p err --since "1 hour ago"

# Cek percobaan login SSH yang gagal di /var/log/secure
grep -i "failed" /var/log/secure | tail -n 10

```

#### Practice

1. Tampilkan 15 baris log terakhir dari service `NetworkManager` menggunakan `journalctl -u NetworkManager -n 15`.
2. Tampilkan semua log dengan tingkat keparahan `warning` atau lebih tinggi dari boot saat ini (`journalctl -b -p warning`).
3. Cek 10 baris terakhir `/var/log/secure` untuk melihat aktivitas `sudo` atau login.

#### Common Mistakes

* **Lupa format waktu pada `--since`:** Gunakan tanda kutip jika ada spasi (`--since "2026-12-11 08:00:00"` atau `--since "30 min ago"`).

### H. Preserve System Journals

#### Penjelasan

Secara default di beberapa instalasi RHEL, `systemd-journald` menyimpan log secara **volatile** di `/run/log/journal` (di dalam RAM, sehingga **hilang saat reboot**). Agar log journal **persisten** antar reboot, konfigurasikan `Storage=persistent` di `/etc/systemd/journald.conf` (atau buat direktori `/var/log/journal`).

#### Syntax

```
# 1. Buat direktori penyimpanan persisten (atau atur Storage=persistent di /etc/systemd/journald.conf)
mkdir -p /var/log/journal
systemd-tmpfiles --create --prefix /var/log/journal

# 2. (Disarankan) Pastikan Storage=persistent di /etc/systemd/journald.conf
# Edit /etc/systemd/journald.conf -> ubah/tambahkan:
# Storage=persistent

# 3. Restart systemd-journald agar langsung menulis ke disk
systemctl restart systemd-journald

# 4. Verifikasi
ls -ld /var/log/journal/*
journalctl --list-boots                 # Setelah reboot, harus muncul lebih dari 1 boot ID

```

#### Contoh

```
# Aktifkan penyimpanan journal persisten secara eksplisit
mkdir -p /var/log/journal
sed -i 's/^#*Storage=.*/Storage=persistent/' /etc/systemd/journald.conf
systemctl restart systemd-journald

# Verifikasi direktori sudah terisi file .journal
ls -la /var/log/journal/

```

#### Practice

1. Konfigurasikan `Storage=persistent` di `/etc/systemd/journald.conf`.
2. Buat direktori `/var/log/journal` jika belum ada, lalu restart `systemd-journald`.
3. Lakukan `reboot`, lalu jalankan `journalctl --list-boots` untuk membuktikan log dari boot sebelumnya (`-1`) tetap tersimpan.

#### Common Mistakes

* **Hanya mengedit `/etc/systemd/journald.conf` tanpa `systemctl restart systemd-journald`:** Perubahan belum aktif sampai service di-restart.
* **Lupa menghilangkan tanda pagar (`#`) di depan `#Storage=auto`:** Baris yang diawali `#` dianggap komentar dan diabaikan.

### I. Start, Stop, and Check the Status of Network Services

#### Penjelasan

Pengelolaan siklus hidup service jaringan (`sshd`, `httpd`, `chronyd`, `firewalld`, `NetworkManager`) dilakukan via `systemctl`.

* `start` / `stop` / `restart` / `reload`: Mengatur status **saat ini (runtime)**.
* `enable` / `disable`: Mengatur apakah service **otomatis jalan saat boot**.

#### Syntax

```
systemctl start <service>               # Jalankan sekarang
systemctl stop <service>                # Hentikan sekarang
systemctl restart <service>             # Stop lalu start ulang (PID berubah)
systemctl reload <service>              # Muat ulang config tanpa memutus koneksi aktif
systemctl enable --now <service>        # Aktifkan saat boot + jalankan sekarang
systemctl disable --now <service>       # Matikan saat boot + hentikan sekarang
systemctl status <service>              # Cek status detail & 10 baris log terakhir
systemctl is-active <service>           # Output singkat: active / inactive
systemctl is-enabled <service>          # Output singkat: enabled / disabled

```

#### Contoh

```
# Cek status chronyd, aktifkan permanen, dan verifikasi
systemctl enable --now chronyd
systemctl status chronyd --no-pager

```

#### Practice

1. Cek status `sshd` dan `firewalld` menggunakan `systemctl is-active` dan `systemctl is-enabled`.
2. Coba reload konfigurasi `sshd` dengan `systemctl reload sshd` tanpa memutus sesi SSH-mu.
3. Periksa semua service yang gagal (_failed_) di sistem menggunakan `systemctl --failed`.

#### Common Mistakes

* **Lupa `restart` atau `reload` setelah mengedit file konfigurasi service:** Mengedit `/etc/ssh/sshd_config` tidak akan berpengaruh apa-apa sampai `systemctl reload sshd` dijalankan.

### J. Securely Transfer Files Between Systems

#### Penjelasan

Untuk menyalin file antar sistem Linux secara terenkripsi melalui protokol SSH (port `22/tcp`), gunakan 3 utilitas utama:

1. **`scp` (Secure Copy):** Paling cepat dan ringkas untuk menyalin file/direktori satu kali.
2. **`sftp` (Secure FTP):** Sesi transfer file interaktif (mirip FTP, mendukung `ls`, `cd`, `get`, `put`).
3. **`rsync` over SSH:** Paling efisien untuk sinkronisasi direktori besar karena hanya mentransfer _perbedaan (delta)_ file dan mempertahankan atribut file (`-a`).

#### Syntax

```
# 1. SCP (Secure Copy)
scp <file-lokal> <user>@<host>:<path-tujuan>                # Upload file
scp <user>@<host>:<path-remote> <path-lokal>                # Download file
scp -r <dir-lokal> <user>@<host>:<path-tujuan>              # Copy direktori rekursif
scp -P <port> <file-lokal> <user>@<host>:<path-tujuan>      # Jika SSH pakai port custom (P kapital!)

# 2. SFTP (Interaktif)
sftp <user>@<host>
# Perintah di dalam sftp: put <file-lokal>, get <file-remote>, ls, lls, cd, lcd, exit

# 3. RSYNC over SSH (Sinkronisasi efisien)
rsync -avz <sumber> <user>@<host>:<tujuan>                  # -a archive, -v verbose, -z compress

```

#### Contoh

```
# Upload /etc/hosts ke /tmp di server remote
scp /etc/hosts root@192.168.10.20:/tmp/

# Sinkronisasi direktori /var/www/html ke server backup secara efisien
rsync -avz /var/www/html/ root@192.168.10.20:/backup/html/

```

#### Practice

1. Buat file `/tmp/kirim.txt` berisi teks bebas.
2. Kirim file tersebut ke `/tmp/terima.txt` di mesin remote (atau ke `localhost` jika hanya ada 1 VM) menggunakan `scp`.
3. Masuk menggunakan `sftp <user>@<host>`, gunakan `get` untuk mengunduh file, lalu `exit`.
4. Sinkronkan satu direktori kecil menggunakan `rsync -avz`.

#### Common Mistakes

* **Tertukar `-p` (kecil) dan `-P` (kapital) di `scp`:** Di `ssh` port pakai `-p` (kecil), tetapi di `scp` port pakai **`-P` (kapital)** (karena `-p` di `scp` artinya _preserve timestamp_).
* **Salah tanda garis miring (`/`) di akhir path `rsync`:**
  * `rsync -av /src/ /dest/` $\rightarrow$ menyalin **isi** di dalam `/src` ke `/dest/`.
  * `rsync -av /src /dest/` $\rightarrow$ menyalin **folder `src` itu sendiri** menjadi `/dest/src/`.
