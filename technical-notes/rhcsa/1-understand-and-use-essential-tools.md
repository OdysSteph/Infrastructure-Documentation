# #1 Understand and use essential tools

## Understand and Use Essential Tools (RHCSA)

> **Prinsip Utama Ujian RHCSA:** Domain ini adalah fondasi kecepatan kerjamu selama ujian. Menguasai _redirection_, `grep`, `tar`, `vim`, dan `man` akan menghemat banyak waktu di semua soal lainnya.

### A. Access a Shell Prompt and Issue Commands with Correct Syntax

#### Penjelasan

Shell default di RHEL adalah **Bash** (`/bin/bash`). Prompt `$` menandakan user biasa, sedangkan `#` menandakan `root`. Struktur dasar perintah Linux selalu mengikuti pola: `command [options] [arguments]`.

* **Short options:** Pakai satu tanda hubung (`-a -l` atau digabung `-al`).
* **Long options:** Pakai dua tanda hubung (`--all`, `--human-readable`).
* **Quoting:** Single quote (`'...'`) mematikan semua karakter spesial (literal); Double quote (`"..."`) tetap mengeksekusi variabel (`$VAR`) dan command substitution (`$(...)`).

#### Syntax

```
command [options] [arguments]

# Shortcut produktivitas shell
Tab                 # Auto-complete perintah/path
Ctrl + C            # Hentikan proses yang sedang berjalan
Ctrl + R            # Cari riwayat perintah (reverse search)
history             # Lihat riwayat perintah
!<nomor>            # Jalankan ulang perintah berdasarkan nomor history
which <cmd>         # Cek lokasi binary sebuah perintah
type <cmd>          # Cek apakah perintah berupa builtin, alias, atau binary
```

#### Contoh

```
# Menggabungkan opsi & menggunakan command substitution
ls -lh /etc/hosts
echo "Hari ini: $(date +%F), User: $USER"
echo 'Literal tanpa ekspansi: $USER'
```

#### Practice

1. Jalankan `type cd` dan `type ls` untuk melihat perbedaan builtin dan alias.
2. Cetak teks `"Hostname saya adalah <hostname>"` menggunakan `echo` dan `$(hostname)`.
3. Tekan `Ctrl + R`, ketik `echo`, lalu tekan `Enter` untuk menjalankan ulang perintah tersebut.

#### Common Mistakes

* **Case-sensitive:** Linux membedakan huruf besar dan kecil (`File.txt` $\neq$ `file.txt`).
* **Lupa spasi:** Menulis `ls-la` alih-alih `ls -la`.
* **Salah pakai kutip:** Menggunakan `'...'` saat ingin menampilkan nilai variabel `$HOME` (hasilnya tercetak `$HOME`, bukan `/home/user`).

### B. Use Input-Output Redirection (`>`, `>>`, `|`, `2>`, etc.)

#### Penjelasan

Setiap proses Linux memiliki 3 _file descriptor_ standar:

| FD  | Nama                         | Default        |
| --- | ---------------------------- | -------------- |
| `0` | **stdin** (Standard Input)   | Keyboard       |
| `1` | **stdout** (Standard Output) | Layar/Terminal |
| `2` | **stderr** (Standard Error)  | Layar/Terminal |

Redirection mengalihkan aliran data ini ke file atau ke perintah lain menggunakan **pipe (`|`)**.

#### Syntax

```
cmd > file          # Arahkan stdout ke file (TIMPA / overwrite)
cmd >> file         # Arahkan stdout ke file (TAMBAH / append)
cmd 2> err.log      # Arahkan stderr saja ke file
cmd 2> /dev/null    # Buang pesan error agar output bersih
cmd &> all.log      # Arahkan stdout DAN stderr ke file yang sama
cmd > out 2>&1      # Cara POSIX untuk mengarahkan stdout & stderr ke file sama
cmd1 | cmd2         # Pipe: stdout dari cmd1 menjadi stdin untuk cmd2
cmd | tee file      # Tampilkan stdout di layar SEKALIGUS simpan ke file (-a untuk append)
```

#### Contoh

```
# Cari file .conf di /etc tanpa menampilkan error "Permission denied"
find /etc -name "*.conf" 2> /dev/null

# Simpan daftar user sekaligus tampilkan di layar
cat /etc/passwd | cut -d: -f1 | tee users.txt
```

#### Practice

1. Jalankan `ls /etc /tidak-ada > out.txt 2> err.txt`, lalu periksa isi `out.txt` dan `err.txt`.
2. Jalankan perintah yang sama, tetapi gabungkan stdout dan stderr ke satu file `gabungan.txt` menggunakan `&>`.
3. Gunakan pipe (`|`) untuk menghitung jumlah baris di `/etc/passwd` dengan `wc -l`.

#### Common Mistakes

* **Menimpa file penting dengan `>`:** Selalu gunakan `>>` saat menambahkan baris ke file konfigurasi seperti `/etc/fstab` atau `/etc/hosts`.
* **Salah urutan `2>&1 > file`:** Harus `> file 2>&1` (buka file dulu, baru arahkan stderr ke stdout).

### C. Use `grep` and Regular Expressions to Analyze Text

#### Penjelasan

`grep` digunakan untuk mencari baris teks yang cocok dengan pola tertentu (literal maupun **Regular Expression / Regex**). Sangat sering dipakai di ujian RHCSA untuk memfilter log atau file konfigurasi.

#### Syntax

```
grep [opsi] '<pola>' <file>

# Opsi wajib hafal:
# -i : Case-insensitive (abaikan besar/kecil huruf)
# -v : Invert match (tampilkan baris yang TIDAK cocok)
# -n : Tampilkan nomor baris
# -r : Rekursif ke dalam direktori
# -E : Extended Regex (mendukung +, ?, |, () tanpa backslash)
# -c : Hitung jumlah baris yang cocok

# Simbol Regex utama:
# ^kata   : Diawali dengan "kata"
# kata$   : Diakhiri dengan "kata"
# .       : Sembarang 1 karakter
# *       : 0 atau lebih pengulangan karakter sebelumnya
# [abc]   : Salah satu karakter di dalam kurung
# ^$      : Baris kosong
```

#### Contoh

```
# Cari baris yang diawali "root" di /etc/passwd
grep '^root' /etc/passwd

# Tampilkan isi file konfigurasi tanpa komentar (#) dan tanpa baris kosong
grep -Ev '^(#|$)' /etc/ssh/sshd_config

# Cari kata "error" atau "fail" (case-insensitive) di /var/log/messages
grep -iE 'error|fail' /var/log/messages
```

#### Practice

1. Cari semua baris di `/etc/passwd` yang diakhiri dengan `/sbin/nologin` menggunakan `grep`.
2. Hitung berapa banyak user yang menggunakan `/bin/bash` di `/etc/passwd` dengan `grep -c`.
3. Tampilkan semua baris aktif di `/etc/fstab` tanpa baris komentar `#` dan tanpa baris kosong menggunakan `grep -Ev '^(#|$)'`.

#### Common Mistakes

* **Lupa tanda kutip tunggal `'...'` pada pola regex:** Karakter seperti `$` atau `*` akan dieksekusi oleh Bash jika tidak dibungkus `'...'`.
* **Pakai `|` atau `+` tanpa `-E`:** Di `grep` standar (Basic Regex), `|` dianggap karakter biasa kecuali pakai `grep -E`.

### D. Access Remote Systems using SSH

#### Penjelasan

**SSH (Secure Shell)** digunakan untuk mengakses server remote secara terenkripsi (default port `22/tcp`). Otentikasi bisa menggunakan **password** atau **SSH Key** (lebih aman & tanpa password). Untuk menyalin file antar server lewat SSH, gunakan `scp` atau `rsync`.

#### Syntax

```
# 1. Login remote & eksekusi perintah tunggal
ssh <user>@<host>
ssh -p <port> <user>@<host>
ssh <user>@<host> "<perintah-remote>"

# 2. Setup SSH Key-Based Authentication
ssh-keygen -t ed25519                       # Generate pasangan key (private & public)
ssh-copy-id <user>@<host>                   # Salin public key ke ~/.ssh/authorized_keys remote

# 3. Transfer file via SSH
scp <file-lokal> <user>@<host>:<path-tujuan>
scp -r <dir-lokal> <user>@<host>:<path-tujuan>
```

#### Contoh

```
# Buat SSH key dan kirim ke server tujuan
ssh-keygen -t ed25519 -N "" -f ~/.ssh/id_ed25519
ssh-copy-id root@192.168.10.20

# Jalankan perintah di server remote tanpa masuk sesi interaktif
ssh root@192.168.10.20 "hostnamectl --static"

# Copy file ke server remote
scp /etc/hosts root@192.168.10.20:/tmp/
```

#### Practice

1. Generate SSH key baru menggunakan `ssh-keygen -t ed25519`.
2. Salin public key ke mesin lain (atau ke `localhost` untuk latihan) menggunakan `ssh-copy-id`.
3. Uji login SSH tanpa password dan coba kirim satu file ke `/tmp` menggunakan `scp`.

#### Common Mistakes

* **Permission `~/.ssh` atau `authorized_keys` terlalu terbuka:** SSH akan menolak key jika permission `~/.ssh` bukan `700` dan `authorized_keys` bukan `600`.
* **Salah kirim private key:** Yang dikirim ke server tujuan adalah `.pub` (public key), bukan private key. `ssh-copy-id` otomatis menangani ini dengan aman.

### E. Log in and Switch Users in Multi-User Targets

#### Penjelasan

Linux adalah sistem _multi-user_. Di konsol lokal (non-GUI), kamu bisa berpindah antar virtual console (`tty1`–`tty6`) menggunakan `Ctrl + Alt + F1..F6`. Di dalam sesi shell, kamu bisa berganti user menggunakan `su` atau menjalankan perintah sebagai user lain dengan `sudo`.

#### Syntax

```
# 1. Pindah user dengan su
su - <username>         # Login shell penuh (muat PATH, HOME, dan environment user tujuan)
su <username>           # Non-login shell (tetap pakai environment & direktori user lama)
su -                    # Pindah ke root (login shell penuh)

# 2. Jalankan perintah / shell sebagai user lain via sudo
sudo -i                 # Masuk login shell root
sudo -u <user> <cmd>    # Jalankan perintah sebagai user tertentu

# 3. Cek siapa yang sedang login
whoami                  # User efektif saat ini
w                       # Daftar semua user yang sedang login & aktivitasnya
who                     # Daftar user login beserta terminal (tty/pts)
```

#### Contoh

```
# Pindah ke user budi dengan environment lengkap miliknya
su - budi
pwd                     # Output: /home/budi

# Kembali ke user sebelumnya
exit
```

#### Practice

1. Cek user saat ini dengan `whoami` dan lihat sesi aktif dengan `w`.
2. Pindah ke user lain dengan `su - <username>`, cek `pwd` dan `echo $PATH`, lalu ketik `exit`.
3. Bandingkan dengan `su <username>` (tanpa tanda `-`) dan lihat perbedaannya pada `pwd`.

#### Common Mistakes

* **Lupa tanda `-` pada `su -`:** Tanpa `-`, kamu masih berada di direktori lama dan variabel `$PATH` kadang tidak memuat `/sbin` atau `/usr/sbin`. Selalu biasakan `su -`.
* **Bertumpuk-tumpuk `su` tanpa `exit`:** Menjalankan `su -` berulang kali membuka subshell bertingkat. Gunakan `exit` (atau `Ctrl + D`) untuk kembali.

### F. Archive, Compress, Unpack, and Uncompress Files (`tar`, `gzip`, `bzip2`)

#### Penjelasan

* **Archive (`tar`):** Menggabungkan banyak file/direktori menjadi satu file `.tar` (belum dikompresi).
* **Compression (`gzip`, `bzip2`, `xz`):** Memperkecil ukuran file. `tar` bisa langsung memanggil algoritma kompresi saat membuat atau mengekstrak arsip.

| Algoritma | Flag di `tar` | Ekstensi Umum      |
| --------- | ------------- | ------------------ |
| **gzip**  | `-z`          | `.tar.gz` / `.tgz` |
| **bzip2** | `-j`          | `.tar.bz2`         |
| **xz**    | `-J`          | `.tar.xz`          |

#### Syntax

```
# 1. Buat arsip terkompresi (c=create, v=verbose, f=file)
tar -czvf <arsip.tar.gz> <target...>        # gzip
tar -cjvf <arsip.tar.bz2> <target...>       # bzip2
tar -cJvf <arsip.tar.xz> <target...>        # xz

# 2. Lihat isi arsip tanpa mengekstrak (t=list)
tar -tf <arsip.tar.*>

# 3. Ekstrak arsip (x=extract, -C=direktori tujuan)
tar -xvf <arsip.tar.*>                      # tar modern otomatis deteksi kompresi!
tar -xvf <arsip.tar.*> -C /path/tujuan

# 4. Kompresi / dekompresi file tunggal (non-tar)
gzip <file>       /  gunzip <file.gz>
bzip2 <file>      /  bunzip2 <file.bz2>
```

#### Contoh

```
# Backup direktori /etc/yum.repos.d ke /tmp/repos.tar.bz2
tar -cjvf /tmp/repos.tar.bz2 /etc/yum.repos.d

# Cek isinya
tar -tf /tmp/repos.tar.bz2

# Ekstrak ke direktori /tmp/restore
mkdir -p /tmp/restore
tar -xvf /tmp/repos.tar.bz2 -C /tmp/restore
```

#### Practice

1. Buat arsip terkompresi `gzip` dari `/etc/hosts` dan `/etc/hostname` ke `/tmp/net.tar.gz`.
2. Buat arsip terkompresi `bzip2` dari `/var/log/boot.log` (atau direktori kecil di `/etc`) ke `/tmp/backup.tar.bz2`.
3. Ekstrak `/tmp/net.tar.gz` ke direktori `/tmp/test_extract` menggunakan flag `-C`.

#### Common Mistakes

* **Salah posisi flag `-f`:** Flag `-f` **harus** langsung diikuti nama file arsip (`tar -czvf arsip.tar.gz ...`). Jika menulis `tar -cfvz ...`, `tar` akan membuat file bernama `vz`!
* **Direktori tujuan `-C` belum ada:** `tar -xvf ... -C /dir/baru` akan gagal jika `/dir/baru` belum dibuat dengan `mkdir -p`.

### G. Create and Edit Text Files

#### Penjelasan

Editor standar yang pasti tersedia di semua instalasi RHEL adalah **Vim** (`vim` / `vi`). Di RHEL 9+, `nano` juga sering tersedia, tetapi menguasai mode dasar `vim` adalah keharusan untuk RHCSA.

Tiga mode utama di `vim`:

1. **Command/Normal Mode** (default saat buka, tekan `Esc` untuk kembali ke sini).
2. **Insert Mode** (untuk mengetik teks: `i`, `a`, `o`).
3. **Ex/Last-line Mode** (untuk simpan/keluar/cari-ganti: diawali `:`).

#### Syntax

```
vim <nama-file>

# Di dalam Vim (Normal Mode):
i / a / o       # Masuk Insert Mode (before cursor / after cursor / new line below)
dd              # Hapus (cut) 1 baris
yy              # Copy (yank) 1 baris
p               # Paste di bawah kursor
u               # Undo
Ctrl + r        # Redo
/<kata>         # Cari teks ke bawah (n = next, N = previous)
gg / G          # Lompat ke baris paling atas / paling bawah

# Di dalam Vim (Ex Mode):
:w              # Save (write)
:q              # Quit
:wq atau :x     # Save dan quit
:q!             # Keluar paksa TANPA simpan
:set nu         # Tampilkan nomor baris
:%s/lama/baru/g # Cari & ganti semua kata "lama" jadi "baru" di seluruh file
```

#### Contoh

```
# Buat file cepat tanpa membuka editor (Here-Document)
cat << 'EOF' > /tmp/catatan.txt
Baris pertama
Baris kedua
EOF

# Buka dan edit dengan vim
vim /tmp/catatan.txt
```

#### Practice

1. Buka file baru `vim /tmp/latihan.txt`, masuk Insert Mode (`i`), ketik 3 baris teks.
2. Tekan `Esc`, duplikasi baris terakhir dengan `yy` lalu `p`.
3. Ganti salah satu kata di seluruh file menggunakan `:%s/kata1/kata2/g`, lalu simpan dan keluar dengan `:wq`.

#### Common Mistakes

* **Panik saat tidak bisa mengetik atau keluar dari Vim:** Selalu tekan `Esc` beberapa kali dulu untuk memastikan kamu kembali ke Normal Mode, baru ketik `:wq` atau `:q!`.
* **File `.swp` tertinggal:** Terjadi jika terminal tertutup paksa saat Vim terbuka. Hapus file `.namafile.swp` jika yakin tidak ada sesi Vim lain yang mengedit file tersebut.

### H. Create, Delete, Copy, and Move Files and Directories

#### Penjelasan

Manajemen file dan direktori dasar menggunakan `touch`, `mkdir`, `cp`, `mv`, dan `rm`. Kamu juga bisa memanfaatkan **Brace Expansion** (`{...}`) untuk membuat banyak file/folder sekaligus.

#### Syntax

```
touch <file>                    # Buat file kosong / perbarui timestamp
mkdir -p <dir1/dir2/dir3>       # Buat direktori beserta parent-nya jika belum ada
cp <sumber> <tujuan>            # Copy file
cp -r <dir-sumber> <tujuan>     # Copy direktori secara rekursif
cp -a <sumber> <tujuan>         # Copy archive (pertahankan permission, owner, timestamp, link)
mv <sumber> <tujuan>            # Pindahkan ATAU ganti nama (rename) file/direktori
rm <file>                       # Hapus file
rm -rf <direktori>              # Hapus direktori beserta seluruh isinya secara paksa
```

#### Contoh

```
# Buat struktur direktori bertingkat & 3 file sekaligus
mkdir -p /tmp/projek/{src,docs,logs}
touch /tmp/projek/src/app{1..3}.conf

# Copy seluruh direktori dengan mempertahankan atribut asli
cp -a /tmp/projek /tmp/projek_backup

# Rename file dan hapus direktori backup
mv /tmp/projek/src/app1.conf /tmp/projek/src/main.conf
rm -rf /tmp/projek_backup
```

#### Practice

1. Buat direktori `/tmp/lab/a/b/c` dalam satu perintah menggunakan `mkdir -p`.
2. Buat file `file1.txt`, `file2.txt`, `file3.txt` di dalamnya menggunakan brace expansion `touch /tmp/lab/a/b/c/file{1..3}.txt`.
3. Salin direktori `/tmp/lab` ke `/tmp/lab_copy` menggunakan `cp -a`, lalu hapus `/tmp/lab_copy` dengan `rm -rf`.

#### Common Mistakes

* **Lupa `-r` saat menyalin atau menghapus direktori:** `cp` dan `rm` standar menolak direktori tanpa `-r` (atau `-a`).
* **Salah ketik spasi pada `rm -rf`:** Hati-hati saat mengetik path dengan `rm -rf` sebagai `root`, selalu periksa ulang path sebelum tekan Enter.

### I. Create Hard and Soft Links

#### Penjelasan

| Karakteristik                  | Hard Link                                          | Soft (Symbolic) Link                                     |
| ------------------------------ | -------------------------------------------------- | -------------------------------------------------------- |
| **Cara kerja**                 | Menunjuk langsung ke **Inode** (data) yang sama    | Menunjuk ke **path/nama** file target (seperti shortcut) |
| **Lintas Filesystem/Partisi?** | **Tidak bisa**                                     | **Bisa**                                                 |
| **Bisa untuk Direktori?**      | **Tidak bisa**                                     | **Bisa**                                                 |
| **Jika file asli dihapus?**    | Data **tetap aman** & bisa diakses lewat hard link | Link menjadi **rusak (broken/dangling)**                 |

#### Syntax

```
ln <file-asli> <nama-hardlink>          # Buat Hard Link
ln -s <target-asli> <nama-symlink>      # Buat Soft / Symbolic Link

# Inspeksi link dan nomor inode
ls -li <file>                           # -i menampilkan nomor Inode
```

#### Contoh

```
echo "Data Penting" > /tmp/asli.txt

# Buat hard link dan soft link
ln /tmp/asli.txt /tmp/hard.txt
ln -s /tmp/asli.txt /tmp/soft.txt

# Bandingkan nomor Inode (asli.txt dan hard.txt punya inode sama!)
ls -li /tmp/asli.txt /tmp/hard.txt /tmp/soft.txt
```

#### Practice

1. Buat file `/tmp/source.txt` berisi teks bebas.
2. Buat hard link `/tmp/source_hard.txt` dan symbolic link `/tmp/source_soft.txt` ke file tersebut.
3. Cek inode keduanya dengan `ls -li /tmp/source*`.
4. Hapus `/tmp/source.txt`, lalu coba baca isi `/tmp/source_hard.txt` dan `/tmp/source_soft.txt` untuk melihat perbedaannya.

#### Common Mistakes

* **Terbalik urutan argumen `ln`:** Urutannya selalu **TARGET dulu, baru NAMA LINK** (`ln -s <target> <link>`), sama seperti `cp <sumber> <tujuan>`.
* **Membuat symlink dengan path relatif:** Jika symlink dipindahkan ke direktori lain, path relatif bisa patah. Biasakan menggunakan **absolute path** (`/path/lengkap/ke/target`) saat membuat `ln -s`.

### J. List, Set, and Change Standard `ugo/rwx` Permissions

#### Penjelasan

Setiap file dan direktori memiliki 3 kategori kepemilikan: **u** (User/Owner), **g** (Group), dan **o** (Others).

| Izin        | Simbol | Nilai Oktal | Efek pada File                  | Efek pada Direktori                             |
| ----------- | ------ | ----------- | ------------------------------- | ----------------------------------------------- |
| **Read**    | `r`    | `4`         | Membaca isi file                | Melihat daftar nama file (`ls`)                 |
| **Write**   | `w`    | `2`         | Mengubah isi file               | Membuat/menghapus file di dalamnya              |
| **Execute** | `x`    | `1`         | Menjalankan file (skrip/binary) | Masuk ke direktori (`cd`) & akses metadata file |

#### Syntax

```
# 1. Lihat permission & kepemilikan
ls -l <file>
ls -ld <direktori>                      # Lihat permission direktori itu sendiri (bukan isinya)

# 2. Ubah permission dengan chmod
chmod <oktal> <target>                  # Contoh: chmod 640 file.txt, chmod 755 script.sh
chmod [u|g|o|a][+|-|=][r|w|x] <target>  # Simbolik: chmod g+w file.txt, chmod o-rwx dir/
chmod -R <mode> <direktori>             # Rekursif ke semua isi direktori

# 3. Ubah kepemilikan (owner & group) dengan chown
chown <user>:<group> <target>           # Ubah owner dan group sekaligus
chown <user> <target>                   # Ubah owner saja
chown :<group> <target>                 # Ubah group saja (atau pakai chgrp)
chown -R <user>:<group> <direktori>     # Rekursif
```

#### Contoh

```
# Set skrip agar bisa dieksekusi owner & group, tidak bisa diakses others (750)
chmod 750 /usr/local/bin/backup.sh

# Tambahkan izin write untuk group pada direktori bersama
chmod g+w /srv/shared

# Ubah pemilik dan grup direktori secara rekursif
chown -R budi:sysadmin /srv/shared
```

#### Practice

1. Buat file `/tmp/rahasia.txt` dan atur permission-nya menjadi `600` (`rw-------`).
2. Buat direktori `/tmp/kolaborasi`, ubah group-nya ke `wheel` dengan `chown :wheel /tmp/kolaborasi`, dan atur permission-nya menjadi `770`.
3. Verifikasi hasilnya dengan `ls -l /tmp/rahasia.txt` dan `ls -ld /tmp/kolaborasi`.

#### Common Mistakes

* **Memberi `chmod -R 777` atau `chmod -R +x` ke direktori berisi file biasa:** File teks tidak seharusnya punya izin execute. Jika ingin memberi `x` hanya pada direktori (dan file yang sudah executable) secara rekursif, gunakan `X` kapital: `chmod -R g+rwX <dir>`.
* **Lupa `-d` saat `ls -l <direktori>`:** Tanpa `-d`, `ls -l` menampilkan isi direktori, bukan permission direktori tersebut.

### K. Locate, Read, and Use System Documentation (`man`, `info`, `/usr/share/doc`)

#### Penjelasan

Di ujian RHCSA, tidak ada akses internet, tetapi **semua dokumentasi resmi dan contoh konfigurasi sudah ada di dalam sistem**. Mengetahui cara mencarinya dengan cepat adalah penyelamat saat lupa syntax.

* **`man` (Manual Pages):** Dokumentasi utama, dibagi menjadi beberapa _section_ (1: User commands, 5: File formats/config seperti `fstab`, 8: System admin commands).
* **`info`:** Dokumentasi GNU yang lebih panjang dengan sistem navigasi hyperlink.
* **`/usr/share/doc/`:** Berisi README, changelog, dan **file contoh konfigurasi** dari paket yang terinstal.

#### Syntax

```
# 1. Manual pages (man)
man <topik>                     # Buka manual default
man <section> <topik>           # Contoh: man 5 passwd (format file), man 1 passwd (perintah)
man -k <keyword>                # Cari topik berdasarkan keyword (sama dengan apropos)
mandb                           # Perbarui database pencarian man -k jika kosong

# Di dalam halaman man:
/<kata>                         # Cari kata (n = next, N = prev)
q                               # Keluar

# 2. Info pages & dokumentasi paket
info <topik>
ls /usr/share/doc/<nama-paket>/
```

#### Contoh

```
# Cari dokumentasi terkait "fstab"
man -k fstab

# Buka manual format file /etc/passwd (Section 5), bukan perintah passwd (Section 1)
man 5 passwd

# Cari contoh konfigurasi chrony atau httpd di /usr/share/doc
ls /usr/share/doc/chrony/
```

#### Practice

1. Jalankan `man -k "cron"` untuk melihat daftar manual page terkait cron beserta nomor section-nya.
2. Buka `man 5 crontab`, tekan `/`, ketik `EXAMPLE`, lalu tekan `Enter` untuk langsung melompat ke bagian contoh.
3. Periksa isi direktori `/usr/share/doc/` untuk paket `sudo` atau `openssh` dan temukan file dokumentasinya.

#### Common Mistakes

* **Salah section `man`:** Mengetik `man passwd` membuka manual perintah `passwd` (Section 1), padahal yang dicari adalah struktur file `/etc/passwd` (Section 5).
* **`man -k` mengembalikan "nothing appropriate":** Jalankan `mandb` sebagai `root` untuk membangun ulang indeks manual page.
