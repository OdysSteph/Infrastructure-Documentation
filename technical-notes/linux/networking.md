---
description: >-
  Dokumen ini menjelaskan arsitektur jaringan pada sistem operasi keluarga Red
  Hat Enterprise Linux (RHEL, Oracle Linux, Rocky Linux, AlmaLinux), alur lalu
  lintas paket dan port, serta basic commands.
---

# Networking

### 1. Cara Kerja Networking di Red Hat Linux (RHEL 8 / 9)

Pada distribusi berbasis Red Hat modern (RHEL 8 dan RHEL 9 ke atas), sistem jaringan tidak lagi menggunakan skrip jaringan lama (`network-scripts` / `ifcfg`), melainkan dikelola secara terpusat oleh **NetworkManager**.

#### A. Arsitektur & Komponen Utama

1. **Kernel Linux (Network Stack & Netfilter):**
   * Menangani lapisan fisik hingga transport (TCP/IP, routing table di kernel, dan antarmuka jaringan virtual/fisik).
   * **Netfilter / nftables:** Subsistem di dalam kernel yang bertugas menyaring paket (_packet filtering_), melakukan NAT (_Network Address Translation_), dan meneruskan paket.
2. **NetworkManager (Daemon Pengelola):**
   * Layanan utama (`NetworkManager.service`) yang mengatur perangkat keras jaringan (_Network Interface Card_ / NIC), alamat IP statis maupun DHCP, DNS, dan _routing_.
   * **Format Konfigurasi Modern (Keyfile):** Di RHEL 9 / OL 9, profil koneksi disimpan dalam format _INI-style keyfile_ di direktori `/etc/NetworkManager/system-connections/<nama-koneksi>.nmconnection` (dengan _permission_ ketat `600` milik `root`).
3. **Firewalld (Frontend Firewall Dinamis):**
   * Berjalan di atas `nftables` dan membagi lalu lintas jaringan ke dalam **Zones** (misalnya: `public`, `trusted`, `dmz`, `internal`).
   * Memisahkan konfigurasi menjadi **Runtime** (berlaku seketika, hilang saat _reboot_) dan **Permanent** (tersimpan di disk di `/etc/firewalld/`, berlaku setelah `--reload` atau _reboot_).
4. **SELinux (Security-Enhanced Linux):**
   * Lapisan keamanan wajib (_Mandatory Access Control_) di Red Hat. Meskipun port sudah dibuka di `firewalld`, **SELinux akan memblokir layanan** (seperti Nginx, Apache, atau SSH) jika layanan tersebut mencoba berjalan di port non-standar yang tidak memiliki label konteks SELinux yang sesuai.

#### B. Alur Paket Masuk (_Incoming Traffic Flow_)

Saat ada koneksi dari luar menuju port tertentu di server Red Hat (misalnya akses ke port `8080`):

1. Paket diterima oleh **NIC** (misalnya `ens192` atau `eth0`).
2. Paket diperiksa oleh **Kernel Netfilter (`nftables`)** berdasarkan aturan aktif dari **`firewalld`** pada _zone_ tempat NIC tersebut berada.
3. Jika port `8080` **tidak diizinkan** di `firewalld`, paket langsung dibuang (_dropped/rejected_).
4. Jika port `8080` **diizinkan**, paket diteruskan ke proses aplikasi yang sedang _listening_ di port tersebut.
5. **SELinux** memverifikasi apakah proses aplikasi tersebut diizinkan mengikat (_bind_) dan menerima lalu lintas pada port `8080`. Jika lolos, koneksi berhasil terhubung.

### 2. Manajemen Interface & IP Address (`nmcli` & `ip`)

#### A. `nmcli` (_NetworkManager Command-Line Interface_)

Alat utama dan resmi di Red Hat untuk mengelola jaringan secara persisten.

*   **Melihat status perangkat & koneksi:**

    ```
    nmcli device status          # Melihat status fisik/virtual NIC (connected, disconnected, unmanaged)
    nmcli connection show        # Melihat daftar profil koneksi yang tersimpan
    nmcli connection show ens192 # Melihat seluruh detail konfigurasi (IP, Gateway, DNS, MTU) pada koneksi 'ens192'
    ```
*   **Mengatur IP Statis, Gateway, dan DNS:**

    ```
    # Mengatur IP Address dan Subnet Mask (CIDR)
    sudo nmcli connection modify ens192 ipv4.addresses 192.168.1.50/24

    # Mengatur Default Gateway
    sudo nmcli connection modify ens192 ipv4.gateway 192.168.1.1

    # Mengatur DNS Server (pisahkan dengan spasi atau koma jika lebih dari satu)
    sudo nmcli connection modify ens192 ipv4.dns "8.8.8.8 1.1.1.1"

    # Mengubah metode dari DHCP ('auto') menjadi Statis ('manual')
    sudo nmcli connection modify ens192 ipv4.method manual

    # Mengaktifkan ulang koneksi agar perubahan diterapkan
    sudo nmcli connection up ens192
    ```
*   **Mengaktifkan / Menonaktifkan Interface:**

    ```
    sudo nmcli connection up ens192     # Mengaktifkan koneksi
    sudo nmcli connection down ens192   # Menonaktifkan koneksi
    sudo nmcli connection reload        # Memuat ulang file konfigurasi .nmconnection yang diedit manual
    ```

#### B. `ip` (Perintah `iproute2` untuk Inspeksi & Perubahan Sementara)

_Catatan: Perubahan menggunakan perintah `ip` bersifat sementara (hilang saat reboot), sehingga lebih sering digunakan untuk pengecekan dan troubleshooting._

* **Parameter (Flags) Penting pada `ip`:**
  * `-c` (_Color_) : Memberikan warna pada output agar mudah dibaca.
  * `-br` (_Brief_) : Menampilkan ringkasan satu baris per interface (sangat bersih dan cepat dibaca).
  * `-4` / `-6` : Menyaring hanya informasi IPv4 atau IPv6.
  * `-s` (_Statistics_) : Menampilkan statistik paket (TX/RX, _dropped packets_, _errors_).
*   **Contoh Penggunaan:**

    ```
    ip -br -c addr          # Menampilkan daftar interface, status UP/DOWN, dan IP address secara ringkas & berwarna
    ip -s link show ens192  # Melihat MAC address, MTU, dan statistik error/drop paket pada interface ens192
    ip route show           # Menampilkan tabel routing kernel (termasuk default gateway)
    ip neigh show           # Menampilkan tabel ARP (pemetaan IP ke MAC address di jaringan lokal)
    ```

### 3. Memahami Port & Memeriksa Layanan Aktif (`ss` & `lsof`)

#### A. Pembagian Rentang Port TCP/UDP

* **Well-Known Ports (`0 – 1023`):** Port standar sistem yang membutuhkan hak akses `root` untuk menjalankannya (contoh: `22` SSH, `80` HTTP, `443` HTTPS, `53` DNS, `25` SMTP).
* **Registered Ports (`1024 – 49151`):** Digunakan oleh aplikasi spesifik/database (contoh: `3306` MySQL/MariaDB, `5432` PostgreSQL, `6379` Redis, `8080` HTTP Alternatif).
* **Dynamic / Ephemeral Ports (`49152 – 65535`):** Port sementara yang otomatis dialokasikan oleh kernel untuk koneksi keluar (_outbound client connections_).

#### B. `ss` (_Socket Statistics_ — Pengganti `netstat`)

Perintah paling cepat dan modern di Red Hat untuk melihat port yang sedang terbuka (_listening_) maupun koneksi yang sedang berlangsung.

* **Parameter (Flags) Penting pada `ss`:**
  * `-t` (_TCP_) : Menampilkan soket TCP.
  * `-u` (_UDP_) : Menampilkan soket UDP.
  * `-l` (_Listening_) : Hanya menampilkan port yang sedang dalam status `LISTEN` (menunggu koneksi masuk).
  * `-n` (_Numeric_) : Menampilkan nomor port dan IP secara numerik tanpa melakukan _reverse DNS lookup_ (membuat perintah berjalan jauh lebih cepat).
  * `-p` (_Processes_) : Menampilkan nama proses aplikasi dan `PID` yang menggunakan port tersebut (gunakan `sudo` agar semua proses terlihat).
  * `-a` (_All_) : Menampilkan seluruh soket, baik yang `LISTEN` maupun yang sudah terhubung (`ESTABLISHED`).
  * `-s` (_Summary_) : Menampilkan ringkasan statistik jumlah total koneksi TCP/UDP berdasarkan statusnya.
*   **Contoh Kombinasi Populer:**

    ```
    sudo ss -tulpn                 # Wajib dikuasai: Melihat semua port TCP & UDP yang sedang LISTEN beserta nama aplikasinya
    sudo ss -tnp state established # Melihat semua koneksi TCP aktif yang sedang terhubung saat ini
    ss -s                          # Melihat ringkasan total koneksi jaringan di server
    ```

#### C. `lsof` (_List Open Files_)

Di Linux, soket jaringan juga diperlakukan sebagai file. `lsof` berguna untuk melacak proses mana yang mengunci port tertentu.

* `-i` : Menyaring berdasarkan koneksi jaringan.
* `-P` : Menampilkan nomor port asli (bukan nama layanan).
* `-n` : Tidak mengubah IP menjadi hostname.
*   **Contoh:**

    ```
    sudo lsof -i :8080 -P -n   # Mengecek proses apa yang sedang memakai port 8080
    ```

### 4. Manajemen Firewall & Port dengan `firewall-cmd`

Pada Red Hat Linux, layanan `firewalld` mengatur port mana saja yang boleh diakses dari luar.

#### Parameter (Flags) Penting pada `firewall-cmd`

* `--state` : Memeriksa apakah layanan `firewalld` sedang berjalan.
* `--get-active-zones` : Melihat _zone_ yang sedang aktif dan interface jaringan yang terikat di dalamnya.
* `--zone=<nama_zone>` : Menentukan target _zone_ (jika tidak ditulis, otomatis menggunakan _default zone_, biasanya `public`).
* `--permanent` : Menyimpan aturan secara permanen ke disk (tidak langsung aktif sampai `--reload` dijalankan).
* `--reload` : Memuat ulang aturan permanen tanpa memutus koneksi yang sedang berjalan.
* `--list-all` : Menampilkan seluruh konfigurasi lengkap (interface, _services_, _ports_, _rich rules_) pada suatu _zone_.

#### Contoh Pengelolaan Port & Layanan

1.  **Melihat status dan aturan yang aktif saat ini:**

    ```
    sudo firewall-cmd --list-all
    sudo firewall-cmd --get-active-zones
    ```
2.  **Membuka Port Spesifik (TCP/UDP):**

    ```
    # Membuka port 8080/tcp secara permanen dan langsung menerapkannya
    sudo firewall-cmd --permanent --add-port=8080/tcp
    sudo firewall-cmd --reload

    # Membuka rentang port sekaligus (contoh: port 9000 sampai 9010 UDP)
    sudo firewall-cmd --permanent --add-port=9000-9010/udp
    sudo firewall-cmd --reload
    ```
3.  **Membuka Berdasarkan Nama Layanan (**_**Service**_**):**

    ```
    sudo firewall-cmd --permanent --add-service=http
    sudo firewall-cmd --permanent --add-service=https
    sudo firewall-cmd --reload
    ```
4.  **Menutup / Menghapus Port atau Layanan:**

    ```
    sudo firewall-cmd --permanent --remove-port=8080/tcp
    sudo firewall-cmd --permanent --remove-service=http
    sudo firewall-cmd --reload
    ```
5.  **Membatasi Akses Port Hanya untuk IP Tertentu (**_**Rich Rules**_**):** Sangat berguna untuk mengamankan port database atau SSH agar hanya bisa diakses dari IP admin/aplikasi tertentu:

    ```
    sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="192.168.1.100/32" port protocol="tcp" port="5432" accept'
    sudo firewall-cmd --reload
    ```

### 5. Mengatur Port pada SELinux (`semanage port`)

Di Red Hat / Oracle Linux, jika Anda mengubah port default suatu layanan (misalnya mengubah port SSH dari `22` ke `2222`, atau menjalankan Nginx di port `8081`), layanan tersebut akan gagal _start_ dengan pesan `Permission denied` meskipun sudah dibuka di `firewalld`.

1.  **Instal utilitas manajemen SELinux** (jika perintah `semanage` belum tersedia):

    ```
    sudo dnf install -y policycoreutils-python-utils
    ```
2.  **Melihat daftar port yang sudah terdaftar di SELinux:**

    ```
    sudo semanage port -l | grep -E 'ssh|http'
    ```
3.  **Mendaftarkan port kustom ke konteks layanan SELinux:**

    * `-a` (_Add_) : Menambahkan aturan baru.
    * `-t` (_Type_) : Menentukan tipe konteks SELinux (contoh: `ssh_port_t`, `http_port_t`).
    * `-p` (_Protocol_) : Menentukan protokol (`tcp` atau `udp`).

    ```
    # Mengizinkan layanan SSH berjalan di port 2222
    sudo semanage port -a -t ssh_port_t -p tcp 2222

    # Mengizinkan web server (Nginx/Apache) berjalan di port 8081
    sudo semanage port -a -t http_port_t -p tcp 8081
    ```

### 6. Perintah Diagnosa & Troubleshooting Jaringan

*   **`ping` (Uji konektivitas ICMP):**

    * `-c <jumlah>` (_Count_) : Membatasi jumlah paket ping (wajib di Linux agar tidak berjalan terus-menerus).
    * `-I <interface>` : Mengirim ping keluar melalui interface tertentu.

    ```
    ping -c 4 8.8.8.8
    ```
*   **`curl` (Uji koneksi HTTP/HTTPS & port aplikasi):**

    * `-I` (_Head_) : Hanya mengambil _HTTP Response Header_ (cepat untuk mengecek status `200 OK`, `403`, `502`).
    * `-v` (_Verbose_) : Menampilkan seluruh proses _handshake_ TCP, negosiasi TLS/SSL, dan header request/response.
    * `-k` (_Insecure_) : Mengabaikan verifikasi sertifikat SSL (_self-signed certificate_).

    ```
    curl -Iv http://192.168.1.50:8080
    ```
*   **`nc` / `netcat` (Uji keterbukaan port TCP/UDP ke server tujuan):**

    * `-z` (_Zero-I/O_) : Hanya memindai apakah port terbuka tanpa mengirim data.
    * `-v` (_Verbose_) : Menampilkan pesan status koneksi (`Connected` atau `Connection refused`).
    * `-w <detik>` (_Timeout_) : Batas waktu tunggu koneksi.

    ```
    nc -zv -w 3 192.168.1.50 22      # Mengecek apakah port 22 pada IP tujuan terbuka
    ```
*   **`dig` & `nslookup` (Troubleshooting DNS):**

    ```
    dig google.com +short            # Menampilkan IP hasil resolusi DNS secara ringkas
    dig @8.8.8.8 domainanda.com      # Menguji resolusi DNS menggunakan DNS server spesifik (8.8.8.8)
    ```
*   **`traceroute` / `tracepath` (Melacak jalur routing paket):**

    ```
    tracepath -n 8.8.8.8             # Melacak setiap hop router menuju tujuan tanpa reverse DNS (-n)
    ```
*   **`tcpdump` (Menangkap & menganalisis paket jaringan secara langsung):**

    * `-i <interface>` : Menentukan interface yang dipantau (`any` untuk semua interface).
    * `-n` : Tidak mengubah IP dan nomor port menjadi nama.
    * `-v` / `-vv` : Menampilkan detail isi header paket lebih lengkap.

    ```
    sudo tcpdump -ni ens192 port 80 or port 443   # Memantau lalu lintas paket masuk/keluar pada port 80 dan 443
    ```
