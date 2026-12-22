# Nginx Bagian 4 - Load Balancing, Performance Tuning, & Troubleshooting

Dokumen ini merupakan bagian terakhir dari seri panduan Nginx. Pembahasan berfokus pada cara mendistribusikan beban trafik ke banyak server/container backend (**Load Balancing**), mekanisme _health check_ dan _failover_ otomatis, optimasi performa melalui kompresi **Gzip** dan **Proxy Caching**, _tuning_ parameter worker di Red Hat / Oracle Linux 9, serta panduan mendiagnosis kode error HTTP yang paling sering ditemui di produksi.

### 1. Load Balancing dengan Blok `upstream`

Ketika satu instance aplikasi backend tidak lagi mampu menampung lonjakan trafik atau Anda menginginkan _High Availability_ (zero-downtime saat salah satu server/container mati), Nginx dapat mendistribusikan trafik ke beberapa server backend menggunakan blok **`upstream`** di dalam konteks `http { ... }`.

#### Algoritma Load Balancing pada Nginx Open Source

1. **Round Robin (Default):** Membagi permintaan secara bergiliran dan merata ke setiap server dalam daftar. Cocok jika semua server backend memiliki spesifikasi CPU/RAM yang sama.
2. **Weighted Round Robin (`weight=N`):** Memberikan porsi trafik lebih besar kepada server yang spesifikasinya lebih tinggi.
3. **Least Connections (`least_conn`):** Mengirimkan request baru ke server yang saat ini memiliki jumlah koneksi aktif paling sedikit. Sangat ideal untuk aplikasi dengan waktu pemrosesan request yang bervariasi (misalnya ada query database berat dan ringan).
4. **IP Hash (`ip_hash`):** Menghitung hash dari alamat IP klien sehingga klien yang sama akan selalu diarahkan ke server backend yang sama (_session persistence / sticky session_).

#### Parameter Health Check & Failover pada Server Upstream

* **`max_fails=<angka>`** (default `1`): Jumlah percobaan koneksi gagal berturut-turut sebelum Nginx menandai server tersebut sedang _down_ (tidak sehat).
* **`fail_timeout=<detik>`** (default `10s`): Durasi waktu di mana `max_fails` dihitung, sekaligus lama waktu server tersebut dinonaktifkan sementara sebelum Nginx mencoba mengujinya kembali.
* **`backup`**: Menandai server sebagai cadangan. Server ini tidak akan menerima trafik sama sekali kecuali seluruh server utama (_primary_) sedang _down_.
* **`down`**: Menandai server sedang dinonaktifkan secara permanen (berguna saat melakukan _maintenance_ manual pada satu node backend).

#### Contoh Konfigurasi Load Balancer Lengkap

```
http {
    # Mendefinisikan kelompok server backend (bisa berupa IP server lain maupun port container)
    upstream backend_cluster {
        least_conn;  # Menggunakan algoritma koneksi paling sedikit

        # Server utama 1 (Spesifikasi tinggi: menerima bobot 3x lebih banyak)
        server 10.10.1.11:8080 weight=3 max_fails=3 fail_timeout=30s;

        # Server utama 2
        server 10.10.1.12:8080 weight=1 max_fails=3 fail_timeout=30s;

        # Server cadangan (hanya aktif jika 10.10.1.11 dan 10.10.1.12 keduanya mati)
        server 10.10.1.13:8080 backup;

        # Menjaga koneksi TCP tetap terbuka ke backend (mengurangi overhead handshake)
        keepalive 32;
    }

    server {
        listen 80;
        server_name api.company.com;

        location / {
            # Meneruskan trafik ke nama kelompok upstream di atas
            proxy_pass http://backend_cluster;

            proxy_http_version 1.1;
            proxy_set_header Connection "";  # Wajib dikosongkan agar 'keepalive' upstream bekerja
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }
    }
}

```

### 2. Optimasi Kecepatan: Kompresi Gzip & Proxy Caching

#### A. Mengaktifkan Kompresi Gzip

Kompresi Gzip dapat memangkas ukuran respons teks (HTML, CSS, JavaScript, JSON API) hingga **70%–80%** sebelum dikirimkan ke browser pengguna.

Tambahkan di dalam blok `http { ... }` pada `/etc/nginx/nginx.conf`:

```
http {
    gzip on;
    gzip_vary on;
    gzip_proxied any;
    gzip_comp_level 5;         # Tingkat kompresi 1-9 (level 5 adalah keseimbangan terbaik antara CPU & rasio kompresi)
    gzip_min_length 1024;      # Hanya kompres file yang ukurannya di atas 1 KB
    gzip_types
        text/plain
        text/css
        text/javascript
        application/javascript
        application/json
        application/xml
        image/svg+xml;
}

```

#### B. Nginx Proxy Cache (Menyimpan Respons Backend di Disk)

Jika aplikasi backend Anda sering melayani data yang sama berulang kali (misal katalog produk atau berita), Nginx dapat menyimpan salinan respons tersebut sementara sehingga tidak perlu membebani aplikasi backend maupun database.

```
http {
    # Menentukan lokasi penyimpanan cache di disk (/var/cache/nginx)
    # keys_zone=api_cache:10m -> 10MB RAM untuk menyimpan metadata kunci cache (~80.000 entri)
    # max_size=1g -> Batas maksimal ukuran file cache di disk sebesar 1 GB
    # inactive=60m -> Hapus cache jika tidak diakses sama sekali selama 60 menit
    proxy_cache_path /var/cache/nginx levels=1:2 keys_zone=api_cache:10m max_size=1g inactive=60m use_temp_path=off;

    server {
        listen 80;
        server_name api.company.com;

        location /api/public/ {
            proxy_cache api_cache;
            proxy_cache_valid 200 302 10m;   # Simpan cache respons sukses (200) selama 10 menit
            proxy_cache_valid 404      1m;   # Simpan cache respons 404 selama 1 menit

            # Menambahkan header diagnostik untuk mengecek status cache (HIT, MISS, BYPASS)
            add_header X-Cache-Status $upstream_cache_status;

            proxy_pass http://127.0.0.1:8080;
        }
    }
}

```

### 3. Performance Tuning untuk Trafik Tinggi

Untuk menangani ribuan koneksi bersamaan di server Red Hat / Oracle Linux 9, sesuaikan parameter berikut pada `/etc/nginx/nginx.conf`:

```
user nginx;

# Otomatis menyesuaikan jumlah worker dengan jumlah core CPU server
worker_processes auto;

# Meningkatkan batas maksimal file descriptor (soket jaringan) yang boleh dibuka tiap worker
# Nilai ini sebaiknya minimal 2x lipat dari worker_connections
worker_rlimit_nofile 65535;

events {
    # Jumlah maksimal koneksi simultan per worker process
    worker_connections 4096;

    # Mengizinkan worker menerima banyak koneksi baru sekaligus dalam satu event
    multi_accept on;
}

http {
    # Mengirim file langsung antar file descriptor di kernel (tanpa menyalin ke user-space RAM)
    sendfile on;
    # Mengoptimalkan pengiriman paket TCP agar header dan awal file dikirim dalam satu paket
    tcp_nopush on;
    tcp_nodelay on;

    # Ukuran maksimal body request (penting untuk fitur upload file/gambar)
    client_max_body_size 100M;

    # Waktu tunggu koneksi idle dari klien
    keepalive_timeout 30;
    keepalive_requests 1000;
}

```

### 4. Panduan Troubleshooting & Diagnosis Kode Error Nginx

Saat terjadi gangguan layanan, langkah pertama adalah selalu memantau `/var/log/nginx/error.log` secara _real-time_ menggunakan `sudo tail -f /var/log/nginx/error.log`. Berikut adalah penyebab dan solusi dari 5 kode error paling klasik di Nginx:

| **Kode Error** | **Nama Error**               | **Penyebab Paling Umum**                                                                                                                                                                                                                                                                                                                                     | **Solusi Cepat**                                                                                                                                                                                                                                                                                         |
| -------------- | ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`403`**      | **Forbidden**                | <p>1. Direktori web tidak memiliki file <code>index.html</code> dan <code>autoindex</code> mati.</p><p><br></p><p>2. Permission file/folder salah (<code>nginx</code> tidak punya izin <code>r</code> atau <code>x</code>).</p><p><br></p><p>3. <strong>SELinux</strong> memblokir akses ke folder non-standar.</p>                                          | <p>1. Pastikan <code>chmod 755</code> pada seluruh rantai folder induk hingga folder web.</p><p><br></p><p>2. Terapkan konteks SELinux:</p><p><br></p><p><code>sudo semanage fcontext -a -t httpd_sys_content_t "/path/web(/.*)?"</code></p><p><br></p><p><code>sudo restorecon -Rv /path/web</code></p> |
| **`404`**      | **Not Found**                | <p>1. Path file atau blok <code>location</code> tidak cocok.</p><p><br></p><p>2. Kesalahan penggunaan <em>trailing slash</em> <code>/</code> pada <code>proxy_pass</code>.</p><p><br></p><p>3. Aplikasi SPA (React/Vue) di-refresh pada sub-route tanpa <code>try_files</code>.</p>                                                                          | <p>1. Periksa kembali trailing slash pada <code>proxy_pass</code>.</p><p><br></p><p>2. Untuk aplikasi SPA (React/Vue), gunakan:</p><p><br></p><p><code>try_files $uri $uri/ /index.html;</code></p>                                                                                                      |
| **`413`**      | **Request Entity Too Large** | Pengguna mengunggah file yang ukurannya melebihi batas default Nginx (`1 MB`).                                                                                                                                                                                                                                                                               | Tambahkan direktif `client_max_body_size 50M;` (sesuaikan ukuran) di dalam blok `http`, `server`, atau `location`.                                                                                                                                                                                       |
| **`502`**      | **Bad Gateway**              | <p>Nginx berhasil menerima request klien, tetapi <strong>gagal terhubung</strong> ke aplikasi backend:</p><p><br></p><p>1. Service backend/container sedang mati (<em>down</em>).</p><p><br></p><p>2. Port atau IP pada <code>proxy_pass</code> salah.</p><p><br></p><p>3. <strong>SELinux</strong> di RHEL/OL9 memblokir koneksi jaringan keluar Nginx.</p> | <p>1. Cek apakah backend aktif (<code>sudo ss -tulpn</code> atau <code>docker ps</code>).</p><p><br></p><p>2. Aktifkan boolean SELinux:</p><p><br></p><p><code>sudo setsebool -P httpd_can_network_connect 1</code></p>                                                                                  |
| **`504`**      | **Gateway Timeout**          | Nginx berhasil terhubung ke backend, tetapi aplikasi backend **terlalu lama memproses** (melebihi batas default 60 detik), misalnya saat ekspor laporan besar.                                                                                                                                                                                               | <p>Perbesar nilai timeout pada blok <code>location</code>:</p><p><br></p><p><code>proxy_read_timeout 300s;</code></p><p><br></p><p><code>proxy_connect_timeout 300s;</code></p><p><br></p><p><code>proxy_send_timeout 300s;</code></p>                                                                   |
