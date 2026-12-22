# VIM Guide

Dokumen ini berisi kumpulan perintah dan tombol **Vi / Vim** yang paling sering digunakan dalam pekerjaan sehari-hari saat mengedit file konfigurasi server (RHEL / Oracle Linux 9), Nginx, manifest Kubernetes YAML, maupun skrip. Seluruh fitur yang jarang terpakai sudah dipangkas agar panduan ini langsung ke inti praktik lapangan.

### 1. Persiapan Awal di RHEL / Oracle Linux 9

Pada server Linux minimal, perintah `vi` sering menjalankan versi terbatas (`vim-minimal`) yang membuat tombol panah berubah menjadi huruf `A/B/C/D` atau tombol _Backspace_ tidak berfungsi. Instal versi penuhnya terlebih dahulu:

```
sudo dnf install -y vim-enhanced
echo "alias vi='vim'" >> ~/.bashrc
echo "export EDITOR=vim" >> ~/.bashrc
source ~/.bashrc

```

### 2. Pahami 4 Mode Utama Vim (Kunci Agar Tidak Bingung)

Sebelum menekan tombol apa pun, selalu perhatikan tulisan di **pojok kiri bawah layar**:

1. **Normal Mode (Mode Perintah — Default saat baru buka file):**
   * Di mode ini keyboard **tidak** dipakai untuk mengetik huruf, melainkan untuk navigasi, _copy_, _cut_, _paste_, dan _undo_.
   * Untuk kembali ke mode ini dari mode mana pun: tekan **`Esc`** (tekan 1–2 kali jika ragu).
2. **Insert Mode (Mode Mengetik):**
   * Muncul tulisan `-- INSERT --` di kiri bawah. Keyboard berfungsi normal seperti Notepad.
   * Masuk ke mode ini dengan menekan **`i`** (atau `a`, `o`, `A`).
3. **Visual Mode (Mode Blok / Sorot Teks):**
   * Muncul tulisan `-- VISUAL --` di kiri bawah. Dipakai untuk memblok teks sebelum di-_copy_ atau di-_cut_.
   * Masuk dengan menekan **`v`** (blok per karakter) atau **`V`** (blok per baris penuh).
4. **Command-Line Mode (Mode Perintah Bawah):**
   * Muncul tanda **`:`** di baris paling bawah. Dipakai untuk _save_, keluar, nomor baris, dan _find & replace_.

### 3. Save & Keluar dari Vim (Paling Sering Dipakai)

Pastikan Anda berada di **Normal Mode** (tekan **`Esc`** terlebih dahulu) sebelum mengetik perintah berikut:

| **Perintah**                                | **Fungsi**                                                                                                     |
| ------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| **`:w`** + `Enter`                          | **Save** (menyimpan perubahan tanpa keluar dari Vim).                                                          |
| **`:wq`** + `Enter` atau **`:x`** + `Enter` | **Save & Quit** (menyimpan perubahan lalu keluar dari Vim).                                                    |
| **`ZZ`** _(Shift + Z dua kali)_             | Cara cepat **Save & Quit** tanpa perlu mengetik `:`.                                                           |
| **`:q`** + `Enter`                          | **Quit** (keluar dari Vim — hanya berhasil jika tidak ada perubahan).                                          |
| **`:q!`** + `Enter`                         | **Force Quit** (keluar paksa **tanpa menyimpan** perubahan apa pun / membatalkan semua editan).                |
| **`ZQ`** _(Shift + Z lalu Q)_               | Cara cepat keluar paksa tanpa menyimpan.                                                                       |
| **`:e!`** + `Enter`                         | **Reload / Reset** (membuang semua editan yang belum disimpan dan mengembalikan isi file seperti awal dibuka). |

#### Trik Darurat: Lupa Ketik `sudo` Saat Edit File Sistem

Jika Anda mengedit `/etc/nginx/nginx.conf` tanpa `sudo` dan muncul error `E45: 'readonly' option is set`, jangan panik dan jangan tutup terminal. Ketik perintah ini untuk memaksa _save_ dengan `sudo`:

```
:w !sudo tee % > /dev/null

```

_(Setelah muncul konfirmasi, tekan `Enter`, lalu ketik `:q!` untuk keluar)._

### 4. Navigasi Kursor & Lompat Posisi Cepat

Di **Normal Mode**, selain menggunakan **tombol panah** (`↑` `↓` `←` `→`), gunakan tombol berikut untuk berpindah dengan cepat:

* **Awal & Akhir Baris:**
  * **`0`** _(angka nol)_ : Lompat ke paling awal baris.
  * **`^`** : Lompat ke karakter pertama yang bukan spasi pada baris tersebut.
  * **`$`** : Lompat ke paling akhir baris.
* **Awal & Akhir File:**
  * **`gg`** : Lompat ke **baris paling atas (baris 1)** file.
  * **`G`** _(Shift + g)_ : Lompat ke **baris paling bawah** file.
  * **`<nomor>G`** atau **`:<nomor>`** + `Enter` : Lompat ke baris nomor tertentu (contoh: `25G` atau `:25` untuk ke baris 25).
* **Pindah Per Kata:**
  * **`w`** : Lompat maju ke awal kata berikutnya.
  * **`b`** : Lompat mundur ke awal kata sebelumnya.
* **Gulir Halaman:**
  * **`Page Down`** atau **`Ctrl + d`** : Turun setengah layar.
  * **`Page Up`** atau **`Ctrl + u`** : Naik setengah layar.
* **Cek Pasangan Kurung:**
  * **`%`** : Saat kursor berada di `{`, `[`, atau `(`, tekan `%` untuk melompat langsung ke kurung tutup pasangannya (sangat berguna mengecek blok config Nginx/JSON).

### 5. Cara Masuk ke Insert Mode (Mulai Mengetik)

Pilih tombol yang paling dekat dengan posisi yang ingin Anda ketik (di **Normal Mode**):

* **`i`** : Mulai mengetik **di sebelah kiri** (sebelum) kursor.
* **`a`** : Mulai mengetik **di sebelah kanan** (setelah) kursor.
* **`I`** _(Shift + i)_ : Otomatis lompat ke **awal baris** dan langsung siap mengetik.
* **`A`** _(Shift + a)_ : Otomatis lompat ke **ujung akhir baris** dan langsung siap mengetik (sangat praktis untuk menambah `;` atau teks di akhir baris).
* **`o`** : Membuat **baris baru di bawah** kursor dan langsung siap mengetik.
* **`O`** _(Shift + o)_ : Membuat **baris baru di atas** kursor dan langsung siap mengetik.

_(Ingat: setelah selesai mengetik, selalu tekan **`Esc`** untuk kembali ke Normal Mode)._

### 6. Copy (Yank), Cut (Delete), & Paste

Di Vim, setiap teks yang Anda hapus menggunakan **`d`** (Delete) atau **`x`** otomatis tersimpan di clipboard internal Vim, sehingga **`d` berfungsi sekaligus sebagai Cut**.

#### A. Copy (Yank — `y`)

* **`yy`** : Copy **1 baris penuh** tempat kursor berada.
* **`5yy`** : Copy **5 baris** ke bawah (ganti angka `5` sesuai jumlah baris yang diinginkan).
* **`yw`** : Copy **1 kata** dari posisi kursor ke kanan.
* **`y$`** : Copy dari posisi kursor hingga **akhir baris**.
* **Copy dengan Blok (Visual Mode):**
  1. Tekan **`V`** _(Shift + v)_ untuk memblok 1 baris penuh, lalu tekan panah `↓` / `↑` untuk memilih baris-baris yang mau di-copy.
  2. Tekan **`y`** untuk menyalin blok tersebut.

#### B. Cut / Delete (`d` dan `x`)

* **`x`** : Hapus **1 karakter** tepat di bawah kursor (seperti tombol _Delete_).
* **`X`** _(Shift + x)_ : Hapus **1 karakter** di kiri kursor (seperti tombol _Backspace_).
* **`dw`** : Hapus / cut **1 kata** dari kursor ke kanan.
* **`ciw`** : Hapus **1 kata penuh** tempat kursor berada (meski kursor di tengah kata) dan **langsung masuk Insert Mode** untuk mengetik kata pengganti.
* **`ci"`** atau **`ci'`** : Hapus seluruh teks **di dalam tanda kutip** `"..."` atau `'...'` dan **langsung masuk Insert Mode** (sangat cepat untuk ganti IP, password, atau image tag!).
* **`dd`** : Hapus / cut **1 baris penuh**.
* **`5dd`** : Hapus / cut **5 baris** ke bawah.
* **`D`** _(Shift + d)_ : Hapus / cut dari posisi kursor hingga **ujung akhir baris**.
* **`ggdG`** : **Hapus / kosongkan SELURUH isi file!** (`gg` ke atas $\rightarrow$ `dG` hapus sampai baris paling bawah).

#### C. Paste (`p` dan `P`)

* **`p`** _(huruf kecil)_ : Paste **di bawah** baris kursor (jika yang di-copy/cut berupa baris), atau **di sebelah kanan** kursor (jika yang di-copy/cut berupa kata/karakter).
* **`P`** _(Shift + p)_ : Paste **di atas** baris kursor, atau **di sebelah kiri** kursor.

#### D. Copy & Paste dari / ke Luar Terminal (Windows/Mac ke SSH Vim)

* **Paste dari luar ke dalam Vim:**
  1. Sebelum paste, ketik **`:set paste`** + `Enter` (mencegah indentasi berantakan saat paste YAML/config).
  2. Masuk ke Insert Mode (`i`), lalu klik kanan / `Ctrl+Shift+V` / `Cmd+V`.
  3. Tekan `Esc`, lalu ketik **`:set nopaste`** + `Enter`.
* **Copy dari dalam Vim ke luar terminal:**
  * Tahan tombol **`Shift`** di keyboard Anda sambil menyorot teks menggunakan mouse, lalu klik kanan $\rightarrow$ **Copy** (atau `Ctrl+Shift+C`).

### 7. Undo, Redo, & Ulangi Perintah Terakhir

Pastikan berada di **Normal Mode** (`Esc`):

* **`u`** : **Undo** (membatalkan perubahan terakhir; bisa ditekan berkali-kali).
* **`Ctrl + r`** : **Redo** (mengembalikan perubahan yang baru saja di-_undo_).
* **`.`** _(tombol titik)_ : **Mengulangi perubahan terakhir** di posisi kursor baru (misal: baru saja menghapus 1 baris dengan `dd`, tekan `.` untuk menghapus baris berikutnya lagi).

### 8. Search (Pencarian Teks)

Di **Normal Mode** (`Esc`):

* **`/kata_dicari`** + `Enter` : Mencari teks ke arah **bawah**.
* **`?kata_dicari`** + `Enter` : Mencari teks ke arah **atas**.
* **`n`** : Lompat ke hasil pencarian **berikutnya** (_next_).
* **`N`** _(Shift + n)_ : Lompat ke hasil pencarian **sebelumnya** (_previous_).
* **`*`** _(Shift + 8)_ : Langsung mencari kata yang sedang berada tepat di bawah kursor ke seluruh file.
* **`:noh`** + `Enter` : Menghilangkan warna sorotan (_highlight_) kuning setelah selesai mencari.
* **Mencari tanpa peduli huruf besar/kecil:** Tambahkan `\c` di belakang kata pencarian, contoh: `/error\c` (akan menemukan `error`, `Error`, maupun `ERROR`).

### 9. Find & Replace (Cari & Ganti Teks)

Gunakan perintah substitusi (`:s`) di **Normal Mode** (`Esc`):

*   **Ganti semua kata di seluruh file:**

    ```
    :%s/kata_lama/kata_baru/g

    ```
*   **Ganti semua kata di seluruh file dengan konfirmasi satu per satu (Paling Aman):**

    ```
    :%s/kata_lama/kata_baru/gc

    ```

    _(Saat ditanya: tekan **`y`** = ganti, **`n`** = lewati, **`a`** = ganti semua sisanya, **`q`** = berhenti)._
*   **Ganti kata hanya pada baris kursor saat ini saja:**

    ```
    :s/kata_lama/kata_baru/g

    ```
*   **Ganti kata tanpa membedakan huruf besar/kecil (tambahkan flag `i`):**

    ```
    :%s/kata_lama/kata_baru/gi

    ```
*   **Trik Ganti Path Folder atau URL (Gunakan `#` sebagai pengganti `/`):** Agar tidak pusing menulis `\/` berkali-kali saat mengganti direktori atau URL, ganti pemisah `/` dengan `#`:

    ```
    :%s#/var/www/html#/opt/app/public#g

    ```

### 10. Trik Wajib Edit File Konfigurasi (Komentar Massal & Indentasi)

#### A. Memberi Tanda Komentar (`#`) di Banyak Baris Sekaligus

1. Arahkan kursor ke huruf pertama pada baris awal yang ingin dikomentari.
2. Tekan **`Ctrl + v`** (muncul `-- VISUAL BLOCK --`).
3. Tekan panah **`↓`** (`j`) untuk menyorot ke bawah hingga baris terakhir yang diinginkan.
4. Tekan **`I`** _(Shift + i)_.
5. Ketik **`#`** (atau `#` ).
6. Tekan **`Esc`** dan tunggu 1 detik — semua baris yang diblok otomatis terisi `#`!

#### B. Menghapus Tanda Komentar (`#`) di Banyak Baris Sekaligus

1. Arahkan kursor tepat di atas tanda `#` pada baris pertama.
2. Tekan **`Ctrl + v`**, lalu tekan panah **`↓`** untuk memblok semua tanda `#` ke bawah.
3. Tekan **`x`** atau **`d`** — semua tanda `#` langsung terhapus bersamaan!

#### C. Menggeser Indentasi (Spasi Kiri/Kanan)

* **`>>`** : Menggeser 1 baris ke **kanan** (tambah indentasi).
* **`<<`** : Menggeser 1 baris ke **kiri** (kurangi indentasi).
* Jika ingin menggeser banyak baris sekaligus: blok baris dengan **`V`**, arahkan panah `↓`, lalu tekan **`>`** atau **`<`**.

### 11. Perintah `:set` & Konfigurasi `~/.vimrc` Praktis

#### Perintah Cepat Saat Sedang Membuka File:

* **`:set nu`** : Menampilkan nomor baris di sisi kiri.
* **`:set nonu`** : Menyembunyikan nomor baris (berguna saat ingin blok teks pakai mouse untuk di-copy keluar terminal).
* **`:set paste`** / **`:set nopaste`** : Mengaktifkan/mematikan mode paste aman dari luar terminal.

#### Simpan Pengaturan Permanen di `~/.vimrc`

Buat file `~/.vimrc` agar pengaturan nyaman untuk file YAML, Nginx, dan skrip selalu aktif otomatis:

```
syntax on                 " Aktifkan pewarnaan kode/konfigurasi
set number                " Selalu tampilkan nomor baris
set expandtab             " Ubah tombol Tab menjadi spasi (wajib untuk file YAML!)
set tabstop=2             " Lebar 1 Tab = 2 spasi
set shiftwidth=2          " Lebar geser indentasi (>> / <<) = 2 spasi
set autoindent            " Otomatis mengikuti indentasi baris sebelumnya
set ignorecase            " Pencarian tidak peduli huruf besar/kecil
set smartcase             " Kecuali jika kata pencarian mengandung huruf kapital
set incsearch             " Langsung sorot hasil pencarian saat mengetik
set hlsearch              " Beri warna highlight pada semua hasil pencarian
```
