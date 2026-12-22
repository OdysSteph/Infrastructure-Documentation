# #9 Manage users and groups

## Manage Users and Groups (RHCSA)

> **Prinsip Utama Ujian RHCSA:** Selalu verifikasi hasil perubahan user/group menggunakan `id <user>` atau `getent passwd/group <nama>`, dan **selalu** gunakan `visudo` saat mengatur hak akses `sudo` agar tidak merusak akses root.

### A. Create, Delete, and Modify Local User Accounts

#### Penjelasan

Informasi akun lokal di Linux disimpan di beberapa file inti:

* `/etc/passwd`: Menyimpan metadata user (username, UID, GID, komentar, home directory, shell).
* `/etc/shadow`: Menyimpan hash password dan kebijakan masa berlaku (_aging_) password.
* `/etc/skel/`: Direktori template yang isinya otomatis disalin ke home directory user baru.

Rentang **UID** di RHEL: `0` untuk `root`, `1–999` untuk akun sistem/service, dan `1000+` untuk user reguler.

#### Syntax

```
# 1. Buat user baru
useradd [opsi] <username>
# Opsi penting:
#   -u <UID>          : Tentukan UID spesifik
#   -g <group>        : Tentukan primary group
#   -G <grp1,grp2>    : Tentukan supplementary group
#   -c "<komentar>"   : Deskripsi/nama lengkap (GECOS)
#   -s <shell>        : Login shell (misal /bin/bash atau /sbin/nologin)
#   -d <home-dir>     : Lokasi home directory custom

# 2. Modifikasi user yang sudah ada
usermod [opsi] <username>
# Opsi tambahan penting:
#   -d <dir-baru> -m  : Pindah home directory sekaligus memindahkan isinya
#   -l <nama-baru>    : Ganti username

# 3. Hapus user
userdel <username>                      # Hapus user saja (home directory tetap ada)
userdel -r <username>                   # Hapus user BESERTA home directory & mail spool

# 4. Inspeksi user
id <username>
getent passwd <username>
```

#### Contoh

Membuat user `budi` dengan UID `2050` dan shell `/bin/bash`, membuat akun service `appuser` tanpa akses login interaktif, lalu memindahkan home directory `budi`:

```
# Buat user reguler dengan UID spesifik
useradd -u 2050 -c "Budi Santoso" -s /bin/bash budi

# Buat user tanpa akses login shell (sering keluar di ujian RHCSA)
useradd -s /sbin/nologin appuser

# Pindah home directory budi beserta isinya
usermod -d /opt/budi -m budi

# Verifikasi
id budi
getent passwd budi appuser
```

#### Practice

1. Buat user `natasha` dengan UID `1500` dan komentar `"System Admin"`.
2. Buat user `sarah` yang tidak memiliki akses login interaktif (`/sbin/nologin`).
3. Verifikasi kedua user menggunakan `getent passwd natasha sarah`.
4. Hapus user `sarah` beserta home directory-nya menggunakan `userdel -r sarah`.

#### Common Mistakes

* **Lupa `-r` saat `userdel`:** Home directory lama tertinggal di `/home/` dengan kepemilikan UID yatim (_orphan_).
* **Lupa `-m` saat mengubah home directory (`usermod -d`):** Hanya mengubah path di `/etc/passwd` tanpa membuat atau memindahkan file dari home directory lama.
* **Salah path shell non-interaktif:** Gunakan `/sbin/nologin` (cek daftar shell valid di `/etc/shells`).

### B. Change Passwords and Adjust Password Aging

#### Penjelasan

Kebijakan default password aging untuk **user baru** diatur di `/etc/login.defs` (`PASS_MAX_DAYS`, `PASS_MIN_DAYS`, `PASS_WARN_AGE`). Namun, mengubah `/etc/login.defs` **tidak** mengubah akun yang sudah ada. Untuk mengatur password dan aging akun yang sudah ada, gunakan `passwd` dan `chage`.

#### Syntax

```
# 1. Set atau ubah password
passwd <username>                               # Interaktif
echo "<password>" | passwd --stdin <username>   # Non-interaktif (cepat untuk lab/skrip)

# 2. Kunci / buka kunci akun
usermod -L <username>                           # Lock akun (menambah tanda ! di /etc/shadow)
usermod -U <username>                           # Unlock akun

# 3. Kelola password aging dengan chage
chage -l <username>                             # Lihat detail aging saat ini
chage -m <hari> <username>                      # Minimum days sebelum boleh ganti password
chage -M <hari> <username>                      # Maximum days masa berlaku password
chage -W <hari> <username>                      # Warning days sebelum expired
chage -I <hari> <username>                      # Inactive days setelah expired sebelum akun dikunci
chage -E <YYYY-MM-DD> <username>                # Tanggal kedaluwarsa akun (Account expires)
chage -d 0 <username>                           # Paksa user ganti password saat login berikutnya
```

#### Contoh

Mengatur password untuk `budi`, membatasi masa berlaku password maksimal 90 hari dengan peringatan 7 hari sebelumnya, dan memaksa `budi` mengganti password saat login pertama:

```
# Set password
echo "Rahasia123!" | passwd --stdin budi

# Atur aging: min 2 hari, max 90 hari, warn 7 hari, akun expired 31 Des 2027
chage -m 2 -M 90 -W 7 -E 2027-12-31 budi

# Paksa ganti password saat login berikutnya
chage -d 0 budi

# Verifikasi
chage -l budi
```

#### Practice

1. Berikan password pada user `natasha` menggunakan `passwd`.
2. Atur agar password `natasha` wajib diganti setiap `60` hari, dengan peringatan `5` hari sebelumnya.
3. Atur agar akun `natasha` otomatis kedaluwarsa dalam 30 hari dari sekarang (tips: hitung tanggal dengan `date -d "+30 days" +%Y-%m-%d`).
4. Verifikasi seluruh pengaturan dengan `chage -l natasha`.

#### Common Mistakes

* **Mengira edit `/etc/login.defs` langsung berlaku ke user lama:** File ini hanya berlaku untuk user yang dibuat _setelah_ file diedit. User lama wajib diubah pakai `chage`.
* **Tertukar `-m` (kecil) dan `-M` (besar):** `-m` adalah _minimum_ hari, `-M` adalah _maximum_ hari.
* **Salah format tanggal di `chage -E`:** Selalu gunakan format `YYYY-MM-DD`.

### C. Create, Delete, and Modify Local Groups and Group Memberships

#### Penjelasan

Daftar grup lokal disimpan di `/etc/group`. Setiap user memiliki:

* **Primary Group:** Grup utama (hanya 1). Semua file baru yang dibuat user otomatis dimiliki oleh primary group ini.
* **Supplementary (Secondary) Group:** Grup tambahan (bisa banyak) untuk memberikan akses ekstra ke direktori/resource tertentu.

#### Syntax

```
# 1. Manajemen Group
groupadd [-g <GID>] <nama-group>        # Buat group baru (opsional: GID spesifik)
groupmod -n <nama-baru> <nama-lama>     # Ganti nama group
groupmod -g <GID-baru> <nama-group>     # Ganti GID group
groupdel <nama-group>                   # Hapus group

# 2. Manajemen keanggotaan (Membership)
usermod -g <primary-group> <username>   # Ubah Primary Group user
usermod -aG <group1,group2> <username>  # TAMBAHKAN user ke Supplementary Group (WAJIB pakai -a!)
gpasswd -d <username> <nama-group>      # Keluarkan user dari Supplementary Group

# 3. Inspeksi Group
getent group <nama-group>
id <username>
```

#### Contoh

Membuat grup `sysadmin` dengan GID `3000`, memasukkan `budi` ke dalam grup `sysadmin` tanpa menghapus grup lamanya, lalu melihat hasilnya:

```
# Buat group dengan GID 3000
groupadd -g 3000 sysadmin

# Tambahkan budi ke supplementary group sysadmin
usermod -aG sysadmin budi

# Verifikasi keanggotaan
id budi
getent group sysadmin
```

#### Practice

1. Buat grup bernama `devteam` dengan GID `4000`.
2. Tambahkan user `natasha` ke supplementary group `devteam` menggunakan `usermod -aG`.
3. Cek hasilnya dengan `id natasha` untuk memastikan grup lamanya tidak hilang.
4. Keluarkan `natasha` dari `devteam` dengan `gpasswd -d natasha devteam`, lalu hapus grup `devteam`.

#### Common Mistakes

* **Lupa flag `-a` saat menjalankan `usermod -G` (Kesalahan Paling Klasik RHCSA):** Menjalankan `usermod -G devteam budi` tanpa `-a` akan **menghapus** `budi` dari semua supplementary group sebelumnya (termasuk `wheel`!). Selalu pakai `-aG`.
* **Menghapus primary group yang masih dipakai user:** `groupdel` akan gagal jika masih ada user yang menjadikan grup tersebut sebagai primary group-nya. Ubah primary group user dulu (`usermod -g`) atau hapus user-nya.

### D. Configure Privileged Access

#### Penjelasan

Untuk menjalankan perintah administratif tanpa login langsung sebagai `root`, RHEL menggunakan `sudo`.

* Secara default, semua anggota grup **`wheel`** sudah memiliki akses `sudo` penuh (dengan memasukkan password mereka sendiri).
* Konfigurasi utama ada di `/etc/sudoers`, tetapi **best practice** (dan standar ujian) adalah membuat file drop-in terpisah di `/etc/sudoers.d/<nama-file>`.
* **Wajib** mengedit menggunakan `visudo` karena `visudo` otomatis memeriksa syntax sebelum menyimpan.

#### Syntax

```
# 1. Beri akses sudo standar lewat grup wheel
usermod -aG wheel <username>

# 2. Buat / edit konfigurasi sudo custom di /etc/sudoers.d/
visudo -f /etc/sudoers.d/<nama-file>

# 3. Format aturan di dalam file sudoers:
# <user atau %group>   <host>=(<run-as-user>)   [NOPASSWD:] <perintah>
budi                   ALL=(ALL)                ALL                     # Sudo penuh pakai password
%sysadmin              ALL=(ALL)                NOPASSWD: ALL           # Sudo penuh tanpa password
natasha                ALL=(ALL)                NOPASSWD: /usr/bin/dnf  # Hanya perintah tertentu

# 4. Verifikasi syntax & cek hak akses sudo user
visudo -c                               # Cek seluruh file sudoers dari syntax error
sudo -l -U <username>                   # Lihat daftar perintah yang boleh dijalankan user
```

#### Contoh

Memberikan akses `sudo` penuh **tanpa password** untuk seluruh anggota grup `sysadmin` melalui file `/etc/sudoers.d/sysadmin`:

```
# Buat file drop-in menggunakan visudo (atau tulis lalu validasi dengan visudo -c)
echo "%sysadmin ALL=(ALL) NOPASSWD: ALL" > /etc/sudoers.d/sysadmin
chmod 440 /etc/sudoers.d/sysadmin

# Validasi syntax (WAJIB!)
visudo -c

# Verifikasi hak akses salah satu anggota grup sysadmin
sudo -l -U budi
```

#### Practice

1. Masukkan user `natasha` ke dalam grup `wheel` menggunakan `usermod -aG wheel natasha`.
2. Buat file `/etc/sudoers.d/natasha` menggunakan `visudo -f /etc/sudoers.d/natasha` agar `natasha` bisa menjalankan semua perintah dengan `sudo` tanpa password (`NOPASSWD: ALL`).
3. Jalankan `visudo -c` untuk memastikan tidak ada syntax error.
4. Uji dengan `su - natasha` lalu jalankan `sudo whoami` (harus langsung keluar `root` tanpa prompt password).

#### Common Mistakes

* **Edit `/etc/sudoers` langsung dengan `vim` tanpa `visudo`:** Jika ada satu saja typo, `sudo` akan rusak total di seluruh sistem. Selalu gunakan `visudo` atau cek dengan `visudo -c`.
* **Lupa tanda `%` untuk grup:** Menulis `sysadmin ALL=(ALL) ALL` tanpa `%` akan dianggap sebagai _username_ `sysadmin`, bukan _group_ `sysadmin`.
* **Salah urutan aturan (Last Match Wins):** Jika seorang user masuk ke grup `wheel` (yang butuh password) dan di bawahnya ada aturan `NOPASSWD`, maka aturan terakhir yang menang. Karena file di `/etc/sudoers.d/` dibaca belakangan sesuai abjad, menaruh aturan custom di `/etc/sudoers.d/` akan menimpa aturan default `wheel`.
