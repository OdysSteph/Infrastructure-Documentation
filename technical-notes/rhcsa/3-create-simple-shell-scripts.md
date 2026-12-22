# #3 Create simple shell scripts

## Create Simple Shell Scripts (RHCSA)

> **Prinsip Utama Ujian RHCSA:** Setiap skrip wajib diawali shebang `#!/bin/bash`, diberi izin eksekusi (`chmod +x <script.sh>`), dan sebaiknya dicek syntax-nya dengan `bash -n <script.sh>` sebelum dijalankan.

### A. Conditionally Execute Code (`if`, `test`, `[]`, `[[]]`)

#### Penjelasan

Percabangan (`if-elif-else`) menentukan alur eksekusi skrip berdasarkan **exit status** suatu perintah atau kondisi (`0` = **True / Sukses**, selain `0` = **False / Gagal**).

Di Bash, pengujian kondisi bisa ditulis dengan `test`, kurung siku tunggal `[ ... ]` (standar POSIX), atau kurung siku ganda `[[ ... ]]` (lebih aman di Bash karena mendukung regex & tidak mudah error jika variabel kosong).

| **Kategori** | **Operator Penting**                     | **Arti**                                                   |
| ------------ | ---------------------------------------- | ---------------------------------------------------------- |
| **File**     | `-e`, `-f`, `-d`, `-r`, `-w`, `-x`       | Ada, file biasa, direktori, readable, writable, executable |
| **String**   | `==` (atau `=`), `!=`, `-z`, `-n`        | Sama, tidak sama, string kosong, string tidak kosong       |
| **Angka**    | `-eq`, `-ne`, `-gt`, `-ge`, `-lt`, `-le` | `=`, `!=`, `>`, `>=`, `<`, `<=`                            |
| **Logika**   | `&&` (AND), `\|\|` (OR), `!` (NOT)       | Gabungan kondisi                                           |

#### Syntax

```
#!/bin/bash

# 1. Struktur if - elif - else
if [[ <kondisi_1> ]]; then
    <perintah_1>
elif [[ <kondisi_2> ]]; then
    <perintah_2>
else
    <perintah_default>
fi

# 2. Short-circuit (pengganti if sederhana satu baris)
<perintah_A> && <perintah_B>    # Jalankan B hanya jika A sukses (exit 0)
<perintah_A> || <perintah_B>    # Jalankan B hanya jika A gagal (exit != 0)

```

#### Contoh

Skrip untuk mengecek apakah sebuah direktori `/backup` sudah ada; jika belum, buat otomatis:

```
#!/bin/bash

TARGET="/backup"

if [[ -d "$TARGET" ]]; then
    echo "Direktori $TARGET sudah ada."
else
    echo "Membuat direktori $TARGET..."
    mkdir -p "$TARGET"
fi

```

#### Practice

1. Buat skrip `/tmp/cek_user.sh` yang memeriksa apakah user yang menjalankan skrip adalah `root` (`[[ $EUID -eq 0 ]]` atau `[[ "$USER" == "root" ]]`).
2. Jika ya, cetak `"Anda adalah root"`; jika bukan, cetak `"Akses ditolak"` dan keluar dengan `exit 1`.
3. Beri izin eksekusi (`chmod +x /tmp/cek_user.sh`) dan uji sebagai `root` maupun user biasa.

#### Common Mistakes

* **Lupa spasi di dalam `[ ... ]` atau `[[ ... ]]`:** Menulis `if [$a -eq 1]` akan langsung syntax error. Wajib ada spasi setelah `[` dan sebelum `]`: `if [ "$a" -eq 1 ]`.
* **Pakai `>` atau `<` untuk membandingkan angka di `[ ... ]`:** Di dalam `[ ... ]`, `>` dianggap _output redirection_! Untuk angka, selalu gunakan `-gt`, `-lt`, `-eq`.
* **Lupa `fi` di akhir blok `if`:** Setiap `if` wajib ditutup dengan `fi`.

### B. Use Looping Constructs (`for`, `while`) to Process Files & Command Line Input

#### Penjelasan

Looping digunakan untuk mengulang perintah pada daftar item (daftar nama user, argumen, rentang angka, atau baris demi baris dari sebuah file).

* **`for`:** Paling sering dipakai di RHCSA untuk memproses daftar item, hasil perintah, atau _brace expansion_ (`{1..5}`).
* **`while read`:** Cara paling aman untuk membaca **isi file baris demi baris** (terutama jika baris mengandung spasi).

#### Syntax

```
# 1. For loop pada daftar item / brace expansion
for <var> in item1 item2 item3; do
    echo "$var"
done

for i in {1..5}; do
    echo "Iterasi ke-$i"
done

# 2. For loop pada file di direktori (globbing)
for file in /etc/*.conf; do
    echo "Memproses $file"
done

# 3. While loop untuk membaca isi file baris demi baris
while IFS= read -r baris; do
    echo "Baris: $baris"
done < /path/ke/file.txt

```

#### Contoh

Skrip untuk membuat beberapa user sekaligus dari daftar nama di file `users.txt`, hanya jika user tersebut belum ada:

```
#!/bin/bash

FILE_USERS="/tmp/users.txt"

while IFS= read -r user; do
    if id "$user" &>/dev/null; then
        echo "User $user sudah ada, dilewati."
    else
        useradd "$user"
        echo "User $user berhasil dibuat."
    fi
done < "$FILE_USERS"

```

#### Practice

1. Buat file `/tmp/daftar.txt` berisi 3 nama file: `alpha.txt`, `beta.txt`, `gamma.txt` (satu nama per baris).
2. Buat skrip yang membaca `/tmp/daftar.txt` menggunakan `while IFS= read -r` dan membuat setiap file tersebut di dalam `/tmp/hasil/`.
3. Buat loop kedua dengan `for i in {1..5}` untuk mencetak `"Server node-$i siap"`.

#### Common Mistakes

* **Pakai `for line in $(cat file.txt)` untuk file yang mengandung spasi:** `for` memecah teks berdasarkan spasi, bukan baris baru. Gunakan `while IFS= read -r line; do ... done < file.txt`.
* **Lupa `do` atau `done`:** Struktur loop di Bash selalu `for/while ...; do ... done`.

### C. Process Script Inputs (`$1`, `$2`, `$@`, `$#`, etc.)

#### Penjelasan

Skrip yang fleksibel menerima input langsung dari argumen baris perintah (_positional parameters_) saat dieksekusi, misalnya `./deploy.sh web01 8080`.

| **Variabel**    | **Fungsi**                                                         |
| --------------- | ------------------------------------------------------------------ |
| `$0`            | Nama skrip itu sendiri                                             |
| `$1`, `$2`, ... | Argumen ke-1, ke-2, dst. (untuk ke-10 ke atas pakai `${10}`)       |
| `$#`            | **Jumlah total** argumen yang diberikan                            |
| `$@`            | **Semua argumen** sebagai elemen terpisah (wajib dibungkus `"$@"`) |
| `$?`            | Exit status dari perintah terakhir yang dijalankan (`0` = sukses)  |

#### Syntax

```
#!/bin/bash

# Validasi jumlah argumen
if [[ $# -lt 1 ]]; then
    echo "Usage: $0 <arg1> [arg2...]"
    exit 1
fi

# Akses argumen satuan
echo "Argumen pertama: $1"
echo "Total argumen: $#"

# Loop semua argumen yang masuk
for arg in "$@"; do
    echo "Memproses argumen: $arg"
done

```

#### Contoh

Skrip `cek_service.sh` yang menerima satu atau lebih nama service sebagai argumen, lalu menampilkan status aktifnya:

```
#!/bin/bash

if [[ $# -eq 0 ]]; then
    echo "Error: Masukkan minimal satu nama service."
    echo "Contoh: $0 sshd firewalld"
    exit 1
fi

for svc in "$@"; do
    if systemctl is-active --quiet "$svc"; then
        echo "[OK] Service $svc sedang berjalan."
    else
        echo "[FAIL] Service $svc TIDAK berjalan."
    fi
done

```

#### Practice

1. Buat skrip `/usr/local/bin/sapa.sh` yang menerima 2 argumen: nama (`$1`) dan peran (`$2`).
2. Jika jumlah argumen tidak sama dengan 2 (`[[ $# -ne 2 ]]`), tampilkan pesan penggunaan dan keluar dengan `exit 1`.
3. Jika benar, cetak `"Halo $1, kamu login sebagai $2."`.
4. Jalankan dengan `./sapa.sh Budi SysAdmin` dan uji juga tanpa argumen.

#### Common Mistakes

* **Lupa tanda kutip pada `"$@"`:** Menulis `for arg in $@` tanpa kutip akan memecah argumen yang mengandung spasi menjadi beberapa kata terpisah.
* **Tidak memvalidasi `$#`:** Jika skrip butuh `$1` tapi user lupa memberikannya, perintah di dalam skrip bisa berjalan dengan variabel kosong (berbahaya jika dipakai bersama `rm -rf "$1"`!).

### D. Processing Output of Shell Commands Within a Script

#### Penjelasan

Dalam skrip, kamu sering perlu menangkap hasil (stdout) dari suatu perintah Linux ke dalam variabel untuk diolah lebih lanjut. Cara standar di Bash modern adalah **Command Substitution** menggunakan `$(...)`.

Output perintah tersebut juga bisa langsung disaring menggunakan _pipe_ (`|`) bersama utilitas pemroses teks seperti `grep`, `cut`, `awk`, `sed`, atau `wc`.

#### Syntax

```
# 1. Simpan output perintah ke variabel
HASIL=$(perintah --opsi)

# 2. Gabungkan dengan pipe untuk mengekstrak data spesifik
IP_ADDR=$(ip -br addr show ens160 | awk '{print $3}')
JUMLAH_USER=$(grep -c '/bin/bash$' /etc/passwd)

# 3. Cek keberhasilan perintah langsung di dalam if (tanpa perlu variabel)
if grep -q "^$USER:" /etc/passwd; then
    echo "User ditemukan"
fi

# 4. Cek exit code secara manual dengan $?
ping -c 1 192.168.10.1 &>/dev/null
if [[ $? -eq 0 ]]; then
    echo "Host reachable"
fi

```

#### Contoh

Skrip laporan sistem singkat yang mengambil hostname, tanggal, penggunaan disk root (`/`), dan mengecek apakah `firewalld` aktif:

```
#!/bin/bash

HOST=$(hostname -s)
TANGGAL=$(date +%F)
DISK_USE=$(df -h / | awk 'NR==2 {print $5}')

echo "=== Laporan Sistem ($TANGGAL) ==="
echo "Hostname   : $HOST"
echo "Disk / Use : $DISK_USE"

if systemctl is-active --quiet firewalld; then
    echo "Firewalld  : ACTIVE"
else
    echo "Firewalld  : INACTIVE"
fi

```

#### Practice

1. Buat skrip `/tmp/info_sistem.sh` yang menyimpan output `uname -r` (versi kernel) dan `nproc` (jumlah CPU) ke dalam variabel menggunakan `$(...)`.
2. Hitung jumlah file `.conf` di `/etc` menggunakan `$(ls /etc/*.conf 2>/dev/null | wc -l)` dan tampilkan hasilnya.
3. Tambahkan pengecekan dengan `ping -c 1 127.0.0.1 &>/dev/null` dan cetak `"Localhost OK"` jika exit status-nya `0`.

#### Common Mistakes

* **Ada spasi di sekitar tanda `=` saat membuat variabel:** Menulis `HOST = $(hostname)` akan error karena Bash mengira `HOST` adalah perintah. Harus rapat: `HOST=$(hostname)`.
* **Menggunakan backtick `` `...` `` alih-alih `$(...)`:** Backtick sudah usang, sulit dibaca, dan tidak mudah di-_nesting_. Selalu gunakan `$(...)`.
* **Mengecek `$?` terlalu lambat:** `$?` selalu menyimpan exit status dari **perintah tepat sebelumnya**. Jika kamu menaruh `echo` sebelum mengecek `$?`, maka `$?` akan berisi status dari `echo` (yang selalu `0`), bukan perintah yang ingin dicek.
