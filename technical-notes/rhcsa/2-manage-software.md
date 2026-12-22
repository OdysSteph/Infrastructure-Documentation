# #2 Manage software

> **Prinsip Utama Ujian RHCSA:** Di awal ujian, konfigurasi repository RPM biasanya menjadi tugas pertama karena tugas-tugas berikutnya (install `httpd`, `autofs`, `stratis`, dll.) bergantung pada repository yang bekerja dengan benar.

### A. Configure Access to RPM Repositories

#### Penjelasan

Di RHEL, manajemen paket RPM menggunakan **DNF** (`dnf`). DNF mengambil paket dari **repository** yang didefinisikan dalam file berekstensi `.repo` di direktori `/etc/yum.repos.d/`.

Di RHEL modern, terdapat dua repository inti:

* **BaseOS:** Berisi paket inti sistem operasi (kernel, systemd, utilitas dasar).
* **AppStream:** Berisi aplikasi user-space, runtime, dan bahasa pemrograman (httpd, Python, MariaDB, dll.).

Konfigurasi repository dapat dilakukan secara manual dengan membuat file `.repo` atau secara otomatis menggunakan `dnf config-manager`.

#### Syntax

```
# 1. Cek daftar repository aktif & seluruh repository
dnf repolist
dnf repolist --all

# 2. Tambah repository via CLI (otomatis membuat file .repo)
dnf config-manager --add-repo <url-repo>

# 3. Enable / Disable repository yang sudah ada
dnf config-manager --set-enabled <repo-id>
dnf config-manager --set-disabled <repo-id>

# 4. Bersihkan cache & bangun ulang metadata repo
dnf clean all
dnf makecache
```

**Format manual file `/etc/yum.repos.d/<nama>.repo`:**

```
[<repo-id>]
name=<Deskripsi Repository>
baseurl=<http://... | https://... | file:///...>
enabled=1
gpgcheck=0
# Jika gpgcheck=1, wajib tambahkan baris berikut:
# gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release
```

#### Contoh

Membuat konfigurasi repository lokal/internal untuk `BaseOS` dan `AppStream` di `/etc/yum.repos.d/rhel.repo`:

```
cat << 'EOF' > /etc/yum.repos.d/rhel.repo
[baseos]
name=RHEL BaseOS
baseurl=http://content.example.com/rhel9/x86_64/dvd/BaseOS
enabled=1
gpgcheck=0

[appstream]
name=RHEL AppStream
baseurl=http://content.example.com/rhel9/x86_64/dvd/AppStream
enabled=1
gpgcheck=0
EOF

# Verifikasi repository terbaca dengan benar
dnf repolist
```

#### Practice

1. Buat file `/etc/yum.repos.d/local.repo` yang mengarah ke URL atau mount point ISO lokal (`file:///mnt/BaseOS` dan `file:///mnt/AppStream`).
2. Jalankan `dnf clean all && dnf repolist` untuk memastikan tidak ada error metadata.
3. Coba nonaktifkan salah satu repo dengan `dnf config-manager --set-disabled <repo-id>`, verifikasi dengan `dnf repolist --all`, lalu aktifkan kembali.

#### Common Mistakes

* **Ekstensi file bukan `.repo`:** File di `/etc/yum.repos.d/` yang tidak berakhiran `.repo` akan diabaikan oleh DNF.
* **Salah format `baseurl`:** Lupa protokol (`http://` atau `file:///` dengan **tiga** garis miring untuk path lokal).
* **`gpgcheck=1` tanpa `gpgkey`:** Instalasi paket akan gagal karena DNF tidak menemukan kunci publik GPG untuk verifikasi.
* **Repo ID duplikat:** Menggunakan `[repo-id]` yang sama di dua file berbeda menyebabkan konflik konfigurasi.

### B. Install and Remove RPM Software Packages

#### Penjelasan

* **`dnf`** adalah tool utama untuk menginstal, memperbarui, mencari, dan menghapus paket karena mampu **menyelesaikan dependensi secara otomatis**.
* **`rpm`** adalah tool tingkat rendah untuk manajemen paket lokal. Di RHCSA, `rpm` paling sering dipakai untuk **inspeksi/query** paket yang sudah terinstal (tidak menyelesaikan dependensi).
* **Package Groups** memungkinkan instalasi sekumpulan paket sekaligus berdasarkan fungsi (misal: `"Development Tools"` atau `"Web Server"`).

#### Syntax

```
# 1. Pencarian & informasi paket
dnf search <keyword>
dnf info <nama-paket>
dnf provides <path-file-atau-perintah>      # Cari paket penyedia file/perintah tertentu
dnf list installed                          # Daftar semua paket terinstal

# 2. Install, update, dan remove paket
dnf install -y <nama-paket>
dnf install -y ./<paket-lokal>.rpm          # Install file .rpm lokal + tarik dependensi dari repo
dnf update -y [<nama-paket>]                # Update satu paket atau seluruh sistem
dnf remove -y <nama-paket>

# 3. Manajemen Package Group
dnf group list
dnf group install -y "<Nama Group>"
dnf group remove -y "<Nama Group>"

# 4. Inspeksi paket dengan rpm
rpm -qa                                     # List semua paket terinstal
rpm -q <nama-paket>                         # Cek apakah paket terinstal
rpm -ql <nama-paket>                        # List semua file milik paket
rpm -qf <path-file>                         # Cek file ini milik paket apa
```

#### Contoh

Mencari paket yang menyediakan perintah `semanage`, menginstalnya, lalu memverifikasi dengan `rpm`:

```
# Cari tahu paket mana yang menyediakan perintah semanage
dnf provides */semanage

# Install paket hasilnya
dnf install -y policycoreutils-python-utils

# Verifikasi instalasi dan cek daftar file konfigurasinya
rpm -q policycoreutils-python-utils
rpm -qc httpd                               # Cek khusus file konfigurasi milik httpd

# Hapus paket jika tidak diperlukan
dnf remove -y policycoreutils-python-utils
```

#### Practice

1. Gunakan `dnf provides */dig` untuk menemukan nama paket yang menyediakan perintah `dig`.
2. Instal paket tersebut menggunakan `dnf install -y`.
3. Cek lokasi file biner `dig` dengan `which dig`, lalu verifikasi kepemilikan paketnya dengan `rpm -qf <path>`.
4. Hapus paket tersebut dengan `dnf remove -y` dan pastikan `rpm -q <paket>` menyatakan paket tidak terinstal.

#### Common Mistakes

* **Menggunakan `rpm -ivh` untuk file `.rpm` lokal:** Jika paket punya dependensi, `rpm` akan langsung gagal. Selalu gunakan `dnf install ./file.rpm`.
* **Menebak nama paket:** Nama paket sering berbeda dengan nama perintahnya (misal: perintah `dig` ada di `bind-utils`, perintah `semanage` ada di `policycoreutils-python-utils`). Biasakan pakai `dnf provides */<perintah>`.
* **Lupa tanda kutip pada Package Group:** Nama group yang mengandung spasi (seperti `"Development Tools"`) wajib diapit tanda kutip.

### C. Configure Access to Flatpak Repositories

#### Penjelasan

**Flatpak** adalah sistem distribusi aplikasi lintas-distro yang berjalan secara terisolasi (_sandboxed_) dengan _runtime_ sendiri, sehingga tidak bergantung pada library host RHEL.

Repository pada Flatpak disebut **remotes** (contoh paling umum: **Flathub** atau repo internal perusahaan). Remote dapat dikonfigurasi dalam dua cakupan (_scope_):

* **System-wide (`--system`):** Default saat dijalankan oleh `root`. Dapat diakses oleh semua user.
* **Per-user (`--user`):** Hanya berlaku untuk user yang menjalankannya (tidak butuh akses `root`).

#### Syntax

```
# 1. Lihat daftar remote yang terkonfigurasi
flatpak remotes
flatpak remotes -d                          # Detail lengkap (termasuk URL & scope)

# 2. Tambah remote baru (file .flatpakrepo)
flatpak remote-add --if-not-exists <nama-remote> <url-flatpakrepo>
flatpak remote-add --user --if-not-exists <nama-remote> <url-flatpakrepo>

# 3. Modifikasi status remote (enable / disable)
flatpak remote-modify --disable <nama-remote>
flatpak remote-modify --enable <nama-remote>

# 4. Hapus remote
flatpak remote-delete <nama-remote>
```

#### Contoh

Menambahkan repository Flathub secara system-wide, memverifikasi, lalu menonaktifkan dan mengaktifkannya kembali:

```
# Pastikan paket flatpak sudah terinstal
dnf install -y flatpak

# Tambah remote flathub secara system-wide
flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo

# Cek daftar remote beserta URL-nya
flatpak remotes -d

# Nonaktifkan sementara, lalu aktifkan lagi
flatpak remote-modify --disable flathub
flatpak remote-modify --enable flathub
```

#### Practice

1. Pastikan `flatpak` terinstal di sistem.
2. Tambahkan remote `flathub` menggunakan URL `.flatpakrepo` resmi secara system-wide.
3. Verifikasi remote dengan `flatpak remotes -d` dan pastikan kolom `Options` menunjukkan `system`.
4. Coba disable remote tersebut, cek perubahannya dengan `flatpak remotes --show-disabled`, lalu enable kembali.

#### Common Mistakes

* **Lupa flag `--if-not-exists`:** Jika remote dengan nama yang sama sudah ada, `flatpak remote-add` akan menghasilkan error.
* **Tertukar antara `--system` dan `--user`:** Menambahkan remote dengan `--user` saat login sebagai `root` membuat user biasa tidak bisa melihat remote tersebut.
* **URL salah:** `flatpak remote-add` membutuhkan URL ke file konfigurasi `.flatpakrepo`, bukan sekadar URL halaman web.

### D. Install and Remove Flatpak Software Packages

#### Penjelasan

Aplikasi Flatpak diidentifikasi menggunakan **Application ID** dengan format _reverse-DNS_ (contoh: `org.mozilla.firefox`, `org.gimp.GIMP`).

Saat menginstal aplikasi Flatpak, sistem otomatis mengunduh **Runtime** (kumpulan library dasar) yang dibutuhkan aplikasi tersebut. Saat aplikasi dihapus, runtime-nya sering kali masih tertinggal dan perlu dibersihkan secara manual.

#### Syntax

```
# 1. Cari aplikasi di remote yang aktif
flatpak search <keyword>

# 2. Install aplikasi
flatpak install -y <nama-remote> <app-id>

# 3. Cek aplikasi & runtime yang terinstal
flatpak list                                # Semua (aplikasi + runtime)
flatpak list --app                          # Khusus aplikasi saja
flatpak info <app-id>                       # Detail aplikasi (versi, origin, commit)

# 4. Jalankan & update aplikasi
flatpak run <app-id>
flatpak update -y [<app-id>]

# 5. Hapus aplikasi & bersihkan runtime yang tidak terpakai
flatpak uninstall -y <app-id>
flatpak uninstall --unused -y               # Bersihkan runtime yatim (orphan)
```

#### Contoh

Mencari, menginstal, memverifikasi, dan menghapus aplikasi Flatpak (misal `org.gnome.Calculator`):

```
# Cari aplikasi kalkulator
flatpak search calculator

# Install dari remote flathub
flatpak install -y flathub org.gnome.Calculator

# Verifikasi aplikasi sudah terinstal
flatpak list --app
flatpak info org.gnome.Calculator

# Hapus aplikasi beserta runtime yang tidak lagi dibutuhkan
flatpak uninstall -y org.gnome.Calculator
flatpak uninstall --unused -y
```

#### Practice

1. Cari sebuah aplikasi ringan (misal `calculator` atau `text editor`) menggunakan `flatpak search`.
2. Instal aplikasi tersebut dari remote yang sudah dikonfigurasi dengan `flatpak install -y`.
3. Verifikasi dengan `flatpak list --app` dan cek detailnya dengan `flatpak info <app-id>`.
4. Hapus aplikasi tersebut dengan `flatpak uninstall -y <app-id>`, lalu bersihkan runtime sisanya dengan `flatpak uninstall --unused -y`.

#### Common Mistakes

* **Salah mengetik Application ID:** App ID bersifat _case-sensitive_ (misal `org.gimp.GIMP`, bukan `org.gimp.gimp`). Selalu salin langsung dari output `flatpak search`.
* **Lupa membersihkan unused runtime:** Menghapus aplikasi tidak otomatis menghapus runtime berukuran besar yang ikut terunduh. Biasakan jalankan `flatpak uninstall --unused -y`.
* **Salah scope saat `uninstall`:** Jika aplikasi diinstal dengan `--user`, maka saat menghapusnya juga harus menyertakan `--user` (atau tanpa flag jika diinstal secara `--system`).
