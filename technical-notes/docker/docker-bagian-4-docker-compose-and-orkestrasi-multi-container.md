# Docker Bagian 4 - Docker Compose & Orkestrasi Multi-Container

Dokumen ini merupakan bagian keempat dari seri panduan Docker. Pembahasan berfokus pada pengelolaan arsitektur aplikasi nyata yang terdiri dari banyak layanan sekaligus (misalnya _Reverse Proxy_ + _Backend API_ + _Database_ + _Cache_) secara deklaratif menggunakan **Docker Compose V2** (`docker compose`).

### 1. Mengapa Menggunakan Docker Compose?

Menjalankan puluhan container secara manual menggunakan perintah `docker run` yang panjang sangat rawan kesalahan manusia dan sulit didokumentasikan. **Docker Compose** memungkinkan seluruh konfigurasi infrastruktur aplikasi (image, port, environment, volume, network, healthcheck, dan batasan resource) didefinisikan dalam satu file YAML bernama **`docker-compose.yml`**.

#### Keunggulan Utama Docker Compose V2:

* **Infrastructure as Code (IaC):** Seluruh konfigurasi stack aplikasi dapat disimpan dan dilacak perubahannya di Git.
* **Isolasi Otomatis per Proyek:** Secara default, Docker Compose otomatis membuatkan satu _Custom Bridge Network_ terisolasi untuk setiap proyek sehingga seluruh layanan di dalamnya langsung bisa saling berkomunikasi menggunakan nama _service_ sebagai hostname.
* **Satu Perintah untuk Seluruh Stack:** Menyalakan, memperbarui, melihat log gabungan, hingga mematikan seluruh layanan cukup dilakukan dengan satu perintah.

> **Catatan Versi:** Pada Docker modern (RHEL 9 / OL9 dengan `docker-compose-plugin`), gunakan sintaks **`docker compose`** (dengan spasi, bukan tanda hubung `docker-compose` versi lama yang berbasis Python).

### 2. Anatomi & Struktur Lengkap `docker-compose.yml`

Sebuah file `docker-compose.yml` terdiri dari beberapa blok utama (_top-level elements_):

1. **`services`:** Mendefinisikan setiap container yang akan dijalankan (seperti `nginx`, `api`, `db`, `redis`).
2. **`networks`:** Mendefinisikan jaringan kustom (misal memisahkan jaringan `frontend-net` dan `backend-net` demi keamanan).
3. **`volumes`:** Mendeklarasikan _Named Volumes_ persisten yang dikelola Docker.
4. **`configs` & `secrets`:** Mengelola file konfigurasi dan data sensitif secara aman.

#### Daftar Properti Penting di Dalam Blok `services`

* **`image`:** Menentukan image yang ditarik dari registry (contoh: `postgres:16-alpine`).
* **`build`:** Membangun image langsung dari `Dockerfile` lokal sebelum container dijalankan. Bisa berupa path string (`build: .`) atau objek detail (`context`, `dockerfile`, `args`).
* **`container_name`:** Memberikan nama eksplisit pada container (opsional; jika dikosongkan, Compose otomatis menamainya `<nama_folder>-<nama_service>-1`).
* **`restart`:** Kebijakan _auto-restart_ (`no`, `always`, `unless-stopped`, `on-failure`).
* **`ports`:** Memetakan port host ke container (`"8080:80"` atau `"127.0.0.1:8080:80"`).
* **`expose`:** Membuka port hanya untuk komunikasi internal antar-container di network yang sama (tidak diekspos ke host).
* **`environment` & `env_file`:** Menyuntikkan _environment variables_ secara langsung atau memuatnya dari file `.env`.
* **`volumes`:** Memasang _Named Volume_ atau _Bind Mount_ (ingat flag `:Z` atau `:z` di RHEL/Oracle Linux 9 jika melakukan _bind mount_ direktori host).
* **`networks`:** Menghubungkan _service_ ke jaringan tertentu.
* **`depends_on`:** Mengatur urutan _startup_ antar-service (dapat digabungkan dengan kondisi `service_healthy`).
* **`healthcheck`:** Mendefinisikan perintah pemeriksaan kesehatan internal untuk memastikan aplikasi di dalam container benar-benar siap menerima trafik.

### 3. Contoh Implementasi `docker-compose.yml` Siap Produksi

Berikut adalah contoh arsitektur 3-tier (_Nginx Reverse Proxy_ + _Backend API_ + _PostgreSQL Database_ + _Redis Cache_) dengan pemisahan jaringan frontend/backend dan _healthcheck_:

```
services:
  # 1. Reverse Proxy (Terhubung ke jaringan publik & internal)
  nginx-proxy:
    image: nginx:1.27-alpine
    container_name: prod-nginx
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro,Z
      - ./nginx/ssl:/etc/nginx/ssl:ro,Z
    depends_on:
      backend-api:
        condition: service_healthy
    networks:
      - frontend-net

  # 2. Aplikasi Backend API
  backend-api:
    build:
      context: ./backend
      dockerfile: Dockerfile
      args:
        APP_ENV: production
    image: myapp-backend:1.0.0
    container_name: prod-api
    restart: unless-stopped
    env_file:
      - .env
    environment:
      DB_HOST: postgres-db
      DB_PORT: 5432
      REDIS_HOST: redis-cache
    healthcheck:
      test: ["CMD", "wget", "-qO-", "http://localhost:8080/health"]
      interval: 15s
      timeout: 5s
      retries: 3
      start_period: 10s
    depends_on:
      postgres-db:
        condition: service_healthy
      redis-cache:
        condition: service_started
    networks:
      - frontend-net
      - backend-net

  # 3. Database PostgreSQL (Terisolasi penuh di backend-net)
  postgres-db:
    image: postgres:16-alpine
    container_name: prod-postgres
    restart: unless-stopped
    environment:
      POSTGRES_USER: ${DB_USER}
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_DB: ${DB_NAME}
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${DB_USER} -d ${DB_NAME}"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - backend-net

  # 4. In-Memory Cache Redis
  redis-cache:
    image: redis:7-alpine
    container_name: prod-redis
    restart: unless-stopped
    command: ["redis-server", "--appendonly", "yes"]
    volumes:
      - redisdata:/data
    networks:
      - backend-net

networks:
  frontend-net:
    driver: bridge
  backend-net:
    driver: bridge
    internal: true  # Mengisolasi database & redis dari akses internet luar

volumes:
  pgdata:
  redisdata:
```

#### Penjelasan Mekanisme `healthcheck` & `depends_on`

Secara default, `depends_on` hanya menunggu sampai container database berstatus `Running`, **bukan** menunggu proses PostgreSQL di dalamnya siap menerima koneksi. Dengan menambahkan blok `healthcheck` dan `condition: service_healthy`, Docker Compose akan menahan `backend-api` agar tidak _crash_ dan baru menyalakannya setelah perintah `pg_isready` mengembalikan status sukses (`exit code 0`).

### 4. Manajemen Environment Variables (`.env`)

Docker Compose secara otomatis membaca file bernama `.env` yang berada di direktori yang sama dengan `docker-compose.yml` untuk mensubstitusi variabel seperti `${DB_USER}` dan `${DB_PASSWORD}`.

**Contoh file `.env`:**

```
DB_USER=app_admin
DB_PASSWORD=SangatRahasia2026!
DB_NAME=production_db
```

**Memeriksa hasil akhir konfigurasi YAML setelah substitusi variabel:**

```
docker compose config
```

_(Perintah ini sangat berguna untuk memvalidasi sintaks YAML dan memastikan semua variabel `.env` terbaca dengan benar sebelum menjalankan layanan)._

### 5. Perintah Utama `docker compose` & Rincian Flags

Seluruh perintah di bawah ini dijalankan dari dalam direktori yang memiliki file `docker-compose.yml` (atau gunakan flag `-f <path_file>` dari direktori mana saja).

#### A. Menjalankan & Memperbarui Stack (`up`)

* `docker compose up -d` (_Detached_) : Membuat network, volume, lalu menjalankan seluruh container di latar belakang.
* `docker compose up -d --build` : Memaksa melakukan _build_ ulang image dari `Dockerfile` terlebih dahulu sebelum menyalakan container (wajib dipakai setiap kali ada perubahan kode aplikasi).
* `docker compose up -d --force-recreate` : Membuat ulang semua container dari awal meskipun konfigurasi dan image-nya tidak berubah.
* `docker compose up -d --no-deps <nama_service>` : Hanya me-restart/memperbarui satu _service_ spesifik tanpa ikut me-restart _service_ lain yang terhubung lewat `depends_on`.
* `docker compose up -d --scale worker=3` : Menjalankan 3 replika container secara bersamaan untuk _service_ bernama `worker` (catatan: _service_ yang di-_scale_ tidak boleh menggunakan `container_name` statis maupun pemetaan port host statis).

#### B. Menghentikan & Menghapus Stack (`stop` vs `down`)

* `docker compose stop` : Menghentikan seluruh container sementara tanpa menghapus container maupun network-nya (bisa dinyalakan lagi dengan `docker compose start`).
* `docker compose down` : Menghentikan seluruh container lalu **menghapus container dan custom network** yang dibuat oleh Compose (data di _Named Volumes_ tetap aman).
* `docker compose down -v` (_Volumes_) : Menghentikan stack dan **menghapus seluruh data di Named Volumes** sekaligus (hati-hati: data database akan terhapus permanen!).
* `docker compose down --rmi all` : Menghapus seluruh stack beserta semua _image_ yang digunakan oleh stack tersebut.

#### C. Pemantauan Log, Status, & Interaksi

* `docker compose ps` : Menampilkan daftar container yang dikelola oleh proyek Compose saat ini beserta status kesehatan (`healthy`/`unhealthy`) dan port-nya.
* `docker compose logs -f` : Menampilkan gabungan log _real-time_ dari seluruh container dalam stack (dengan warna berbeda untuk tiap _service_).
* `docker compose logs -f --tail 50 backend-api` : Memantau 50 baris terakhir log khusus untuk _service_ `backend-api` saja.
* `docker compose exec backend-api sh` : Masuk ke shell interaktif di dalam container _service_ `backend-api`.
* `docker compose pull` : Mengunduh versi terbaru dari seluruh _image_ yang didefinisikan pada `docker-compose.yml` sebelum melakukan _rolling update_ (`docker compose up -d`).
