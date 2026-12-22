# Nginx Bagian 1 - Introduction, Working Mechanism, & Static Web Server

Dokumen ini merupakan bagian pertama dari seri panduan Nginx. Pembahasan mencakup arsitektur internal dan cara kerja mesin Nginx, langkah instalasi pada ekosistem Red Hat Linux (RHEL / Oracle Linux 9), pengaturan SELinux dan `firewalld`, struktur file konfigurasi, aturan prioritas blok `location`, serta rincian perintah CLI beserta parameter (_flags_) operasionalnya.

### 1. Apa Itu Nginx dan Bagaimana Cara Kerjanya?

**Nginx** (dibaca _"Engine-X"_) adalah perangkat lunak _open-source_ berperforma tinggi yang berfungsi sebagai **Web Server**, **Reverse Proxy**, **Load Balancer**, dan **HTTP Cache**.

#### Mengapa Nginx Sangat Cepat? (Arsitektur Event-Driven vs Process-Based)

Untuk memahami keunggulan Nginx, kita perlu membandingkannya dengan arsitektur web server tradisional (seperti Apache model _prefork_):

* **Model Tradisional (Process/Thread-Based):** Setiap kali ada 1 pengguna terhubung, server membuat 1 _process_ atau _thread_ baru di RAM. Jika ada 10.000 koneksi bersamaan (_C10K problem_), server akan kehabisan RAM dan mengalami perlambatan parah akibat _context switching_ CPU.
* **Model Nginx (Asynchronous, Non-Blocking, Event-Driven):** Nginx tidak membuat proses baru untuk setiap koneksi. Sebagai gantinya, satu proses pekerja dapat menangani ribuan koneksi secara bersamaan dalam satu _event loop_ tanpa saling menunggu (_non-blocking I/O_).

#### Struktur Proses Internal Nginx

Saat layanan Nginx berjalan, sistem operasi menjalankan dua jenis proses:

1. **Master Process (1 Proses — Berjalan sebagai `root`):**
   * Membaca dan memvalidasi file konfigurasi (`/etc/nginx/nginx.conf`).
   * Mengikat (_bind_) port jaringan rendah (`80` dan `443`).
   * Menciptakan, memantau, dan me-restart **Worker Processes** jika terjadi _crash_.
   * Menangani _zero-downtime reload_ (membuat worker baru dengan konfigurasi baru sambil menunggu worker lama menyelesaikan koneksi yang tersisa).
2. **Worker Processes (Beberapa Proses — Berjalan sebagai user non-root `nginx`):**
   * Jumlahnya biasanya disesuaikan dengan jumlah core CPU server (`worker_processes auto;`).
   * Menangani seluruh lalu lintas jaringan yang masuk secara nyata, membaca file dari disk/cache, dan berkomunikasi dengan server _upstream/backend_.
   * Masing-masing _worker_ bersifat independen dan mampu menangani ribuan koneksi sekaligus secara asinkron.

### 2. Instalasi & Konfigurasi Awal di Red Hat / Oracle Linux 9

1.  **Instal paket Nginx dari repositori resmi:**

    ```
    sudo dnf install -y nginx

    ```
2.  **Aktifkan dan jalankan layanan Nginx:**

    ```
    sudo systemctl enable --now nginx

    ```
3.  **Buka port HTTP (80) dan HTTPS (443) pada Firewalld:**

    ```
    sudo firewall-cmd --permanent --add-service=http
    sudo firewall-cmd --permanent --add-service=https
    sudo firewall-cmd --reload

    ```
4.  **Verifikasi layanan:**

    ```
    sudo systemctl status nginx
    curl -I http://localhost

    ```

    _(Pastikan muncul respons `HTTP/1.1 200 OK`)._

### 3. Struktur Direktori & Anatomi File Konfigurasi

Di ekosistem Red Hat / Oracle Linux, seluruh konfigurasi dan file default Nginx tersimpan di lokasi berikut:

* **`/etc/nginx/nginx.conf`** : File konfigurasi utama (_entry point_).
* **`/etc/nginx/conf.d/*.conf`** : Direktori tempat menyimpan konfigurasi virtual host / domain terpisah (otomatis dimuat oleh `nginx.conf` melalui direktif `include /etc/nginx/conf.d/*.conf;`).
* **`/usr/share/nginx/html`** : Direktori _Document Root_ default tempat menyimpan file web statis (`index.html`).
* **`/var/log/nginx/access.log`** : Catatan seluruh permintaan (_HTTP requests_) yang masuk ke server.
* **`/var/log/nginx/error.log`** : Catatan error konfigurasi, kegagalan koneksi, maupun penolakan akses (_wajib dicek saat troubleshooting_).

#### Hierarki Blok (Context) dalam `nginx.conf`

Konfigurasi Nginx tersusun secara hierarkis dalam blok-blok kurung kurawal `{ ... }` yang disebut **Context**:

```
# 1. MAIN CONTEXT (Pengaturan Global)
user nginx;
worker_processes auto;
error_log /var/log/nginx/error.log notice;
pid /run/nginx.pid;

# 2. EVENTS CONTEXT (Pengaturan Koneksi Worker)
events {
    worker_connections 1024;   # Maksimal koneksi per worker (Total = worker_processes x worker_connections)
}

# 3. HTTP CONTEXT (Pengaturan Lalu Lintas Web HTTP/HTTPS)
http {
    include       /etc/nginx/mime.types;
    default_type  application/octet-stream;

    sendfile        on;        # Mengoptimalkan pengiriman file statis langsung di level kernel
    keepalive_timeout  65;     # Lama koneksi tetap terbuka untuk request berulang dari klien yang sama

    # Memuat seluruh file konfigurasi server block dari conf.d
    include /etc/nginx/conf.d/*.conf;
}

```

### 4. Membuat Virtual Host (`server` Block) & Mengatur SELinux

Untuk menghosting website statis dengan domain tertentu (misalnya `company.local`), buat file konfigurasi baru di `/etc/nginx/conf.d/company.conf`.

#### A. Menyiapkan Direktori Web & Konteks SELinux (Wajib di RHEL / OL9)

Jika Anda menyimpan file website di luar direktori bawaan `/usr/share/nginx/html` (misalnya di `/var/www/company`), **SELinux akan memblokir akses Nginx dengan error `403 Forbidden`** meskipun izin `chmod 755` sudah diatur.

1.  **Buat direktori web dan isi halaman contoh:**

    ```
    sudo mkdir -p /var/www/company
    echo "<h1>Halo dari Oracle Linux 9 + Nginx!</h1>" | sudo tee /var/www/company/index.html

    ```
2.  **Atur kepemilikan dan izin akses standar:**

    ```
    sudo chown -R nginx:nginx /var/www/company
    sudo chmod -R 755 /var/www/company

    ```
3.  **Terapkan label konteks SELinux `httpd_sys_content_t` secara permanen:**

    ```
    sudo semanage fcontext -a -t httpd_sys_content_t "/var/www/company(/.*)?"
    sudo restorecon -Rv /var/www/company

    ```

    _(Verifikasi dengan `ls -Zd /var/www/company` dan pastikan muncul label `system_u:object_r:httpd_sys_content_t:s0`)._

#### B. Contoh Konfigurasi `/etc/nginx/conf.d/company.conf`

```
server {
    listen 80;
    listen [::]:80;

    server_name company.local www.company.local;

    root /var/www/company;
    index index.html index.htm;

    # Log khusus untuk domain ini (memudahkan debugging)
    access_log /var/log/nginx/company.access.log;
    error_log  /var/log/nginx/company.error.log;

    location / {
        # Mencoba mencari file sesuai URI, lalu folder, jika tidak ada kembalikan 404
        try_files $uri $uri/ =404;
    }

    # Caching file aset statis (gambar, CSS, JS) selama 30 hari di browser
    location ~* \.(jpg|jpeg|png|gif|ico|css|js|svg)$ {
        expires 30d;
        add_header Cache-Control "public, no-transform";
    }
}

```

### 5. Memahami Aturan Prioritas Blok `location`

Di dalam satu blok `server`, kita bisa memiliki banyak blok `location` untuk mengatur perilaku URL yang berbeda. Nginx **tidak** mengevaluasi blok `location` berdasarkan urutan baris dari atas ke bawah, melainkan berdasarkan **urutan prioritas modifier** berikut:

| **Urutan Prioritas** | **Modifier** | **Arti**                                                                            | **Contoh**                          |
| -------------------- | ------------ | ----------------------------------------------------------------------------------- | ----------------------------------- |
| **1 (Tertinggi)**    | **`=`**      | _Exact Match_ — URL harus sama persis 100%.                                         | `location = /login { ... }`         |
| **2**                | **`^~`**     | _Preferential Prefix_ — Cocok di awal URL dan menghentikan pencarian Regex.         | `location ^~ /static/ { ... }`      |
| **3**                | **`~`**      | _Case-Sensitive Regex_ — Pencocokan ekspresi reguler (huruf besar/kecil dibedakan). | `location ~ \.php$ { ... }`         |
| **4**                | **`~*`**     | _Case-Insensitive Regex_ — Pencocokan ekspresi reguler (abaikan huruf besar/kecil). | `location ~* \.(png\|jpg)$ { ... }` |
| **5 (Terendah)**     | _(kosong)_   | _Standard Prefix_ — Cocok di awal URL (yang paling panjang menang).                 | `location /api/ { ... }`            |

### 6. Perintah Operasional Nginx & Rincian Flags

Sebelum menerapkan perubahan konfigurasi di server produksi, selalu gunakan perintah CLI bawaan Nginx untuk memvalidasi sintaks agar layanan tidak mati (_down_) akibat salah ketik tanda titik koma (`;`).

*   **`nginx -t` (**_**Test Configuration**_**):** Menguji validitas sintaks seluruh file konfigurasi tanpa menerapkan perubahan.

    ```
    sudo nginx -t
    # Output sukses:
    # nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
    # nginx: configuration file /etc/nginx/nginx.conf test is successful

    ```
*   **`nginx -T` (**_**Test & Dump Configuration**_**):** Sama seperti `-t`, namun juga mencetak seluruh isi gabungan file konfigurasi (`nginx.conf` beserta seluruh file di `conf.d/*.conf`) ke layar terminal. Sangat berguna untuk audit konfigurasi atau mencari baris tertentu menggunakan `grep`.

    ```
    sudo nginx -T | grep -i "server_name"

    ```
* **`nginx -s <signal>` (**_**Send Signal to Master Process**_**):** Mengirimkan sinyal langsung ke _Master Process_ Nginx:
  * `sudo nginx -s reload` : Memuat ulang konfigurasi baru secara halus (**zero-downtime**) tanpa memutus koneksi pengguna yang sedang aktif.
  * `sudo nginx -s stop` : Menghentikan Nginx secara cepat (_fast shutdown_).
  * `sudo nginx -s quit` : Menghentikan Nginx secara halus (_graceful shutdown_ — menunggu proses _request_ yang sedang berjalan selesai terlebih dahulu).
  * `sudo nginx -s reopen` : Membuka ulang file log (digunakan oleh `logrotate` setelah mengarsipkan log lama).
* **`nginx -v` vs `nginx -V` (**_**Version & Compile Flags**_**):**
  * `nginx -v` : Menampilkan nomor versi Nginx saja.
  * `nginx -V` : Menampilkan versi Nginx, versi OpenSSL, lokasi path konfigurasi default, serta seluruh daftar modul kompilasi (`--with-http_ssl_module`, `--with-http_v2_module`, dll).
