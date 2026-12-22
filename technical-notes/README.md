# Nano Guide

Dokumen ini berisi kumpulan _shortcut_ dan konfigurasi **GNU Nano** yang paling sering digunakan sehari-hari saat mengedit file konfigurasi server (RHEL / Oracle Linux 9), Nginx, manifest Kubernetes YAML, maupun skrip. Berbeda dengan Vi/Vim yang memiliki banyak mode, Nano bersifat **modeless**—begitu file dibuka, Anda bisa langsung mengetik seperti di Notepad.

### 1. Persiapan Awal di RHEL / Oracle Linux 9

Pada instalasi minimal Red Hat / Oracle Linux 9, paket `nano` terkadang belum terpasang secara default. Instal paketnya terlebih dahulu (RHEL/OL9 menyertakan GNU Nano versi 5.x yang sudah mendukung nomor baris, _undo/redo_, dan komentar otomatis):

```
sudo dnf install -y nano

# (Opsional) Jadikan nano sebagai editor default sistem (untuk crontab, visudo, git commit)
echo "export EDITOR=nano" >> ~/.bashrc
echo "export VISUAL=nano" >> ~/.bashrc
source ~/.bashrc

```

#### Cara Membaca Simbol Shortcut di Bawah Layar Nano

Di bagian bawah jendela Nano selalu tertera panduan tombol dengan dua simbol utama:

* **`^` (Caret)** berarti tombol **`Ctrl`**. Contoh: **`^X`** artinya tekan **`Ctrl + X`**.
* **`M-` (Meta)** berarti tombol **`Alt`** (atau tekan **`Esc`** sekali lalu lepas, kemudian tekan tombol hurufnya jika menggunakan terminal Mac/SSH tertentu yang memblokir tombol Alt). Contoh: **`M-U`** artinya tekan **`Alt + U`**.

### 2. Save & Keluar dari Nano (Paling Sering Dipakai)

| **Shortcut**                 | **Fungsi & Langkah**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| ---------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`Ctrl + O`** _(Write Out)_ | **Save** (menyimpan file). Setelah menekan `Ctrl + O`, Nano akan menampilkan nama file di bagian bawah $\rightarrow$ tekan **`Enter`** untuk mengonfirmasi. _(Anda juga bisa mengganti nama file di sini untuk melakukan **Save As**)._                                                                                                                                                                                                                                                                                                            |
| **`Ctrl + X`** _(Exit)_      | <p><strong>Keluar dari Nano</strong>. Jika ada perubahan yang belum disimpan, Nano akan bertanya <code>Save modified buffer?</code>:</p><p><br></p><p>• Tekan <strong><code>Y</code></strong> (<em>Yes</em>) lalu <strong><code>Enter</code></strong> untuk <strong>Save &#x26; Keluar</strong>.</p><p><br></p><p>• Tekan <strong><code>N</code></strong> (<em>No</em>) untuk <strong>Keluar tanpa menyimpan</strong>.</p><p><br></p><p>• Tekan <strong><code>Ctrl + C</code></strong> untuk <strong>Batal keluar</strong> (kembali mengedit).</p> |
| **`Ctrl + C`**               | Membatalkan perintah yang sedang aktif di menu bawah (misal batal save atau batal mencari).                                                                                                                                                                                                                                                                                                                                                                                                                                                        |

#### Trik Darurat: Lupa Ketik `sudo` Saat Edit File Sistem

Jika Anda terlanjur mengedit `/etc/nginx/nginx.conf` tanpa `sudo` dan muncul pesan error `[ Error writing /etc/nginx/nginx.conf: Permission denied ]` saat menekan `Ctrl + O`:

1. Jangan panik! Tekan **`Ctrl + O`**, ubah jalur penyimpanan sementara menjadi **`/tmp/nginx.conf.bak`**, lalu tekan **`Enter`**.
2. Tekan **`Ctrl + X`** lalu **`N`** untuk keluar dari Nano.
3.  Timpa file aslinya dengan `sudo`:

    ```
    sudo cp /tmp/nginx.conf.bak /etc/nginx/nginx.conf

    ```

### 3. Navigasi Kursor & Lompat Posisi Cepat

Selain menggunakan **tombol panah** (`↑` `↓` `←` `→`), gunakan kombinasi tombol berikut untuk berpindah dengan cepat di dalam file konfigurasi panjang:

* **Awal & Akhir Baris:**
  * **`Home`** atau **`Ctrl + A`** : Lompat ke paling awal baris.
  * **`End`** atau **`Ctrl + E`** : Lompat ke paling akhir baris.
* **Awal & Akhir File:**
  * **`Alt + \`** _(backslash)_ : Lompat ke **baris paling atas (baris 1)** file.
  * **`Alt + /`** _(slash)_ : Lompat ke **baris paling bawah** file.
* **Lompat ke Nomor Baris Tertentu:**
  * **`Ctrl + _`** _(Ctrl + Shift + `-`)_ atau **`Alt + G`** : Ketik nomor baris tujuan (misal `45`), lalu tekan **`Enter`**.
* **Gulir Halaman:**
  * **`Page Down`** atau **`Ctrl + V`** : Turun 1 halaman penuh.
  * **`Page Up`** atau **`Ctrl + Y`** : Naik 1 halaman penuh.
* **Pindah Per Kata:**
  * **`Ctrl + Panah Kanan`** (atau `Alt + Space`) : Lompat maju 1 kata.
  * **`Ctrl + Panah Kiri`** (atau `Ctrl + Space`) : Lompat mundur 1 kata.
* **Cek Pasangan Kurung:**
  * **`Alt + ]`** : Saat kursor berada di `{`, `[`, atau `(`, tekan `Alt + ]` untuk melompat langsung ke kurung tutup pasangannya.

### 4. Blok (Mark), Copy, Cut, & Paste

#### Cara 1: Tanpa Blok (Per Baris — Paling Cepat)

* **Cut 1 Baris Penuh:** Tekan **`Ctrl + K`**. _(Jika Anda menekan `Ctrl + K` 5 kali berturut-turut, kelima baris tersebut terpotong dan tersimpan menjadi satu kesatuan di clipboard Nano!)._
* **Copy 1 Baris Penuh:** Tekan **`Alt + 6`**.
* **Paste:** Arahkan kursor ke baris tujuan, lalu tekan **`Ctrl + U`** (_Uncut_).

#### Cara 2: Dengan Blok / Seleksi Teks (`Alt + A`)

1. Arahkan kursor ke titik awal teks yang ingin di-copy atau di-cut.
2. Tekan **`Alt + A`** (atau **`Ctrl + 6`**) — muncul tulisan `[ Mark Set ]` di bagian bawah.
3. Gerakkan tombol **panah** (`↑` `↓` `←` `→`) untuk menyorot teks yang diinginkan.
4. Pilih aksi:
   * Tekan **`Alt + 6`** untuk **Copy** teks yang disorot.
   * Tekan **`Ctrl + K`** untuk **Cut / Hapus** teks yang disorot.
5. Arahkan kursor ke lokasi baru, lalu tekan **`Ctrl + U`** untuk **Paste**.

#### Menghapus Teks Secara Cepat

* **`Ctrl + D`** : Hapus 1 karakter tepat di bawah kursor (seperti tombol _Delete_).
* **`Ctrl + H`** : Hapus 1 karakter di kiri kursor (seperti tombol _Backspace_).
* **`Ctrl + K`** : Hapus 1 baris penuh.
* **Menghapus SELURUH isi file:** Tekan **`Alt + \`** (ke baris 1) $\rightarrow$ tekan **`Alt + A`** (mulai blok) $\rightarrow$ tekan **`Alt + /`** (blok sampai baris terakhir) $\rightarrow$ tekan **`Ctrl + K`** (hapus semua).

#### Copy & Paste dari / ke Luar Terminal (Windows/Mac ke SSH Nano)

* **Paste dari luar ke dalam Nano (Penting untuk YAML!):** Jika fitur _auto-indent_ aktif saat Anda mem-paste kode YAML dari clipboard Windows/Mac, indentasi sering menjadi miring berantakan (_staircase effect_).
  1. Tekan **`Alt + I`** sebelum paste (muncul `[ Auto indent disabled ]`).
  2. Klik kanan / `Ctrl + Shift + V` / `Cmd + V` untuk paste.
  3. Tekan **`Alt + I`** lagi untuk mengaktifkan kembali _auto-indent_.
* **Copy dari dalam Nano ke luar terminal:** Tahan tombol **`Shift`** pada keyboard saat menyorot teks dengan mouse, lalu klik kanan $\rightarrow$ **Copy** (atau `Ctrl + Shift + C`). _(Pastikan nomor baris dimatikan sementara dengan `Alt + N` agar angka nomor baris tidak ikut ter-copy)._

### 5. Undo & Redo

* **`Alt + U`** : **Undo** (membatalkan perubahan terakhir; bisa ditekan berulang kali).
* **`Alt + E`** : **Redo** (mengembalikan perubahan yang baru saja di-_undo_).

### 6. Search & Find/Replace

#### A. Mencari Teks (`Ctrl + W`)

1. Tekan **`Ctrl + W`** (_Where Is_).
2. Ketik kata yang dicari, lalu tekan **`Enter`**.
3. Untuk melompat ke hasil pencarian **berikutnya**, tekan **`Alt + W`**.
4. _(Tip: Saat prompt `Search:` terbuka, tekan **`Alt + C`** untuk mengaktifkan/mematikan mode **Case Sensitive**)._

#### B. Find & Replace (`Ctrl + \`)

1. Tekan **`Ctrl + \`** (atau **`Alt + R`**).
2. Ketik **kata lama** yang ingin diganti, lalu tekan **`Enter`**.
3. Ketik **kata baru** penggantinya, lalu tekan **`Enter`**.
4. Nano akan menyorot kecocokan pertama dan menampilkan pilihan di bawah:
   * **`Y`** (_Yes_) : Ganti yang ini saja, lalu lanjut ke berikutnya.
   * **`N`** (_No_) : Lewati yang ini, lanjut ke berikutnya.
   * **`A`** (_All_) : **Ganti SEMUA** kecocokan di seluruh file sekaligus!
   * **`Ctrl + C`** : Berhenti / batalkan proses replace.

### 7. Trik Wajib Edit File Konfigurasi (Nomor Baris, Komentar Massal & Indentasi)

* **Tampilkan / Sembunyikan Nomor Baris:** Tekan **`Alt + N`** (sangat membantu saat membaca pesan error seperti _"syntax error on line 42"_ di Nginx atau YAML).
* **Beri / Hapus Tanda Komentar (`#`) di Banyak Baris Sekaligus:**
  1. Blok baris-baris yang diinginkan menggunakan **`Alt + A`** dan panah `↓`.
  2. Tekan **`Alt + 3`** — Nano otomatis menambahkan tanda `#` di depan semua baris tersebut!
  3. Tekan **`Alt + 3`** sekali lagi untuk **menghapus** tanda `#` (_uncomment_) secara massal.
* **Geser Indentasi (Spasi Kiri / Kanan):**
  * Blok baris dengan **`Alt + A`**, lalu tekan **`Alt + }`** untuk menggeser ke **kanan**, atau **`Alt + {`** untuk menggeser ke **kiri**.
* **Matikan Pemotongan Baris Panjang (**_**Soft Wrap**_**):** Tekan **`Alt + S`** jika baris log atau konfigurasi yang sangat panjang terlihat terpotong di tepi kanan layar.

### 8. Konfigurasi `~/.nanorc` Praktis untuk SysAdmin & DevOps

Buat file `~/.nanorc` di direktori home Anda agar pewarnaan sintaks (_syntax highlighting_ untuk YAML, Nginx, Bash, JSON), nomor baris, dan spasi otomatis selalu aktif setiap kali membuka Nano:

```
cat << 'EOF' > ~/.nanorc
# Aktifkan pewarnaan sintaks bawaan untuk YAML, Nginx, Bash, JSON, Dockerfile, dll
include "/usr/share/nano/*.nanorc"

# Selalu tampilkan nomor baris di sisi kiri
set linenumbers

# Ubah tombol Tab menjadi spasi (Wajib untuk file manifest Kubernetes YAML!)
set tabstospaces
set tabsize 2

# Otomatis mengikuti indentasi baris sebelumnya saat menekan Enter
set autoindent

# Mengizinkan klik mouse untuk memindahkan posisi kursor di dalam terminal
set mouse

# Menampilkan posisi baris dan kolom kursor secara terus-menerus di bawah layar
set constantshow
EOF
```
