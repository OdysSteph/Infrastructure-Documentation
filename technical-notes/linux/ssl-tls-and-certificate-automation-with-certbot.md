# SSL/TLS & Certificate Automation With Certbot

**Sistem Operasi Target:** Red Hat Enterprise Linux (RHEL 8/9), Rocky Linux, AlmaLinux

**Tools:** Certbot, Let's Encrypt, Nginx / Apache (`httpd`), `firewalld`

### 1. Pengenalan SSL/TLS

#### Apa Itu SSL/TLS?

**SSL (Secure Sockets Layer)** adalah protokol keamanan jaringan yang berfungsi untuk mengenkripsi komunikasi data antara klien (browser/aplikasi) dan server. Secara teknis, versi SSL lama sudah usang (_deprecated_) dan telah digantikan oleh penerusnya yaitu **TLS (Transport Layer Security)**—saat ini standar industri menggunakan **TLS 1.2** dan **TLS 1.3**. Meskipun demikian, istilah "Sertifikat SSL" tetap digunakan secara luas.

Penerapan sertifikat SSL/TLS mengubah protokol komunikasi web dari **HTTP** (teks biasa/tidak terenkripsi) menjadi **HTTPS** (terenkripsi).

#### Tiga Pilar Utama Keamanan SSL/TLS

1. **Encryption (Enkripsi):** Mengacak data yang dikirimkan melalui jaringan sehingga tidak dapat dibaca oleh pihak ketiga yang menyadap lalu lintas jaringan (_Man-in-the-Middle / Eavesdropping_).
2. **Authentication (Autentikasi):** Memastikan klien terhubung ke server pemilik domain yang sah dan terverifikasi, mencegah serangan pemalsuan identitas server (_spoofing_).
3. **Integrity (Integritas):** Menjamin data yang dikirimkan tidak dimodifikasi, disisipi kode berbahaya, atau dirusak selama proses transmisi.

### 2. Basic Knowledge & Konsep Dasar

Sebelum melakukan instalasi dan konfigurasi, pahami beberapa konsep fundamental berikut:

* **Asymmetric & Symmetric Cryptography:**
  * _Asymmetric Cryptography (Kriptografi Asimetris):_ Menggunakan sepasang kunci—**Public Key** (dibagikan ke publik di dalam sertifikat untuk mengenkripsi data awal) dan **Private Key** (disimpan rahasia di dalam server untuk mendekripsi data). Digunakan saat proses awal pembentukan koneksi (_handshake_).
  * _Symmetric Cryptography (Kriptografi Simetris):_ Menggunakan satu kunci rahasia bersama (_Session Key_) untuk mengenkripsi dan mendekripsi pertukaran data utama karena prosesnya jauh lebih cepat dan ringan bagi CPU.
* **Certificate Authority (CA):** Organisasi/pihak ketiga tepercaya yang memverifikasi identitas pemohon dan menandatangani sertifikat digital secara kriptografis (contoh: DigiCert, Sectigo, dan **Let's Encrypt**).
* **Let's Encrypt & Certbot:**
  * **Let's Encrypt** adalah CA gratis, otomatis, dan terbuka yang menerbitkan sertifikat jenis _Domain Validation (DV)_ dengan masa berlaku **90 hari**.
  * **Certbot** adalah perangkat lunak klien (_ACME client_) yang berjalan di server untuk berkomunikasi dengan Let's Encrypt secara otomatis guna meminta, memasang, dan memperbarui sertifikat.
* **ACME Protocol (Automated Certificate Management Environment):** Protokol komunikasi standar antara Certbot dan server CA untuk mengotomatiskan proses verifikasi kepemilikan domain tanpa campur tangan manusia.
* **Metode Tantangan Validasi (ACME Challenges):**
  * **HTTP-01 Challenge:** Certbot meletakkan file token sementara di direktori web server (`http://<domain>/.well-known/acme-challenge/<token>`). Server Let's Encrypt kemudian mengakses URL tersebut melalui **port 80** untuk memverifikasi kepemilikan.
  * **DNS-01 Challenge:** Certbot meminta pembuatan record DNS berjenis **TXT** (`_acme-challenge.<domain>`) dengan nilai token tertentu. Metode ini wajib digunakan jika ingin membuat sertifikat **Wildcard** (misal: `*.domain.com`).

### 3. Cara Kerja SSL/TLS (TLS Handshake)

Ketika pengguna mengakses `https://domain.com`, browser dan server menjalankan proses negosiasi bernama **TLS Handshake** dalam hitungan milidetik sebelum konten halaman web dikirimkan:

```
Client (Browser)                                        Server (Nginx/Apache)
      |                                                           |
      | --- 1. ClientHello (Versi TLS, Cipher Suites, Random) --> |
      |                                                           |
      | <-- 2. ServerHello (Cipher terpilih, Random, Cert) ------ |
      |                                                           |
  [3. Validasi Sertifikat & Chain of Trust ke Root CA]            |
      |                                                           |
      | --- 4. Key Exchange (Pertukaran Parameter Kunci) -------> |
      |                                                           |
  [Kedua pihak menghitung Session Key secara independen]          |
      |                                                           |
      | === 5. Komunikasi HTTP Terenkripsi (Session Key) ======== |

```

1. **ClientHello:** Browser mengirim pesan pembuka berisi versi TLS yang didukung, daftar algoritma enkripsi (_cipher suites_), dan string acak (_client random_).
2. **ServerHello & Certificate:** Server membalas dengan versi TLS dan _cipher suite_ terkuat yang disepakati, string acak (_server random_), serta melampirkan file **Sertifikat SSL** (berisi Public Key server).
3. **Validasi Sertifikat:** Browser memeriksa apakah sertifikat belum kedaluwarsa, nama domain cocok, dan tanda tangan digital sertifikat bermuara pada _Root CA_ tepercaya yang tersimpan di sistem operasi/browser.
4. **Key Exchange:** Klien dan server bertukar parameter kriptografi (umumnya menggunakan algoritma _ECDHE - Elliptic Curve Diffie-Hellman Ephemeral_) untuk menghasilkan **Session Key** yang identik tanpa pernah mengirimkan kunci tersebut secara langsung di jaringan.
5. **Encrypted Session:** Kedua belah pihak beralih menggunakan enkripsi simetris dengan _Session Key_ tersebut untuk mengamankan seluruh transmisi data HTTP.

### 4. Prasyarat Teknis (Prerequisites)

Pastikan seluruh syarat berikut sudah terpenuhi sebelum memulai:

1. **Sistem Operasi:** Server berbasis Red Hat (RHEL 8, RHEL 9, Rocky Linux, atau AlmaLinux) dengan akses `root` atau akun dengan hak akses `sudo`.
2. **Nama Domain & DNS:** Domain aktif dengan **DNS A Record** (IPv4) dan/atau **AAAA Record** (IPv6) yang sudah diarahkan (_pointing_) ke alamat IP publik server dan sudah terpropagasi.
3. **Web Server Terpasang:** Nginx atau Apache (`httpd`) sudah terinstal, berjalan (`active`), dan sudah memiliki konfigurasi dasar (_Server Block_ atau _Virtual Host_) di port `80`.
4. **Akses Jaringan & Firewall:** Port TCP `80` (HTTP) dan `443` (HTTPS) terbuka dari internet (baik di level `firewalld` OS maupun _Security Group_ penyedia Cloud/VPS).

### 5. Cara Install Certbot di Red Hat (RHEL)

Paket Certbot tidak tersedia di repositori bawaan Red Hat, sehingga repositori **EPEL (Extra Packages for Enterprise Linux)** perlu diaktifkan terlebih dahulu.

#### Langkah 1: Aktifkan Repositori EPEL

*   **Untuk RHEL 9:**

    ```
    sudo subscription-manager repos --enable codeready-builder-for-rhel-9-$(arch)-rpms
    sudo dnf install -y https://dl.fedoraproject.org/pub/epel/epel-release-latest-9.noarch.rpm

    ```
*   **Untuk RHEL 8:**

    ```
    sudo subscription-manager repos --enable codeready-builder-for-rhel-8-$(arch)-rpms
    sudo dnf install -y https://dl.fedoraproject.org/pub/epel/epel-release-latest-8.noarch.rpm

    ```
*   **Untuk Turunan RHEL (Rocky Linux / AlmaLinux 8 & 9):**

    ```
    sudo dnf install -y epel-release

    ```

#### Langkah 2: Install Certbot dan Plugin Web Server

Pilih perintah instalasi sesuai web server yang digunakan:

*   **Opsi 1: Untuk Nginx**

    ```
    sudo dnf install -y certbot python3-certbot-nginx

    ```
*   **Opsi 2: Untuk Apache (`httpd`)**

    ```
    sudo dnf install -y certbot python3-certbot-apache mod_ssl

    ```

Verifikasi bahwa Certbot telah terpasang dengan baik:

```
certbot --version

```

#### Langkah 3: Konfigurasi Firewall (`firewalld`)

Buka layanan HTTP (port 80) dan HTTPS (port 443) pada firewall bawaan RHEL:

```
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --reload

```

Verifikasi aturan firewall:

```
sudo firewall-cmd --list-all

```

### 6. Cara Membuat & Memasang Sertifikat SSL

#### Metode A: Mode Otomatis dengan Plugin Web Server (Direkomendasikan)

Certbot akan memvalidasi domain, mengunduh sertifikat, memodifikasi file konfigurasi web server secara otomatis, serta menambahkan aturan _redirect_ dari HTTP ke HTTPS.

*   **Jika menggunakan Nginx:**

    ```
    sudo certbot --nginx -d domainanda.com -d www.domainanda.com

    ```
*   **Jika menggunakan Apache (`httpd`):**

    ```
    sudo certbot --apache -d domainanda.com -d www.domainanda.com

    ```

Saat pertama kali dijalankan, ikuti prompt interaktif:

1. Masukkan alamat email aktif (untuk peringatan masa berlaku sertifikat dan pemberitahuan keamanan).
2. Ketik `Y` untuk menyetujui _Terms of Service_ Let's Encrypt.
3. Pilih apakah ingin membagikan email ke EFF (`Y` atau `N`).

#### Metode B: Mode Standalone (`certonly`)

Gunakan metode ini jika Anda hanya ingin mengambil file sertifikatnya saja tanpa mengubah konfigurasi web server, atau jika menggunakan _reverse proxy_ khusus. _(Catatan: Port 80 tidak boleh sedang digunakan oleh layanan apa pun saat perintah ini dijalankan)_.

```
sudo systemctl stop nginx   # Hentikan web server sementara jika berjalan
sudo certbot certonly --standalone -d domainanda.com -d www.domainanda.com
sudo systemctl start nginx  # Jalankan kembali web server

```

#### Metode C: Sertifikat Wildcard (`*.domainanda.com`)

Sertifikat Wildcard mengamankan domain utama beserta seluruh subdomain di bawahnya dalam satu sertifikat. Metode ini wajib menggunakan tantangan **DNS-01**:

```
sudo certbot certonly --manual --preferred-challenges dns -d "*.domainanda.com" -d domainanda.com

```

1. Certbot akan menampilkan dua nilai string acak.
2. Buka panel manajemen DNS domain Anda (seperti Cloudflare, Route53, atau panel registrar).
3. Buat dua record berjenis **TXT** dengan nama `_acme-challenge` dan isi masing-masing nilai string tersebut.
4. Tunggu beberapa saat hingga DNS terpropagasi (dapat dicek menggunakan perintah `dig -t txt _acme-challenge.domainanda.com`), lalu tekan **Enter** di terminal.

### 7. Struktur Direktori & Pembaruan Otomatis (Auto-Renewal)

#### Lokasi File Sertifikat

Seluruh aset sertifikat tersimpan di direktori `/etc/letsencrypt/`:

| **Path Direktori / File**                      | **Deskripsi & Fungsi**                                                                                                                                                 |
| ---------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `/etc/letsencrypt/live/<domain>/fullchain.pem` | Gabungan sertifikat domain dan _intermediate certificate_ CA. File ini yang direferensikan pada konfigurasi SSL web server (`ssl_certificate` / `SSLCertificateFile`). |
| `/etc/letsencrypt/live/<domain>/privkey.pem`   | **Private Key** dari sertifikat (`ssl_certificate_key` / `SSLCertificateKeyFile`). Bersifat sangat rahasia.                                                            |
| `/etc/letsencrypt/live/<domain>/cert.pem`      | Hanya sertifikat domain saja (tanpa _chain_).                                                                                                                          |
| `/etc/letsencrypt/live/<domain>/chain.pem`     | Hanya _intermediate certificate_ CA saja.                                                                                                                              |
| `/etc/letsencrypt/renewal/<domain>.conf`       | File konfigurasi parameter yang digunakan Certbot saat proses perpanjangan otomatis.                                                                                   |

#### Mengaktifkan Auto-Renewal (Systemd Timer)

Karena sertifikat Let's Encrypt hanya berlaku selama **90 hari**, Certbot perlu diperbarui secara berkala (umumnya ketika sisa masa berlaku kurang dari 30 hari).

1.  **Aktifkan layanan timer otomatis di RHEL:**

    ```
    sudo systemctl enable --now certbot-renew.timer

    ```

    _(Catatan: Cek nama unit timer yang aktif menggunakan `systemctl list-timers | grep certbot`, karena pada beberapa versi paket EPEL namanya adalah `certbot.timer`)_.
2.  **Uji coba simulasi perpanjangan (`--dry-run`):** Jalankan perintah berikut untuk memastikan proses perpanjangan otomatis berjalan lancar tanpa error:

    ```
    sudo certbot renew --dry-run

    ```

### 8. Manajemen Sertifikat Dasar (Cheatsheet)

*   **Melihat daftar seluruh sertifikat yang terpasang dan sisa masa berlakunya:**

    ```
    sudo certbot certificates

    ```
*   **Memperbarui seluruh sertifikat secara manual (jika diperlukan):**

    ```
    sudo certbot renew

    ```
*   **Menghapus sertifikat yang sudah tidak digunakan:**

    ```
    sudo certbot delete --cert-name domainanda.com

    ```
*   **Mencabut (**_**revoke**_**) sertifikat jika Private Key bocor/kompromi:**

    ```
    sudo certbot revoke --cert-path /etc/letsencrypt/live/domainanda.com/fullchain.pem

    ```

### 9. Troubleshooting Khusus Lingkungan Red Hat (RHEL)

1. **Kegagalan Validasi HTTP-01 (`Connection refused` atau `Timeout`):**
   * Pastikan DNS A Record sudah mengarah ke IP server yang benar (`dig +short domainanda.com`).
   * Pastikan `firewalld` sudah mengizinkan layanan `http` dan `https`, serta cek _Security Group_ pada dashboard Cloud/VPS.
2. **Kendala SELinux pada RHEL:**
   *   Secara default, RHEL menjalankan **SELinux dalam mode Enforcing**. Pastikan direktori webroot memiliki konteks SELinux yang tepat agar web server dapat menyajikan folder `.well-known/acme-challenge/`:

       ```
       sudo restorecon -Rv /var/www/html

       ```
   *   Jika web server berfungsi sebagai _reverse proxy_ ke aplikasi backend (seperti Node.js, Python, atau Docker), izinkan koneksi jaringan HTTP oleh SELinux:

       ```
       sudo setsebool -P httpd_can_network_connect 1

       ```
3. **Apache Gagal Restart Setelah Instalasi SSL:**
   *   Pastikan modul SSL Apache (`mod_ssl`) sudah terinstal (`sudo dnf install -y mod_ssl`) dan uji sintaks konfigurasi sebelum me-reload layanan:

       ```
       sudo apachectl configtest
       ```
