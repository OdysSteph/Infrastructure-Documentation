# Nginx Bagian 2 - Reverse Proxy & Docker Integration

Dokumen ini merupakan bagian kedua dari seri panduan Nginx. Pembahasan berfokus pada fungsi utama Nginx di arsitektur infrastruktur modern sebagai **Reverse Proxy**, mekanisme penerusan _request_ (`proxy_pass`), penerusan identitas klien melalui _HTTP Headers_, dukungan WebSocket, penanganan blokir SELinux di ekosistem Red Hat / Oracle Linux 9, serta dua pola arsitektur integrasi Nginx dengan Docker.

### 1. Konsep & Cara Kerja Reverse Proxy

#### Forward Proxy vs Reverse Proxy

* **Forward Proxy:** Berada di depan **Klien** (pengguna). Melindungi identitas klien dan menyaring akses keluar klien menuju internet (contoh: VPN, proxy kantor).
* **Reverse Proxy:** Berada di depan **Server Aplikasi (Backend)**. Klien hanya mengetahui alamat IP/domain Nginx (port `80`/`443`), sementara server aplikasi asli (seperti Node.js di port `3000`, Go di port `8080`, atau Python Gunicorn di port `8000`) tersembunyi di jaringan internal.

#### Alur Kerja Reverse Proxy di Nginx

1. Klien mengirimkan permintaan HTTP/HTTPS ke Nginx (`https://api.company.com/users`).
2. Nginx menerima koneksi tersebut, melakukan terminasi SSL/TLS (jika menggunakan HTTPS), dan memeriksa aturan keamanan/rate-limit.
3. Nginx bertindak sebagai _klien baru_ yang meneruskan permintaan tersebut ke server _backend_ internal (misalnya `http://127.0.0.1:8080/users`).
4. Server _backend_ memproses logika bisnis dan mengembalikan respons ke Nginx.
5. Nginx meneruskan respons tersebut kembali ke klien.

### 2. Konfigurasi Dasar `proxy_pass` & Jebakan Trailing Slash (`/`)

Direktif inti untuk menjadikan Nginx sebagai Reverse Proxy adalah **`proxy_pass`**.

#### Memahami Perilaku Trailing Slash (`/`) pada `proxy_pass`

Salah satu sumber error `404 Not Found` yang paling sering terjadi saat mengonfigurasi Reverse Proxy adalah ada atau tidaknya tanda garis miring (`/`) di akhir URL `proxy_pass`:

##### Kasus A: Tanpa Trailing Slash di `proxy_pass` (Meneruskan URI secara utuh)

```
location /api/ {
    proxy_pass http://127.0.0.1:8080;
}

```

* **Perilaku:** Nginx meneruskan _seluruh path URI_ apa adanya ke backend.
* **Contoh:** Request klien ke `http://domain.com/api/v1/users` akan diteruskan ke backend menjadi **`http://127.0.0.1:8080/api/v1/users`**.

##### Kasus B: Dengan Trailing Slash di `proxy_pass` (Memotong/Mengganti prefix `location`)

```
location /api/ {
    proxy_pass http://127.0.0.1:8080/;
}

```

* **Perilaku:** Nginx memotong bagian `/api/` dan menggantinya dengan `/` dari `proxy_pass`.
* **Contoh:** Request klien ke `http://domain.com/api/v1/users` akan diteruskan ke backend menjadi **`http://127.0.0.1:8080/v1/users`**.

### 3. Header Forwarding & Dukungan WebSocket

Secara default, ketika Nginx meneruskan request ke backend, aplikasi backend akan melihat seolah-olah semua request berasal dari IP Nginx (`127.0.0.1`) dan menggunakan protokol `HTTP`. Untuk meneruskan informasi asli klien ke backend, wajib ditambahkan direktif `proxy_set_header`.

#### Daftar Header Wajib Reverse Proxy

* **`Host $host;`:** Meneruskan nama domain asli yang diminta klien (penting jika satu backend melayani banyak domain/tenant).
* **`X-Real-IP $remote_addr;`:** Mengirimkan alamat IP publik asli milik pengguna.
* **`X-Forwarded-For $proxy_add_x_forwarded_for;`:** Menyimpan rantai daftar alamat IP jika request melewati lebih dari satu proxy/CDN (seperti Cloudflare $\rightarrow$ Nginx $\rightarrow$ Backend).
* **`X-Forwarded-Proto $scheme;`:** Memberi tahu aplikasi backend apakah klien terhubung menggunakan `http` atau `https` (mencegah error _redirect loop_ atau _mixed content_).

#### Contoh Konfigurasi Reverse Proxy Lengkap (Termasuk WebSocket)

Jika aplikasi backend Anda menggunakan WebSocket (seperti Socket.IO, aplikasi chat, atau dashboard _real-time_), Nginx membutuhkan pengaturan versi `HTTP/1.1` serta header `Upgrade` dan `Connection`:

```
server {
    listen 80;
    server_name app.company.local;

    # Batas maksimal ukuran file upload dari klien (default Nginx hanya 1MB!)
    client_max_body_size 50M;

    location / {
        proxy_pass http://127.0.0.1:3000;

        # Menggunakan HTTP 1.1 (Wajib untuk Keepalive & WebSocket)
        proxy_http_version 1.1;

        # Meneruskan identitas asli klien
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # Dukungan protokol WebSocket
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";

        # Pengaturan Timeout koneksi ke backend (default 60 detik)
        proxy_connect_timeout 60s;
        proxy_send_timeout    60s;
        proxy_read_timeout    60s;
    }
}

```

### 4. Penanganan SELinux di Red Hat / Oracle Linux 9 (Wajib!)

Pada server RHEL 8/9 dan Oracle Linux 9 dengan SELinux berstatus `Enforcing`, konfigurasi Reverse Proxy di atas **akan langsung menghasilkan error `502 Bad Gateway`**, dan di `/var/log/nginx/error.log` akan muncul pesan:

> `connect() to 127.0.0.1:3000 failed (13: Permission denied) while connecting to upstream`

#### Penyebab & Solusi

Secara default, kebijakan keamanan SELinux melarang proses web server (`httpd_t` / Nginx) melakukan koneksi jaringan keluar ke port aplikasi lain.

Aktifkan _SELinux Boolean_ `httpd_can_network_connect` secara permanen (`-P`):

```
sudo setsebool -P httpd_can_network_connect 1

```

_Verifikasi:_ Jalankan `getsebool httpd_can_network_connect` dan pastikan outputnya adalah **`httpd_can_network_connect --> on`**.

### 5. Dua Pola Arsitektur Integrasi Nginx + Docker

Dalam lingkungan produksi yang menggunakan Docker, terdapat dua arsitektur populer untuk menempatkan Nginx sebagai Reverse Proxy:

#### Pola 1: Nginx Terinstal di Host OS $\rightarrow$ Meneruskan ke Docker Container

Nginx berjalan langsung sebagai layanan sistem (`systemd`) di Oracle Linux 9, sementara aplikasi backend berjalan di dalam container Docker yang hanya mengekspos port ke `127.0.0.1` (localhost).

* **Kelebihan:** Pengelolaan sertifikat SSL (Certbot) sangat mudah dan langsung di host; tidak perlu me-restart container Nginx saat menambah domain baru.
* **Langkah Konfigurasi:**
  1.  Jalankan container backend dengan mengikat port **hanya ke localhost** (`127.0.0.1`) agar tidak bisa diakses langsung dari luar tanpa melewati Nginx:

      ```
      docker run -d \
        --name backend-api \
        --restart unless-stopped \
        -p 127.0.0.1:8080:8080 \
        myapp-backend:1.0.0

      ```
  2. Aktifkan boolean SELinux di host: `sudo setsebool -P httpd_can_network_connect 1`.
  3. Arahkan `proxy_pass http://127.0.0.1:8080;` di konfigurasi Nginx host.

#### Pola 2: Nginx Berjalan Sebagai Container di Dalam Docker Compose

Baik Nginx maupun aplikasi backend sama-sama berjalan sebagai container di dalam satu _Custom Bridge Network_ Docker Compose.

* **Kelebihan:** Seluruh stack infrastruktur (Nginx + Konfigurasi + Backend + Database) portabel 100% dalam satu proyek Docker Compose dan tidak terpengaruh oleh kebijakan SELinux jaringan host.
*   **Struktur Folder Proyek:**

    ```
    project-app/
    ├── docker-compose.yml
    └── nginx/
        └── default.conf

    ```
*   **Isi File `nginx/default.conf`:** Perhatikan bahwa `proxy_pass` langsung memanggil **nama service** (`backend-api`) di dalam Docker Compose:

    ```
    server {
        listen 80;
        server_name localhost;

        location / {
            # 'backend-api' otomatis di-resolve oleh Docker Internal DNS
            proxy_pass http://backend-api:8080;
            proxy_http_version 1.1;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }
    }

    ```
*   **Isi File `docker-compose.yml`:**

    ```
    services:
      nginx:
        image: nginx:1.27-alpine
        container_name: gateway-nginx
        restart: unless-stopped
        ports:
          - "80:80"
          - "443:443"
        volumes:
          # Gunakan :ro,Z pada Oracle Linux 9 / RHEL 9 agar lolos SELinux bind mount
          - ./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro,Z
        depends_on:
          - backend-api
        networks:
          - app-net

      backend-api:
        image: myapp-backend:1.0.0
        container_name: app-backend
        restart: unless-stopped
        # Tidak perlu membuka 'ports' ke host karena diakses melalui jaringan internal Docker
        expose:
          - "8080"
        networks:
          - app-net

    networks:
      app-net:
        driver: bridge
    ```
