# Nginx Bagian 3 - SSL/TLS (HTTPS) Configuration & Security Hardening

Dokumen ini merupakan bagian ketiga dari seri panduan Nginx. Pembahasan berfokus pada cara mengamankan lalu lintas data menggunakan enkripsi **HTTPS (SSL/TLS)** secara manual maupun otomatis menggunakan **Let's Encrypt (Certbot)** pada ekosistem Red Hat / Oracle Linux 9, penerapan _HTTP Security Headers_, penyembunyian informasi server, serta perlindungan terhadap serangan _brute-force_ dan DDoS ringan menggunakan **Rate Limiting**.

### 1. Cara Kerja SSL/TLS Termination di Nginx

Dalam arsitektur modern, Nginx bertugas melakukan **SSL/TLS Termination**:

1. Klien terhubung ke Nginx melalui port `443` dengan koneksi terenkripsi (`HTTPS`).
2. Nginx melakukan proses _TLS Handshake_, memverifikasi kunci privat (_Private Key_) dan sertifikat publik (_Fullchain Certificate_), lalu mendekripsi permintaan tersebut.
3. Nginx meneruskan permintaan yang sudah didekripsi ke aplikasi _backend_ internal (misalnya `http://127.0.0.1:8080`) melalui jaringan lokal yang aman, sehingga aplikasi backend tidak terbebani proses komputasi enkripsi.

### 2. Konfigurasi SSL/TLS Manual & Pengalihan HTTP ke HTTPS

Jika Anda sudah memiliki sertifikat SSL komersial atau sertifikat internal perusahaan (berupa file `.crt`/`.pem` dan `.key`), letakkan file tersebut di direktori yang aman dan terlindungi oleh _permission_ ketat (`600` untuk _private key_).

#### Struktur Konfigurasi HTTPS Standar Industri (Mozilla Modern/Intermediate)

```
# Blok 1: Mengalihkan seluruh trafik HTTP (Port 80) ke HTTPS (Port 443) secara permanen
server {
    listen 80;
    listen [::]:80;
    server_name app.company.com www.app.company.com;

    # Redirect permanen (301) dengan mempertahankan URI asli ($request_uri)
    return 301 https://$host$request_uri;
}

# Blok 2: Server HTTPS Utama (Port 443 dengan HTTP/2)
server {
    listen 443 ssl;
    listen [::]:443 ssl;
    http2 on;  # Mengaktifkan protokol HTTP/2 untuk performa jauh lebih cepat

    server_name app.company.com www.app.company.com;

    # Lokasi Sertifikat Publik (Fullchain) & Private Key
    ssl_certificate     /etc/pki/tls/certs/app.company.com.fullchain.pem;
    ssl_certificate_key /etc/pki/tls/private/app.company.com.key;

    # Hanya izinkan protokol TLS versi modern yang aman (Matikan TLSv1.0 & TLSv1.1 yang rentan)
    ssl_protocols TLSv1.2 TLSv1.3;

    # Pengaturan Cipher Suites yang kuat dan aman
    ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305;
    ssl_prefer_server_ciphers off;

    # Optimasi Performa TLS Handshake (SSL Session Cache)
    ssl_session_timeout 1d;
    ssl_session_cache shared:SSL:10m;  # 10MB mampu menampung sekitar 40.000 sesi
    ssl_session_tickets off;

    # --- SECURITY HEADERS ---
    # HSTS: Memaksa browser selalu menggunakan HTTPS selama 1 tahun ke depan
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
    # Mencegah website dimuat di dalam <iframe> situs lain (Anti-Clickjacking)
    add_header X-Frame-Options "SAMEORIGIN" always;
    # Mencegah browser menebak tipe MIME file secara sembarangan (Anti-MIME Sniffing)
    add_header X-Content-Type-Options "nosniff" always;
    # Mengontrol informasi Referrer yang dikirim saat pengguna mengklik tautan keluar
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

#### Penanganan SELinux untuk Sertifikat Kustom di RHEL / Oracle Linux 9

Jika Anda menyimpan file sertifikat di luar `/etc/pki/tls/` (misalnya di `/opt/ssl/`), pastikan konteks SELinux-nya memiliki tipe `cert_t` agar Nginx tidak gagal _start_ dengan pesan `cannot load certificate ... Permission denied`:

```
sudo semanage fcontext -a -t cert_t "/opt/ssl(/.*)?"
sudo restorecon -Rv /opt/ssl
```

### 3. Otomatisasi SSL Gratis dengan Let's Encrypt (`certbot`)

Untuk domain publik yang mengarah ke IP server Anda, **Certbot** dapat menerbitkan sertifikat SSL terpercaya secara gratis, memodifikasi konfigurasi Nginx secara otomatis, dan memperbaruinya setiap 90 hari.

#### Langkah Instalasi & Penerbitan SSL di RHEL / Oracle Linux 9

1.  **Aktifkan repositori EPEL dan instal Certbot beserta plugin Nginx:**

    ```
    sudo dnf install -y epel-release
    sudo dnf install -y certbot python3-certbot-nginx
    ```
2.  **Pastikan port `80` dan `443` terbuka di `firewalld`:**

    ```
    sudo firewall-cmd --permanent --add-service=http
    sudo firewall-cmd --permanent --add-service=https
    sudo firewall-cmd --reload
    ```
3.  **Jalankan Certbot untuk menerbitkan sertifikat:**

    ```
    sudo certbot --nginx -d app.company.com -d www.app.company.com
    ```

    _Parameter berguna pada `certbot`:_

    * `--nginx` : Otomatis membaca dan memperbarui konfigurasi `server_name` di Nginx.
    * `-d <domain>` : Menentukan nama domain (bisa diulang untuk beberapa subdomain).
    * `--non-interactive --agree-tos -m admin@company.com` : Menjalankan tanpa interaksi manual (cocok untuk otomasi skrip).
    * `--dry-run` : Simulasi pengujian penerbitan/pembaruan sertifikat tanpa menyentuh kuota asli Let's Encrypt.
4.  **Verifikasi Jadwal Auto-Renewal (Systemd Timer):** Paket `certbot` di RHEL 9 otomatis memasang _systemd timer_ yang memeriksa masa berlaku sertifikat dua kali sehari:

    ```
    sudo systemctl enable --now certbot-renew.timer
    sudo certbot renew --dry-run
    ```

### 4. Security Hardening & Pembatasan Akses

#### A. Menyembunyikan Versi Nginx (`server_tokens off`)

Secara default, Nginx menampilkan nomor versinya pada _HTTP Response Header_ (`Server: nginx/1.24.0`) dan halaman error bawaan. Informasi ini memudahkan penyerang mencari celah CVE spesifik untuk versi tersebut.

Tambahkan baris berikut di dalam blok **`http { ... }`** pada `/etc/nginx/nginx.conf`:

```
http {
    server_tokens off;
    ...
}
```

#### B. Membatasi Akses Halaman Admin Berdasarkan IP (`allow` & `deny`)

Jika aplikasi Anda memiliki endpoint sensitif seperti `/admin` atau `/metrics`, batasi aksesnya hanya untuk IP kantor atau IP VPN tertentu:

```
location /admin {
    allow 192.168.1.0/24;    # Izinkan jaringan lokal kantor
    allow 203.0.113.50;      # Izinkan IP publik admin/VPN
    deny all;                # Tolak semua IP lainnya (403 Forbidden)

    proxy_pass http://127.0.0.1:8080;
}
```

#### C. Melindungi Endpoint Login & API dengan Rate Limiting

Nginx memiliki modul bawaan (`ngx_http_limit_req_module`) berbasis algoritma _Leaky Bucket_ untuk mencegah serangan _brute-force password_ atau _scraping_ API berlebihan.

1.  **Definisikan zona memori Rate Limit di dalam blok `http { ... }` (`/etc/nginx/nginx.conf`):**

    ```
    http {
        # Membatasi maksimal 5 request per detik (5r/s) per alamat IP klien ($binary_remote_addr)
        # Zona memori bernama 'login_limit' berukuran 10MB (menampung ~160.000 alamat IP)
        limit_req_zone $binary_remote_addr zone=login_limit:10m rate=5r/s;

        # Mengubah kode status penolakan dari default 503 menjadi 429 (Too Many Requests)
        limit_req_status 429;
        ...
    }
    ```
2.  **Terapkan zona tersebut pada blok `location` yang diinginkan:**

    ```
    location /api/login {
        # burst=10: mengizinkan lonjakan hingga 10 request dalam antrean sebelum ditolak
        # nodelay: memproses lonjakan burst secara langsung tanpa menunda kecepatan respons klien normal
        limit_req zone=login_limit burst=10 nodelay;

        proxy_pass http://127.0.0.1:8080;
    }
    ```
