# #10 Manage security

## Manage Security (RHCSA)

> **Prinsip Utama Ujian RHCSA:** **JANGAN PERNAH** mematikan SELinux (`disabled`) atau `firewalld` untuk menyelesaikan masalah akses. Di ujian RHCSA, SELinux wajib berstatus **`Enforcing`** dan `firewalld` wajib aktif.

### A. Configure Firewall Settings Using `firewall-cmd`/`firewalld`

#### Penjelasan

`firewalld` mengatur lalu lintas jaringan menggunakan **Zones** (default: `public`). Setiap perubahan tanpa `--permanent` hanya berlaku sementara (_runtime_) dan hilang saat reboot. Perubahan dengan `--permanent` tersimpan ke disk, tetapi baru aktif setelah `--reload`.

#### Syntax

```
# 1. Cek status, zone aktif, dan aturan saat ini
systemctl enable --now firewalld
firewall-cmd --get-active-zones
firewall-cmd --list-all [--zone=<zone>]

# 2. Tambah / hapus service & port secara permanen
firewall-cmd --permanent --add-service=<service> [--zone=<zone>]
firewall-cmd --permanent --remove-service=<service> [--zone=<zone>]
firewall-cmd --permanent --add-port=<port>/<tcp|udp> [--zone=<zone>]

# 3. Rich Rules (aturan spesifik berdasarkan source IP, port/service, action)
firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="<ip/prefix>" port port="<port>" protocol="tcp" accept'

# 4. Terapkan perubahan permanen ke runtime
firewall-cmd --reload

```

#### Contoh

Membuka layanan `http`, port `82/tcp`, dan mengizinkan SSH hanya dari subnet `192.168.10.0/24`:

```
firewall-cmd --permanent --add-service=http
firewall-cmd --permanent --add-port=82/tcp
firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="192.168.10.0/24" service name="ssh" accept'
firewall-cmd --reload

# Verifikasi
firewall-cmd --list-all

```

#### Practice

1. Cek zone aktif dengan `firewall-cmd --get-active-zones`.
2. Buka service `https` dan port `8080/tcp` secara permanen.
3. Jalankan `firewall-cmd --reload` dan pastikan keduanya muncul di `firewall-cmd --list-all`.

#### Common Mistakes

* **Pakai `--permanent` tapi lupa `--reload`:** Rule belum aktif saat dites.
* **Lupa `--permanent`:** Rule langsung hilang setelah reboot.
* **Mengedit zone yang salah:** Pastikan kamu mengubah zone tempat interface jaringanmu berada.

### B. Manage Default File Permissions (`umask`)

#### Penjelasan

**`umask`** menentukan izin apa yang **dikurangi (ditutup)** secara otomatis setiap kali file atau direktori baru dibuat.

* **Base permission File:** `666` (`rw-rw-rw-`) — file baru tidak pernah diberi izin execute (`x`) secara default.
* **Base permission Direktori:** `777` (`rwxrwxrwx`).
* **Rumus:** `Permission Default = Base Permission - umask`
  * Contoh `umask 022` (default root) $\rightarrow$ File: `644`, Dir: `755`.
  * Contoh `umask 002` (default user reguler) $\rightarrow$ File: `664`, Dir: `775`.
  * Contoh `umask 027` $\rightarrow$ File: `640`, Dir: `750` (_others_ tidak punya akses sama sekali).

#### Syntax

```
# 1. Cek umask saat ini
umask                                   # Format oktal (misal 0022)
umask -S                                # Format simbolik (misal u=rwx,g=rx,o=rx)

# 2. Ubah umask sementara (hanya sesi shell saat ini)
umask 027

# 3. Ubah umask PERMANEN:
# - Untuk 1 user tertentu : tambahkan 'umask 027' di ~/.bashrc
# - Untuk semua user      : tambahkan di /etc/profile.d/custom-umask.sh (atau /etc/bashrc)
# - Untuk default login   : ubah nilai UMASK di /etc/login.defs

```

#### Contoh

Mengatur agar setiap file baru yang dibuat oleh user `budi` otomatis memiliki permission `640` dan direktori `750` (`umask 027`):

```
# Tambahkan ke ~/.bashrc milik budi
echo "umask 027" >> /home/budi/.bashrc

# Uji dengan login ulang sebagai budi
su - budi -c "umask && touch /tmp/test_budi && ls -l /tmp/test_budi"

```

#### Practice

1. Cek umask saat ini dengan `umask`.
2. Ubah umask secara permanen untuk salah satu user lokal menjadi `077` (file `600`, dir `700`) melalui `~/.bashrc`.
3. Login sebagai user tersebut (`su - <user>`), buat 1 file dan 1 direktori di `/tmp`, lalu verifikasi permission-nya dengan `ls -l`.

#### Common Mistakes

* **Menjalankan `umask 027` langsung di terminal tanpa menyimpannya ke `~/.bashrc`:** Perubahan hilang saat logout/reboot.
* **Salah hitung pengurangan file vs direktori:** Ingat bahwa file dimulai dari `666` (bukan `777`). Jika `umask 027`, file menjadi `640`, bukan `750`.

### C. Configure Key-Based Authentication for SSH

#### Penjelasan

Otentikasi SSH berbasis kunci (_Key-Based_) menggunakan pasangan kriptografi: **Private Key** (disimpan aman di mesin klien) dan **Public Key** (disalin ke `~/.ssh/authorized_keys` di server tujuan).

Untuk hardening server SSH, konfigurasi disimpan di `/etc/ssh/sshd_config` atau file drop-in `/etc/ssh/sshd_config.d/<nama>.conf`.

#### Syntax

```
# --- Di Sisi Klien ---
ssh-keygen -t ed25519                   # Buat pasangan key (default: ~/.ssh/id_ed25519 & .pub)
ssh-copy-id <user>@<server>             # Salin public key ke server tujuan dengan permission tepat
ssh <user>@<server>                     # Uji login tanpa password

# --- Di Sisi Server (Hardening Opsional) ---
# Edit /etc/ssh/sshd_config.d/99-custom.conf:
#   PubkeyAuthentication yes
#   PasswordAuthentication no           # Matikan login password (pastikan key sudah diuji dulu!)
#   PermitRootLogin prohibit-password   # Root hanya boleh login pakai SSH key

sshd -t                                 # Validasi syntax sshd_config (WAJIB sebelum reload!)
systemctl reload sshd

```

#### Contoh

Membuat SSH key tanpa passphrase dan mengirimkannya ke user `budi` di server `192.168.10.20`:

```
# Generate key
ssh-keygen -t ed25519 -N "" -f ~/.ssh/id_ed25519

# Copy public key ke server tujuan
ssh-copy-id budi@192.168.10.20

# Uji login tanpa password
ssh budi@192.168.10.20 "whoami && hostname"

```

#### Practice

1. Generate key baru dengan `ssh-keygen -t ed25519`.
2. Kirim public key ke `localhost` (atau VM kedua) dengan `ssh-copy-id`.
3. Uji login SSH tanpa password, lalu cek permission `~/.ssh` (`700`) dan `~/.ssh/authorized_keys` (`600`).
4. Validasi konfigurasi SSH server dengan `sshd -t`.

#### Common Mistakes

* **Permission `~/.ssh` atau `authorized_keys` salah:** Jika menyalin manual tanpa `ssh-copy-id`, pastikan `chmod 700 ~/.ssh` dan `chmod 600 ~/.ssh/authorized_keys`.
* **Mematikan `PasswordAuthentication` sebelum mengetes SSH key:** Bisa mengunci dirimu sendiri di luar server.
* **Lupa `sshd -t` sebelum `systemctl reload sshd`:** Typo di config bisa membuat `sshd` gagal start.

### D. Set Enforcing and Permissive Modes for SELinux

#### Penjelasan

**SELinux (Security-Enhanced Linux)** adalah sistem _Mandatory Access Control (MAC)_ yang membatasi apa yang boleh diakses oleh setiap proses berdasarkan label/konteks keamanan.

Ada 3 mode SELinux:

* **`enforcing`:** Aktif penuh. Memblokir akses yang melanggar kebijakan dan mencatatnya di log. (**Wajib di RHCSA**).
* **`permissive`:** Tidak memblokir akses, hanya mencatat pelanggaran di log (berguna untuk troubleshooting).
* **`disabled`:** Mati total (hindari di RHEL/RHCSA).

#### Syntax

```
# 1. Cek mode SELinux saat ini
getenforce                              # Output singkat: Enforcing / Permissive / Disabled
sestatus                                # Output detail (mode runtime, mode config, policy)

# 2. Ubah mode SEMENTARA (runtime, hilang saat reboot)
setenforce 1                            # Enforcing
setenforce 0                            # Permissive

# 3. Ubah mode PERMANEN
# Edit /etc/selinux/config -> ubah baris:
# SELINUX=enforcing                     # (atau permissive)

```

#### Contoh

Memastikan SELinux berjalan di mode `Enforcing` baik secara runtime maupun permanen:

```
setenforce 1
sed -i 's/^SELINUX=.*/SELINUX=enforcing/' /etc/selinux/config

# Verifikasi keduanya
getenforce
grep '^SELINUX=' /etc/selinux/config

```

#### Practice

1. Cek status SELinux dengan `sestatus`.
2. Ubah sementara ke Permissive (`setenforce 0`), cek dengan `getenforce`, lalu kembalikan ke Enforcing (`setenforce 1`).
3. Pastikan `/etc/selinux/config` diset ke `SELINUX=enforcing`.

#### Common Mistakes

* **Hanya menjalankan `setenforce 1` saat `/etc/selinux/config` masih `permissive`:** Setelah reboot, SELinux kembali ke `permissive` dan soal dianggap gagal.

### E. List and Identify SELinux File and Process Context

#### Penjelasan

Hampir semua perintah Linux mendukung flag **`-Z`** untuk menampilkan konteks SELinux. Format konteks SELinux terdiri dari 4 bagian: `user:role:type:level` (contoh: `system_u:object_r:httpd_sys_content_t:s0`).

Di ujian RHCSA, bagian terpenting yang hampir selalu kamu olah adalah **Type** (berakhiran `_t`, misal `httpd_sys_content_t` untuk file web, `httpd_t` untuk proses Apache).

#### Syntax

```
ls -Z <file>                            # Lihat konteks SELinux file
ls -Zd <direktori>                      # Lihat konteks SELinux direktori
ps -eZ | grep <proses>                  # Lihat konteks SELinux proses yang berjalan
id -Z                                   # Lihat konteks SELinux user saat ini
ss -tulpnZ                              # Lihat port listening beserta konteks SELinux-nya

```

#### Contoh

```
# Cek konteks direktori default web server & proses httpd
ls -Zd /var/www/html
ps -eZ | grep httpd

```

#### Practice

1. Cek konteks SELinux direktori `/var/www/html` (atau `/etc/hosts`) menggunakan `ls -Zd`.
2. Cek konteks proses `sshd` menggunakan `ps -eZ | grep sshd`.
3. Perhatikan perbedaan saat kamu menjalankan `cp` vs `mv` terhadap sebuah file dari `/tmp` ke `/var/www/html` (`cp` mewarisi konteks tujuan; `mv` **membawa** konteks lama!).

#### Common Mistakes

* **Memindahkan file dengan `mv` dari `/root` atau `/tmp` ke `/var/www/html`:** File tetap membawa konteks lama (`admin_home_t` atau `user_tmp_t`), sehingga Apache (`httpd_t`) tidak bisa membacanya meskipun permission `chmod` sudah `644`.

### F. Restore Default File Contexts

#### Penjelasan

Jika sebuah file punya konteks SELinux yang salah (misalnya akibat `mv`), gunakan **`restorecon`** untuk mengembalikannya sesuai aturan default sistem.

Jika kamu membuat **direktori custom baru** (misal `/web_custom` untuk Apache) yang belum ada di database aturan SELinux, kamu harus mendaftarkan aturan permanennya dulu dengan **`semanage fcontext`**, lalu menerapkannya dengan **`restorecon`**.

_(Catatan: Perintah `semanage` berasal dari paket `policycoreutils-python-utils`.)_

#### Syntax

```
# 1. Kembalikan konteks file/direktori sesuai database SELinux saat ini
restorecon -Rv <path>                   # -R rekursif, -v verbose

# 2. Tambah aturan konteks PERMANEN untuk direktori custom
# Gunakan pola regex '(/.*)?' agar berlaku untuk direktori itu sendiri DAN semua isinya!
semanage fcontext -a -t <tipe_selinux> "<path>(/.*)?"
restorecon -Rv <path>                   # WAJIB dijalankan setelah semanage fcontext!

# 3. Lihat / hapus aturan fcontext custom yang sudah dibuat
semanage fcontext -l -C                 # -C = tampilkan hanya custom/local changes
semanage fcontext -d "<path>(/.*)?"

```

#### Contoh

Mengatur direktori custom `/srv/webdata` agar bisa dibaca oleh Apache (`httpd_sys_content_t`) secara permanen:

```
mkdir -p /srv/webdata
echo "Halo Web Custom" > /srv/webdata/index.html

# 1. Daftarkan aturan permanen di database SELinux
semanage fcontext -a -t httpd_sys_content_t "/srv/webdata(/.*)?"

# 2. Terapkan konteks ke filesystem
restorecon -Rv /srv/webdata

# 3. Verifikasi
ls -Zd /srv/webdata

```

#### Practice

1. Buat direktori `/tmp/test_web` dan file `/tmp/test_web/index.html`.
2. Daftarkan aturan fcontext permanen untuk `/tmp/test_web(/.*)?` dengan tipe `httpd_sys_content_t`.
3. Jalankan `restorecon -Rv /tmp/test_web`, lalu cek dengan `ls -Z /tmp/test_web`.
4. Cek daftar aturan custom dengan `semanage fcontext -l -C`.

#### Common Mistakes

* **Pakai `chcon` alih-alih `semanage fcontext` + `restorecon`:** Perubahan `chcon` bersifat sementara dan akan **tertimpa/hilang** saat sistem melakukan relabeling (`restorecon`).
* **Lupa `restorecon -Rv` setelah `semanage fcontext`:** `semanage fcontext` hanya menulis aturan ke database, belum mengubah label file di disk.
* **Lupa pola `(/.*)?`:** Menulis `"/srv/webdata"` saja hanya memberi label pada folder utamanya, tidak pada file di dalamnya.

### G. Manage SELinux Port Labels

#### Penjelasan

SELinux juga membatasi **port jaringan** mana saja yang boleh digunakan oleh sebuah daemon. Contoh klasik RHCSA: jika kamu mengubah `httpd` agar listen di port **`82/tcp`**, service `httpd` akan **gagal start** meskipun `firewalld` sudah dibuka—karena SELinux hanya mengizinkan `httpd_t` memakai port bertipe `http_port_t` (80, 443, 8080, dll.).

#### Syntax

```
# 1. Lihat daftar port yang terdaftar untuk tipe tertentu
semanage port -l | grep <keyword>       # Contoh: semanage port -l | grep http_port_t

# 2. Tambahkan port baru ke tipe SELinux secara PERMANEN
semanage port -a -t <tipe_port> -p <tcp|udp> <nomor-port>

# 3. Ubah (modify) jika port tersebut sudah terdaftar di tipe lain
semanage port -m -t <tipe_port> -p <tcp|udp> <nomor-port>

# 4. Hapus aturan port custom & lihat perubahan lokal
semanage port -d -t <tipe_port> -p <tcp|udp> <nomor-port>
semanage port -l -C

```

#### Contoh

Mengizinkan Apache (`httpd`) berjalan di port non-standar `82/tcp` (lengkap dengan `firewalld`):

```
# 1. Cek port http_port_t yang sudah ada
semanage port -l | grep -w http_port_t

# 2. Daftarkan port 82/tcp ke http_port_t
semanage port -a -t http_port_t -p tcp 82

# 3. Jangan lupa buka juga di firewalld!
firewall-cmd --permanent --add-port=82/tcp
firewall-cmd --reload

# 4. Verifikasi
semanage port -l -C

```

#### Practice

1. Cek daftar port yang diizinkan untuk `ssh_port_t` menggunakan `semanage port -l | grep ssh_port_t`.
2. Tambahkan port `2222/tcp` ke `ssh_port_t` dengan `semanage port -a -t ssh_port_t -p tcp 2222`.
3. Verifikasi dengan `semanage port -l -C`, lalu hapus kembali port `2222/tcp` dengan `semanage port -d`.

#### Common Mistakes

* **Lupa membuka di kedua sisi (SELinux DAN Firewalld):** `semanage port` mengizinkan _proses_ bind ke port; `firewall-cmd` mengizinkan _lalu lintas jaringan_ masuk ke port tersebut. Keduanya wajib dikonfigurasi.
* **Error `Port tcp/XXXX already defined`:** Artinya port itu sudah dipakai tipe SELinux lain. Gunakan flag `-m` (_modify_) alih-alih `-a` (_add_).

### H. Use Boolean Settings to Modify System SELinux Settings

#### Penjelasan

**SELinux Booleans** adalah saklar (`on`/`off`) bawaan untuk mengubah perilaku kebijakan SELinux secara cepat tanpa perlu menulis policy custom. Contoh umum: mengizinkan Apache mengakses home directory user (`httpd_enable_homedirs`) atau mengizinkan NFS home directory (`use_nfs_home_dirs`).

#### Syntax

```
# 1. Lihat daftar boolean dan statusnya
getsebool -a | grep <keyword>           # Daftar cepat status on/off
semanage boolean -l | grep <keyword>    # Daftar lengkap DENGAN deskripsi fungsinya
semanage boolean -l -C                  # Lihat hanya boolean yang sudah diubah dari default

# 2. Ubah boolean secara PERMANEN (WAJIB pakai -P!)
setsebool -P <nama_boolean> on          # Bisa juga pakai 1 / true
setsebool -P <nama_boolean> off         # Bisa juga pakai 0 / false

```

#### Contoh

Mengizinkan `httpd` mengakses home directory user secara permanen:

```
# Cari nama boolean yang tepat beserta deskripsinya
semanage boolean -l | grep httpd.*home

# Aktifkan secara permanen (-P)
setsebool -P httpd_enable_homedirs on

# Verifikasi
getsebool httpd_enable_homedirs

```

#### Practice

1. Cari boolean yang berkaitan dengan `nfs` menggunakan `semanage boolean -l | grep nfs`.
2. Aktifkan boolean `use_nfs_home_dirs` secara permanen dengan `setsebool -P use_nfs_home_dirs on`.
3. Verifikasi bahwa perubahan tercatat sebagai _custom_ di `semanage boolean -l -C`.

#### Common Mistakes

* **Lupa flag `-P` pada `setsebool`:** Tanpa `-P`, perubahan hanya berlaku sementara di memori dan langsung kembali ke default saat reboot.
