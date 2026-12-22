# #7 Deploy, configure, and maintain systems

## Deploy, Configure, and Maintain Systems (RHCSA)

> **Prinsip Utama Ujian RHCSA:** Di domain ini, pastikan service pendukungnya aktif (`atd`, `crond`, `chronyd`), gunakan `grubby` untuk mengubah argumen kernel dengan cepat dan aman, serta selalu verifikasi jadwal dengan `crontab -l`, `systemctl list-timers`, atau `chronyc sources`.

### A. Schedule Tasks Using `at`, `cron`, and `systemd` Timer Units

#### Penjelasan

RHEL menyediakan 3 mekanisme penjadwalan tugas sesuai kebutuhannya:

1. **`at` (Sekali jalan / One-time):** Menjalankan perintah satu kali di waktu tertentu di masa depan. Membutuhkan service `atd`.
2. **`cron` (Berulang / Recurring):** Menjalankan tugas secara berkala (menit, jam, hari, bulan). Membutuhkan service `crond`.
3. **`systemd` Timer (Modern & Fleksibel):** Pengganti `cron` berbasis systemd. Terdiri dari dua file di `/etc/systemd/system/`: file `.service` (apa yang dijalankan) dan file `.timer` (kapan dijalankan).

#### Syntax

```
# --- 1. AT (One-time job) ---
systemctl enable --now atd
at <waktu>                              # Contoh: at now + 5 minutes, at 14:30 tomorrow
# Ketik perintah -> tekan Ctrl + D untuk menyimpan
atq                                     # Lihat antrean job at
atrm <job-id>                           # Hapus job at

# --- 2. CRON (Recurring job) ---
# Format: <menit> <jam> <tgl> <bulan> <hari> <perintah>
#         (0-59)  (0-23)(1-31)(1-12)  (0-7, 0/7=Minggu)
crontab -e [-u <user>]                  # Edit crontab user saat ini (atau user tertentu)
crontab -l [-u <user>]                  # Lihat daftar cron job
crontab -r [-u <user>]                  # Hapus SEMUA cron job user (hati-hati!)

# --- 3. SYSTEMD TIMER ---
# File 1: /etc/systemd/system/<nama>.service
# File 2: /etc/systemd/system/<nama>.timer
systemctl daemon-reload
systemctl enable --now <nama>.timer     # Yang di-enable adalah .timer, BUKAN .service!
systemctl list-timers --all             # Verifikasi jadwal timer
```

#### Contoh

Menjadwalkan tugas berulang dengan `cron` untuk user `budi` setiap hari pukul `14:23`, dan membuat `systemd` timer yang berjalan setiap 5 menit:

```
# 1. Cron job untuk user budi (jalan setiap hari jam 14:23)
crontab -u budi -l 2>/dev/null; echo "23 14 * * * /usr/bin/logger 'Halo dari cron budi'" | crontab -u budi -
crontab -u budi -l

# 2. Systemd Timer (/etc/systemd/system/cek-disk.service & .timer)
cat << 'EOF' > /etc/systemd/system/cek-disk.service
[Unit]
Description=Catat penggunaan disk

[Service]
Type=oneshot
ExecStart=/usr/bin/df -h /
EOF

cat << 'EOF' > /etc/systemd/system/cek-disk.timer
[Unit]
Description=Jalankan cek-disk setiap 5 menit

[Timer]
OnCalendar=*:0/5
Persistent=true

[Install]
WantedBy=timers.target
EOF

systemctl daemon-reload
systemctl enable --now cek-disk.timer
systemctl list-timers cek-disk.timer
```

#### Practice

1. Jadwalkan perintah `echo "Test at" >> /tmp/at.log` agar berjalan 2 menit dari sekarang menggunakan `at now + 2 minutes`, lalu cek dengan `atq`.
2. Buat cron job untuk user `root` yang menjalankan `/usr/bin/date >> /tmp/cron.log` setiap 2 menit (`*/2 * * * *`).
3. Buat `systemd` timer `hello.timer` + `hello.service` yang berjalan setiap menit (`OnCalendar=minutely`), aktifkan, dan cek dengan `systemctl list-timers`.

#### Common Mistakes

* **Lupa `systemctl enable --now atd`:** Paket `at` kadang belum terinstal atau service `atd` belum berjalan, sehingga job `at` tidak pernah dieksekusi.
* **Tidak menggunakan absolute path di `cron`:** Environment `$PATH` di `cron` sangat terbatas. Selalu tulis path lengkap (misal `/usr/bin/logger`, bukan `logger`).
* **Salah meng-enable `.service` alih-alih `.timer`:** Untuk systemd timer, hanya unit `.timer` yang di-enable (`systemctl enable --now <nama>.timer`).

### B. Start and Stop Services and Configure Services to Start Automatically at Boot

#### Penjelasan

Semua daemon dan layanan sistem dikelola oleh **systemd** melalui `systemctl`. Pastikan selalu membedakan antara **status saat ini** (`active`/`inactive`) dan **status saat boot** (`enabled`/`disabled`/`masked`).

#### Syntax

```
systemctl start <service>               # Jalankan sekarang
systemctl stop <service>                # Hentikan sekarang
systemctl restart <service>             # Restart penuh
systemctl reload <service>              # Muat ulang konfigurasi tanpa memutus layanan
systemctl enable --now <service>        # Auto-start saat boot + jalankan sekarang
systemctl disable --now <service>       # Matikan auto-start + hentikan sekarang
systemctl mask <service>                # Kunci total agar tidak bisa dijalankan manual maupun otomatis
systemctl unmask <service>              # Buka kunci service yang di-mask
systemctl status <service>              # Cek status detail
systemctl --failed                      # Cek semua service yang gagal berjalan
```

#### Contoh

```
# Membuka mask (jika terkunci), lalu mengaktifkan dan menjalankan httpd
systemctl unmask httpd
systemctl enable --now httpd
systemctl is-active httpd && systemctl is-enabled httpd
```

#### Practice

1. Cek apakah ada unit yang gagal berjalan dengan `systemctl --failed`.
2. Aktifkan dan jalankan `crond` serta `sshd` dengan `systemctl enable --now`.
3. Coba `systemctl mask` pada service non-kritis di lab (misal `atd`), coba jalankan `systemctl start atd` (harus gagal), lalu kembalikan dengan `systemctl unmask atd`.

#### Common Mistakes

* **Hanya `systemctl start` tanpa `enable`:** Layanan akan mati setelah mesin di-reboot.
* **Lupa `systemctl daemon-reload`:** Jika kamu membuat atau mengedit file unit di `/etc/systemd/system/`, systemd tidak akan membaca perubahannya sebelum `daemon-reload` dijalankan.

### C. Configure Systems to Boot into a Specific Target Automatically

#### Penjelasan

Target menentukan mode operasi sistem saat booting selesai. Dua target utama yang paling sering diuji di RHCSA:

* **`multi-user.target`:** Mode teks/CLI multi-user dengan jaringan penuh (standar server).
* **`graphical.target`:** Mode desktop GUI beserta semua fitur `multi-user.target`.

#### Syntax

```
systemctl get-default                   # Lihat target default saat ini
systemctl set-default <target>          # Ubah target default secara PERMANEN
systemctl isolate <target>              # Pindah target saat ini juga (RUNTIME)
```

#### Contoh

```
# Set sistem agar otomatis boot ke mode CLI (multi-user)
systemctl set-default multi-user.target
systemctl get-default
```

#### Practice

1. Periksa target default saat ini dengan `systemctl get-default`.
2. Ubah target default menjadi `multi-user.target` dengan `systemctl set-default multi-user.target`.
3. Verifikasi symlink `/etc/systemd/system/default.target` dengan `ls -l /etc/systemd/system/default.target`.

#### Common Mistakes

* **Menggunakan `systemctl isolate` saat soal meminta konfigurasi permanen:** `isolate` hanya mengubah state sesi saat ini, tidak bertahan setelah reboot.

### D. Configure Time Service Clients

#### Penjelasan

Sinkronisasi waktu (NTP) di RHEL ditangani oleh **`chronyd`** dengan file konfigurasi utama `/etc/chrony.conf`. Pengaturan zona waktu (_timezone_) dan status sinkronisasi NTP dikelola lewat `timedatectl`, sedangkan status sinkronisasi ke server NTP dicek lewat `chronyc`.

#### Syntax

```
# 1. Manajemen waktu & timezone
timedatectl status                      # Cek waktu, timezone, dan status NTP
timedatectl list-timezones | grep Asia  # Cari nama timezone
timedatectl set-timezone <Timezone>     # Contoh: Asia/Jakarta
timedatectl set-ntp true                # Aktifkan sinkronisasi NTP

# 2. Konfigurasi NTP Server di /etc/chrony.conf
# Gunakan 'server' untuk 1 host spesifik, atau 'pool' untuk pool NTP:
# server <hostname-atau-ip> iburst

# 3. Terapkan & verifikasi chronyd
systemctl enable --now chronyd
systemctl restart chronyd
chronyc sources -v                      # Cek sumber NTP (* = sedang tersinkronisasi)
chronyc tracking                        # Cek akurasi & offset waktu
```

#### Contoh

Mengatur timezone ke `Asia/Jakarta` dan menyinkronkan waktu ke server NTP internal `ntp.example.com`:

```
# Set timezone & pastikan NTP aktif
timedatectl set-timezone Asia/Jakarta
timedatectl set-ntp true

# Tambahkan server NTP ke /etc/chrony.conf (hapus/komentari pool lama jika diminta soal)
sed -i 's/^pool /#pool /' /etc/chrony.conf
echo "server ntp.example.com iburst" >> /etc/chrony.conf

# Restart & verifikasi
systemctl enable --now chronyd
systemctl restart chronyd
chronyc sources -v
```

#### Practice

1. Ubah timezone sistem menjadi `Asia/Jakarta` menggunakan `timedatectl`.
2. Edit `/etc/chrony.conf` untuk menambahkan `server 0.pool.ntp.org iburst` (atau server NTP lab).
3. Restart `chronyd` dan pastikan sumber NTP muncul dengan status `^*` atau `^+` di `chronyc sources -v`.

#### Common Mistakes

* **Lupa opsi `iburst`:** Tanpa `iburst`, sinkronisasi awal saat boot berjalan jauh lebih lambat.
* **Lupa `systemctl restart chronyd` setelah edit `/etc/chrony.conf`:** Konfigurasi baru tidak akan dibaca.
* **Tidak mengomentari `pool` default saat soal meminta&#x20;**_**hanya**_**&#x20;menggunakan NTP server tertentu:** Jika `pool` lama masih aktif, `chronyd` tetap mencoba menghubungi server publik.

### E. Install and Update Software Packages (RHCDN, Remote Repo, Local FS)

#### Penjelasan

Paket RPM di RHEL dikelola oleh `dnf` dari tiga jenis sumber utama:

1. **Red Hat Content Delivery Network (RHCDN):** Membutuhkan registrasi sistem menggunakan `subscription-manager`.
2. **Remote Repository (HTTP/HTTPS/FTP):** Dikonfigurasi lewat file `.repo` di `/etc/yum.repos.d/` atau `dnf config-manager`.
3. **Local File System:** Baik berupa repository lokal (`baseurl=file:///...`) maupun file `.rpm` satuan yang diinstal langsung via `dnf install ./paket.rpm`.

#### Syntax

```
# 1. Red Hat CDN (Subscription Manager)
subscription-manager register --username=<user> --password=<pass>
subscription-manager repos --list
subscription-manager repos --enable=<repo-id>
subscription-manager unregister

# 2. Remote & Local Repository
dnf config-manager --add-repo <URL-atau-file:///path>
dnf repolist

# 3. Instalasi & Update Paket
dnf install -y <nama-paket>             # Dari repo (RHCDN / Remote / Local repo)
dnf install -y /path/ke/paket.rpm       # Dari file .rpm lokal (tetap resolve dependensi!)
dnf update -y [<nama-paket>]            # Update satu paket atau seluruh sistem
dnf check-update                        # Cek paket yang memiliki pembaruan
```

#### Contoh

```
# Instal paket dari remote repo dan update sistem
dnf install -y httpd
dnf update -y chrony

# Instal file .rpm lokal sekaligus menyelesaikan dependensinya dari repo aktif
dnf install -y /tmp/app-1.0-1.el9.x86_64.rpm
```

#### Practice

1. Cek daftar repository aktif dengan `dnf repolist`.
2. Cek pembaruan yang tersedia tanpa menginstalnya menggunakan `dnf check-update`.
3. Unduh satu paket `.rpm` kecil ke `/tmp` menggunakan `dnf download --destdir=/tmp tree` (butuh `dnf-plugins-core`), lalu instal file lokal tersebut dengan `dnf install -y /tmp/tree*.rpm`.

#### Common Mistakes

* **Menginstal `.rpm` lokal pakai `rpm -ivh`:** Jika ada dependensi yang kurang, `rpm` langsung gagal. Gunakan `dnf install ./paket.rpm` agar dependensi otomatis diunduh dari repo.
* **Salah `file://` (hanya 2 garis miring) untuk repo lokal:** Path absolut di local filesystem wajib pakai **3 garis miring**: `baseurl=file:///mnt/BaseOS`.

### F. Modify the System Bootloader (GRUB2)

#### Penjelasan

RHEL menggunakan **GRUB2** dengan arsitektur **BLS (Boot Loader Specification)** di mana setiap entri kernel disimpan di `/boot/loader/entries/`.

Ada dua alat utama untuk memodifikasi bootloader secara aman dan permanen:

1. **`grubby` (Paling direkomendasikan di RHEL 9+):** Untuk menambah/menghapus **argumen kernel** dan mengubah **default kernel** tanpa perlu men-generate ulang `grub.cfg`.
2. **`/etc/default/grub` + `grub2-mkconfig`:** Digunakan untuk mengubah pengaturan menu GRUB seperti **`GRUB_TIMEOUT`**.

#### Syntax

```
# --- 1. Menggunakan grubby (Kernel Arguments & Default Kernel) ---
grubby --default-kernel                                 # Cek kernel default saat ini
grubby --info=ALL                                       # Lihat semua kernel & argumennya
grubby --set-default=/boot/vmlinuz-<versi>              # Ubah kernel default
grubby --update-kernel=ALL --args="<argumen>"           # Tambah argumen kernel (misal: quiet, net.ifnames=0)
grubby --update-kernel=ALL --remove-args="<argumen>"    # Hapus argumen kernel

# --- 2. Mengubah GRUB_TIMEOUT (/etc/default/grub) ---
# Edit /etc/default/grub -> ubah GRUB_TIMEOUT=10
# Lalu generate ulang grub.cfg (RHEL 9+ pakai /boot/grub2/grub.cfg untuk BIOS & UEFI):
grub2-mkconfig -o /boot/grub2/grub.cfg

# Verifikasi argumen kernel yang sedang berjalan setelah reboot
cat /proc/cmdline
```

#### Contoh

Mengubah waktu tunggu menu GRUB menjadi `10` detik dan menghapus argumen `rhgb` serta `quiet` dari semua kernel agar pesan boot terlihat:

```
# 1. Ubah timeout di /etc/default/grub menjadi 10 detik
sed -i 's/^GRUB_TIMEOUT=.*/GRUB_TIMEOUT=10/' /etc/default/grub
grub2-mkconfig -o /boot/grub2/grub.cfg

# 2. Hapus argumen 'rhgb' dan 'quiet' dari semua kernel menggunakan grubby
grubby --update-kernel=ALL --remove-args="rhgb quiet"

# Verifikasi sebelum reboot
grubby --info=DEFAULT | grep args
```

#### Practice

1. Cek kernel default dan argumennya saat ini dengan `grubby --info=DEFAULT`.
2. Ubah `GRUB_TIMEOUT` di `/etc/default/grub` menjadi `3` detik dan terapkan dengan `grub2-mkconfig -o /boot/grub2/grub.cfg`.
3. Tambahkan argumen kernel `audit=1` ke semua kernel menggunakan `grubby --update-kernel=ALL --args="audit=1"`.
4. Lakukan `reboot`, lalu pastikan `audit=1` muncul di `cat /proc/cmdline`.

#### Common Mistakes

* **Edit `/etc/default/grub` tapi lupa `grub2-mkconfig -o /boot/grub2/grub.cfg`:** Perubahan `GRUB_TIMEOUT` tidak akan berpengaruh sebelum `grub.cfg` di-generate ulang.
* **Mengedit `/boot/grub2/grub.cfg` secara manual:** File ini di-generate otomatis dan sangat rawan rusak jika diedit manual. Selalu gunakan `grubby` atau `/etc/default/grub`.
* **Salah path `grub2-mkconfig` di RHEL 9+ UEFI:** Di RHEL 9+, file `/boot/efi/EFI/redhat/grub.cfg` hanyalah _stub_ kecil yang menunjuk ke `/boot/grub2/grub.cfg`. Jangan menimpa file di `/boot/efi/...`—selalu arahkan output ke `/boot/grub2/grub.cfg`.
