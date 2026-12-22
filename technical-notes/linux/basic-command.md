---
description: >-
  Dokumen ini merangkum perintah dasar terminal Linux beserta rincian parameter
  (flags) yang paling sering digunakan di lingkungan produksi maupun
  sehari-hari.
---

# Basic Command

### 1. Navigasi & Manajemen Direktori

#### `pwd` (_Print Working Directory_)

Menampilkan jalur lengkap (_absolute path_) dari direktori kerja saat ini.

* `pwd` : Menampilkan path logis (mengikuti _symbolic link_ jika ada).
* `pwd -P` : Menampilkan path fisik yang sebenarnya (menyelesaikan _symbolic link_ ke direktori aslinya).

#### `ls` (_List Directory Contents_)

Menampilkan daftar isi direktori. Parameter dapat digabungkan (contoh: `ls -lrtha`).

* `-l` (_Long format_) : Menampilkan detail lengkap (izin akses, jumlah link, pemilik, grup, ukuran dalam byte, tanggal modifikasi, dan nama).
* `-a` (_All_) : Menampilkan **semua** file termasuk file tersembunyi (_hidden files_ yang diawali titik `.` seperti `.bashrc`, `.ssh`, `.`, dan `..`).
* `-A` (_Almost all_) : Sama seperti `-a`, tetapi tidak menampilkan direktori `.` (saat ini) dan `..` (induk).
* `-h` (_Human-readable_) : Mengubah tampilan ukuran file dari byte menjadi satuan yang mudah dibaca (`K`, `M`, `G`), biasanya digabung dengan `-l` (`-lh`).
* `-t` (_Time_) : Mengurutkan berdasarkan waktu modifikasi terbaru di posisi paling atas.
* `-r` (_Reverse_) : Membalikkan urutan tampilan (jika digabung `-tr`, file terbaru berada di paling bawah dekat _prompt_ terminal).
* `-R` (_Recursive_) : Menampilkan isi direktori beserta seluruh sub-direktori di dalamnya secara berjenjang.
* `-S` (_Size_) : Mengurutkan berdasarkan ukuran file terbesar ke terkecil.
* `-d` (_Directory_) : Menampilkan informasi direktori itu sendiri, bukan isinya (contoh: `ls -ld ~/.ssh`).
*   **Contoh Kombinasi Populer:**

    ```
    ls -lrtha   # Detail lengkap (-l), urutan terbalik (-r) berdasarkan waktu terbaru (-t), ukuran KB/MB/GB (-h), termasuk file tersembunyi (-a). File terbaru muncul paling bawah!
    ls -lSh     # Mengurutkan file dari ukuran terbesar ke terkecil dengan satuan ukuran yang mudah dibaca.

    ```

#### `cd` (_Change Directory_)

Berpindah antar direktori.

* `cd /path/tujuan` : Berpindah menggunakan _absolute path_.
* `cd folder_anak` : Berpindah menggunakan _relative path_ dari lokasi saat ini.
* `cd ..` : Naik satu tingkat ke direktori induk (_parent directory_).
* `cd ../..` : Naik dua tingkat ke atas.
* `cd ~` atau `cd` : Langsung kembali ke _home directory_ user yang sedang login (`/home/username`).
* `cd -` : Berpindah kembali ke direktori sebelumnya (bolak-balik antara dua lokasi terakhir).

#### `mkdir` (_Make Directory_)

Membuat direktori baru.

* `-p` (_Parents_) : Membuat direktori induk secara otomatis jika belum ada, dan tidak menampilkan error jika direktori sudah ada.
* `-v` (_Verbose_) : Menampilkan pesan konfirmasi untuk setiap direktori yang berhasil dibuat.
* `-m` (_Mode_) : Langsung menentukan _permission_ saat direktori dibuat.
*   **Contoh:**

    ```
    mkdir -pv /opt/app/{config,logs,data}   # Membuat struktur 3 sub-folder sekaligus beserta induknya dan menampilkan log prosesnya
    mkdir -m 700 ~/.ssh                     # Membuat folder dengan permission langsung 700

    ```

#### `rmdir` (_Remove Empty Directory_)

Menghapus direktori yang **benar-benar kosong**.

* `-p` (_Parents_) : Menghapus direktori beserta direktori induknya jika semuanya kosong.
* `-v` (_Verbose_) : Menampilkan informasi direktori yang dihapus.

### 2. Manajemen File & Pencarian Teks

#### `touch`

Membuat file kosong baru atau memperbarui _timestamp_ (waktu akses & modifikasi) pada file yang sudah ada tanpa mengubah isinya.

* `-a` : Hanya memperbarui waktu akses (_access time_).
* `-m` : Hanya memperbarui waktu modifikasi (_modification time_).
* `-c` (_No create_) : Tidak membuat file baru jika file belum ada (hanya update _timestamp_ jika sudah ada).
*   **Contoh:**

    ```
    touch file1.txt file2.txt   # Membuat beberapa file kosong sekaligus

    ```

#### `cp` (_Copy_)

Menyalin file atau direktori.

* `-r` atau `-R` (_Recursive_) : **Wajib digunakan** saat menyalin direktori beserta seluruh isi dan sub-folder di dalamnya.
* `-p` (_Preserve_) : Mempertahankan atribut asli file (_permission_, kepemilikan/ownership, dan _timestamp_).
* `-a` (_Archive_) : Mode arsip (setara dengan `-dR --preserve=all`), sangat ideal untuk _backup_ karena mempertahankan _symbolic link_, _permission_, dan atribut lainnya secara utuh.
* `-i` (_Interactive_) : Meminta konfirmasi (`y/n`) sebelum menimpa (_overwrite_) file yang sudah ada.
* `-u` (_Update_) : Hanya menyalin jika file sumber lebih baru daripada file tujuan, atau jika file tujuan belum ada.
* `-v` (_Verbose_) : Menampilkan daftar file yang sedang disalin.
*   **Contoh:**

    ```
    cp -rp /etc/nginx/ /backup/nginx_bak/   # Menyalin seluruh folder beserta isinya dengan mempertahankan permission & timestamp
    cp -iv config.conf config.conf.bak      # Menyalin file dengan konfirmasi jika file tujuan sudah ada

    ```

#### `mv` (_Move / Rename_)

Memindahkan lokasi atau mengubah nama file/direktori. (Catatan: `mv` tidak memerlukan `-r` untuk memindahkan folder).

* `-i` (_Interactive_) : Meminta konfirmasi sebelum menimpa file tujuan yang namanya sama.
* `-f` (_Force_) : Menimpa file tujuan secara langsung tanpa konfirmasi.
* `-u` (_Update_) : Memindahkan hanya jika file sumber lebih baru dari tujuan.
* `-v` (_Verbose_) : Menampilkan proses pemindahan/pengubahan nama file.
*   **Contoh:**

    ```
    mv -iv laporan_draft.pdf /home/budi/dokumen/laporan_final.pdf

    ```

#### `rm` (_Remove_)

Menghapus file atau direktori secara permanen (tidak masuk ke _Trash/Recycle Bin_).

* `-r` atau `-R` (_Recursive_) : Menghapus direktori beserta seluruh sub-direktori dan file di dalamnya secara rekursif.
* `-f` (_Force_) : Menghapus secara paksa tanpa meminta konfirmasi, serta mengabaikan file yang tidak ditemukan atau file _write-protected_.
* `-i` (_Interactive_) : Meminta konfirmasi untuk **setiap** file sebelum dihapus.
* `-I` : Meminta konfirmasi satu kali saja jika menghapus lebih dari 3 file atau saat menghapus secara rekursif (lebih aman daripada `-f`).
* `-v` (_Verbose_) : Menampilkan nama setiap file/folder yang dihapus.
*   **Contoh:**

    ```
    rm -rf /tmp/cache_lama/   # Menghapus paksa folder beserta seluruh isinya tanpa konfirmasi (gunakan dengan sangat hati-hati!)
    rm -iv *.log              # Menghapus semua file .log dengan konfirmasi satu per satu

    ```

#### `cat`, `less`, `head`, `tail` (Membaca Isi File)

* **`cat` (**_**Concatenate**_**):**
  * `cat -n file.txt` : Menampilkan isi file disertai nomor baris.
  * `cat file1.txt file2.txt > gabungan.txt` : Menggabungkan dua file menjadi satu file baru.
* **`less`:** Membaca file besar per layar tanpa memuat seluruh file ke RAM (Navigasi: `Space` = halaman berikutnya, `b` = halaman sebelumnya, `/kata` = cari teks, `q` = keluar).
* **`head`:**
  * `head -n 20 file.log` : Menampilkan 20 baris pertama dari atas file (default tanpa `-n` adalah 10 baris).
* **`tail`:**
  * `tail -n 50 file.log` : Menampilkan 50 baris terakhir dari bawah file.
  * `tail -f /var/log/secure` : _Follow_ — terus memantau dan menampilkan baris baru yang masuk ke file log secara _real-time_ (tekan `Ctrl+C` untuk berhenti).
  * `tail -F /var/log/nginx/access.log` : Sama seperti `-f`, tetapi tetap mengikuti file meskipun file log di-_rotate_ (dibuat ulang oleh sistem).

#### `grep` (_Global Regular Expression Print_)

Mencari pola teks di dalam file atau output perintah lain.

* `-i` (_Ignore case_) : Mengabaikan huruf besar/kecil (`Error`, `ERROR`, dan `error` dianggap sama).
* `-r` atau `-R` (_Recursive_) : Mencari teks ke seluruh file di dalam direktori dan sub-direktorinya.
* `-n` (_Line number_) : Menampilkan nomor baris tempat teks ditemukan.
* `-v` (_Invert match_) : Menampilkan baris yang **tidak** mengandung kata kunci (berguna untuk menyaring baris komentar `#` pada file konfigurasi).
* `-w` (_Word match_) : Mencocokkan kata secara utuh (mencari `log` tidak akan memunculkan `login`).
* `-c` (_Count_) : Hanya menampilkan jumlah baris yang cocok, bukan isi barisnya.
* `-E` (_Extended regex_) : Mengaktifkan pencarian beberapa pola sekaligus menggunakan operator regex seperti `|`.
*   **Contoh Kombinasi Populer:**

    ```
    grep -rnwi '/etc/nginx/' -e 'server_name'   # Cari kata utuh 'server_name' (case-insensitive) beserta nomor barisnya di seluruh folder /etc/nginx/
    grep -vE '^#|^$' /etc/ssh/sshd_config       # Menampilkan konfigurasi aktif saja (membuang baris komentar '#' dan baris kosong)

    ```

#### `find` (Mencari File & Direktori)

Mencari file/folder berdasarkan nama, ukuran, tipe, waktu modifikasi, atau _permission_.

* `-name` : Mencari berdasarkan nama file (_case-sensitive_).
* `-iname` : Mencari berdasarkan nama file (_case-insensitive_).
* `-type` : Menyaring tipe (`f` = file biasa, `d` = direktori, `l` = _symbolic link_).
* `-size` : Mencari berdasarkan ukuran (`+100M` = lebih dari 100 MB, `-10k` = kurang dari 10 KB).
* `-mtime` : Mencari berdasarkan waktu modifikasi dalam hari (`-7` = diubah dalam 7 hari terakhir, `+30` = lebih dari 30 hari lalu).
* `-exec` : Menjalankan perintah langsung pada hasil pencarian.
*   **Contoh:**

    ```
    find /var/log -type f -name "*.log" -size +50M   # Mencari file .log berukuran di atas 50MB di /var/log
    find /tmp -type f -mtime +7 -delete              # Menghapus file di /tmp yang berusia lebih dari 7 hari

    ```

### 3. Konsep Dasar File Permission di Linux

Saat menjalankan perintah `ls -l`, output yang muncul memiliki struktur seperti ini:

```
-rwxr-xr-- 1 budi developer 4096 Nov 29 20:00 script.sh

```

Rincian setiap bagian:

1. **Karakter ke-1 (`-`) — Tipe Objek:**
   * `-` : File reguler/biasa.
   * `d` : Direktori (_directory_).
   * `l` : _Symbolic link_ (_shortcut_).
2. **Karakter ke-2 s/d 4 (`rwx`) — Owner / User (`u`):** Hak akses untuk pemilik file (`budi`).
3. **Karakter ke-5 s/d 7 (`r-x`) — Group (`g`):** Hak akses untuk anggota grup pemilik (`developer`).
4. **Karakter ke-8 s/d 10 (`r--`) — Others (`o`):** Hak akses untuk semua pengguna lain di sistem.

#### Arti Kode Permission & Nilai Oktalnya (Angka)

| **Simbol** | **Arti**             | **Nilai Oktal** | **Pengaruh pada File**                         | **Pengaruh pada Direktori**                                           |
| ---------- | -------------------- | --------------- | ---------------------------------------------- | --------------------------------------------------------------------- |
| **`r`**    | _Read_ (Baca)        | **4**           | Membaca atau menyalin isi file.                | Melihat daftar nama file di dalam folder (`ls`).                      |
| **`w`**    | _Write_ (Tulis)      | **2**           | Mengedit, menimpa, atau mengosongkan isi file. | Membuat, mengubah nama, atau menghapus file di dalam folder.          |
| **`x`**    | _Execute_ (Eksekusi) | **1**           | Menjalankan file sebagai program/script.       | Masuk ke dalam folder (`cd`) dan mengakses metadata file di dalamnya. |
| **`-`**    | Tidak ada akses      | **0**           | Akses ditolak.                                 | Akses ditolak.                                                        |

> **Rumus Oktal:** Jumlahkan nilai angka pada masing-masing kelompok (`User`, `Group`, `Others`). Contoh: `rwx` ($4+2+1=7$), `r-x` ($4+0+1=5$), `r--` ($4+0+0=4$) $\rightarrow$ **`754`**.

### 4. Mengubah Hak Akses dengan `chmod`

Perintah `chmod` (_Change Mode_) digunakan untuk mengatur _permission_ file dan direktori.

#### Parameter (Flags) Penting pada `chmod`

* `-R` (_Recursive_) : Mengubah _permission_ direktori beserta seluruh file dan sub-direktori di dalamnya secara berjenjang.
* `-v` (_Verbose_) : Menampilkan rincian perubahan _permission_ untuk setiap file yang diproses.
* `-c` (_Changes_) : Sama seperti `-v`, tetapi hanya menampilkan output jika benar-benar terjadi perubahan izin.
* `--reference=FILE_ACUAN` : Menyalin pengaturan _permission_ dari file acuan ke file target.

#### A. Metode Oktal (Angka)

Format: `chmod [opsi] [angka_3_atau_4_digit] [target]`

*   **`755` (`rwxr-xr-x`)** — Standar untuk direktori publik dan _executable script_:

    ```
    chmod 755 deploy.sh

    ```
*   **`644` (`rw-r--r--`)** — Standar untuk file teks, konfigurasi, dan halaman web:

    ```
    chmod 644 /var/www/html/index.html

    ```
*   **`700` (`rwx------`)** — Direktori privat (hanya pemilik yang bisa mengakses, wajib untuk `~/.ssh`):

    ```
    chmod 700 ~/.ssh

    ```
*   **`600` (`rw-------`)** — File rahasia/sensitif (wajib untuk _private key_ SSH dan `authorized_keys`):

    ```
    chmod 600 ~/.ssh/authorized_keys

    ```
*   **Mengubah seluruh folder web secara rekursif (`-R`) dengan log perubahan (`-c`):**

    ```
    chmod -Rc 755 /var/www/aplikasi/

    ```

#### B. Metode Simbolik (Huruf)

Format: `chmod [opsi] [siapa][operator][izin] [target]`

* **Siapa:** `u` (_user/owner_), `g` (_group_), `o` (_others_), `a` (_all_ / semua).
* **Operator:** `+` (tambah izin), `-` (cabut izin), `=` (tetapkan persis).
*   **Contoh:**

    ```
    chmod u+x script.sh          # Menambahkan izin eksekusi khusus untuk pemilik (owner) saja
    chmod go-rwx rahasia.txt     # Mencabut seluruh akses (r, w, x) dari group dan others
    chmod u=rwx,g=rx,o= folder/  # Menetapkan izin spesifik sekaligus dalam satu perintah

    ```

#### C. Special Permissions (Digit ke-4 di Depan Oktal)

Selain 3 digit standar, Linux memiliki 3 izin khusus (SUID, SGID, Sticky Bit):

* **SUID (`4xxx` / `u+s`):** File dieksekusi dengan hak akses pemilik file (contoh: `/usr/bin/passwd`).
*   **SGID (`2xxx` / `g+s`):** Jika dipasang pada direktori, setiap file baru yang dibuat di dalamnya otomatis mewarisi _group_ dari direktori induknya (sangat berguna untuk folder kolaborasi tim).

    ```
    chmod 2775 /srv/project_tim/

    ```
*   **Sticky Bit (`1xxx` / `+t`):** Jika dipasang pada direktori bersama (seperti `/tmp`), pengguna hanya bisa menghapus file miliknya sendiri dan tidak bisa menghapus file milik pengguna lain meskipun memiliki izin tulis (`w`) pada direktori tersebut.

    ```
    chmod 1777 /srv/shared_tmp/

    ```

### 5. Mengubah Kepemilikan dengan `chown`

Perintah `chown` (_Change Owner_) digunakan untuk mengubah pemilik (_user_) dan/atau grup (_group_) dari sebuah file atau direktori.

#### Parameter (Flags) Penting pada `chown`

* `-R` (_Recursive_) : Mengubah kepemilikan direktori beserta seluruh file dan sub-direktori di dalamnya.
* `-v` (_Verbose_) : Menampilkan setiap file/folder yang diproses.
* `-c` (_Changes_) : Hanya menampilkan informasi untuk file yang kepemilikannya benar-benar berubah.
* `-h` (_No-dereference_) : Mengubah kepemilikan _symbolic link_-nya itu sendiri, bukan file asli yang dituju oleh _link_ tersebut.
* `--from=USER_LAMA:GRUP_LAMA` : Hanya mengubah kepemilikan jika pemilik/grup saat ini sesuai dengan kondisi yang ditentukan (sangat aman untuk operasi massal).
* `--reference=FILE_ACUAN` : Menyamakan pemilik dan grup sesuai dengan file acuan.

#### Contoh Penggunaan `chown`

*   **Mengubah user pemilik saja:**

    ```
    sudo chown budi catatan.txt

    ```
*   **Mengubah user pemilik sekaligus grup secara rekursif (`-R`) dan menampilkan perubahannya (`-c`):**

    ```
    sudo chown -Rc nginx:nginx /var/www/html/

    ```
*   **Mengubah grup saja (diawali titik dua `:`):**

    ```
    sudo chown -R :developer /opt/source_code/

    ```
*   **Mengubah kepemilikan hanya pada file yang sebelumnya dimiliki user tertentu (`--from`):**

    ```
    sudo chown -R --from=user_lama:grup_lama user_baru:grup_baru /data/

    ```

### 6. Perintah Pemantauan Sistem, Arsip, & Jaringan Dasar

#### Manajemen Arsip & Kompresi (`tar`)

* `-c` (_Create_) : Membuat file arsip baru.
* `-x` (_Extract_) : Mengekstrak isi file arsip.
* `-z` (_Gzip_) : Menggunakan kompresi `.gz` (`.tar.gz` atau `.tgz`).
* `-v` (_Verbose_) : Menampilkan daftar file yang sedang diproses.
* `-f` (_File_) : Menentukan nama file arsip (harus diletakkan di urutan terakhir sebelum nama file).
* `-C` (_Directory_) : Menentukan direktori tujuan ekstraksi.
*   **Contoh:**

    ```
    tar -czvf backup_web.tar.gz /var/www/html/     # Membuat arsip terkompresi (.tar.gz)
    tar -xzvf backup_web.tar.gz -C /tmp/restore/  # Mengekstrak arsip ke folder tertentu

    ```

#### Pemantauan Resource & Proses

* **`df -hT`** : Menampilkan penggunaan ruang disk; `-h` (_human-readable_) dan `-T` (_filesystem type_ seperti `xfs`, `ext4`).
* **`du -sh *`** : Menghitung total ukuran masing-masing file dan folder di direktori saat ini (`-s` = _summary_, `-h` = _human-readable_).
* **`free -h`** : Menampilkan kapasitas RAM dan Swap yang terpakai maupun tersedia.
* **`ps aux`** : Menampilkan seluruh proses yang sedang berjalan beserta user pemilik, penggunaan CPU (`%CPU`), memori (`%MEM`), dan ID proses (`PID`).
* **`kill -9 [PID]`** : Menghentikan proses secara paksa (_SIGKILL_) berdasarkan nomor `PID`-nya.
* **`systemctl`** : Mengelola layanan (_service_) sistem (contoh: `sudo systemctl restart sshd`, `sudo systemctl status firewalld`).
