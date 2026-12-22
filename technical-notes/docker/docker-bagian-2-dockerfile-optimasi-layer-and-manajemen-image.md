# Docker Bagian 2 - Dockerfile, Optimasi Layer, & Manajemen Image

Dokumen ini merupakan bagian kedua dari seri panduan Docker. Pembahasan berfokus pada cara membungkus kode aplikasi menjadi _Docker Image_ menggunakan `Dockerfile`, pemahaman mendalam mengenai setiap instruksi, mekanisme _layer caching_, teknik _Multi-Stage Builds_ untuk memangkas ukuran _image_, serta rincian parameter (_flags_) pada `docker build` dan manajemen _registry_.

### 1. Anatomi & Instruksi Utama `Dockerfile`

`Dockerfile` adalah file teks berisi serangkaian instruksi berurutan yang dibaca oleh Docker untuk membangun sebuah _image_.

#### Daftar Instruksi Wajib & Sering Digunakan

1. **`FROM <image>:<tag>`**
   * Menentukan _Base Image_ awal sebagai fondasi. Harus menjadi instruksi pertama dalam `Dockerfile` (kecuali didahului `ARG`).
   * _Best Practice:_ Selalu gunakan tag versi yang spesifik dan ringan (seperti `node:20-alpine` atau `python:3.12-slim`), hindari tag `:latest` di lingkungan produksi agar hasil _build_ konsisten.
2. **`WORKDIR <path>`**
   * Menetapkan direktori kerja aktif di dalam _image_ untuk instruksi berikutnya (`RUN`, `CMD`, `COPY`, `ADD`). Jika direktori belum ada, Docker otomatis membuatnya.
   * _Best Practice:_ Selalu gunakan `WORKDIR /app` daripada menjalankan perintah `RUN cd /app`.
3. **`COPY <sumber_host> <tujuan_container>` vs `ADD`**
   * **`COPY`:** Menyalin file atau direktori lokal dari komputer _host_ ke dalam _image_. Direkomendasikan untuk 99% kasus karena perilakunya eksplisit dan transparan.
   * **`ADD`:** Memiliki fitur ekstra di atas `COPY`, yaitu otomatis mengekstrak arsip lokal terkompresi (`.tar.gz`, `.tar.xz`) ke direktori tujuan dan dapat mengunduh file dari URL eksternal.
4. **`RUN <perintah>`**
   * Mengeksekusi perintah di dalam _image_ pada saat proses **build** berlangsung (misalnya: menginstal paket sistem, mengunduh _dependencies_, atau mengompilasi kode) dan menyimpan hasilnya sebagai _layer_ baru.
   * _Best Practice:_ Gabungkan beberapa perintah dengan `&&` dan bersihkan _cache_ manajer paket dalam satu instruksi `RUN` agar tidak menyisakan sampah di _layer_ sebelumnya.
5. **`ENV <KEY>=<VALUE>` vs `ARG <NAMA>[=<DEFAULT>]`**
   * **`ARG`:** Variabel yang **hanya tersedia saat proses `docker build`** berlangsung (bisa ditimpa lewat `--build-arg`). Tidak akan tersimpan di dalam container yang sedang berjalan.
   * **`ENV`:** Variabel lingkungan yang tersimpan permanen di dalam _image_ dan **tetap tersedia saat container berjalan** (bisa ditimpa saat `docker run -e`).
6. **`EXPOSE <port>[/<protokol>]`**
   * Berfungsi sebagai dokumentasi bagi pengguna _image_ mengenai port mana yang didengarkan oleh aplikasi di dalam container (misalnya `EXPOSE 8080/tcp`). _Catatan: Instruksi ini tidak otomatis membuka port ke host; tetap diperlukan flag `-p` saat `docker run`._
7. **`USER <username/UID>[:<group/GID>]`**
   * Mengubah user aktif untuk menjalankan instruksi `RUN`, `CMD`, dan `ENTRYPOINT` setelahnya.
   * _Best Practice:_ Selalu buat dan gunakan user non-root demi keamanan.
8. **`CMD` vs `ENTRYPOINT`**
   * Keduanya menentukan perintah utama yang dieksekusi saat **container dijalankan** (`docker run`).
   * **`ENTRYPOINT`:** Menetapkan perintah inti yang tidak mudah ditimpa (berperan sebagai _executable_ utama container).
   * **`CMD`:** Menetapkan perintah default atau argumen default untuk `ENTRYPOINT`. Mudah ditimpa dengan menambahkan argumen di akhir perintah `docker run`.
   * _Format Exec (Direkomendasikan):_ `CMD ["npm", "start"]` — menjalankan proses langsung sebagai `PID 1` agar dapat menerima sinyal `SIGTERM` dengan benar saat `docker stop`.

### 2. Arsitektur Layer & Strategi Build Caching

Setiap instruksi di dalam `Dockerfile` (`FROM`, `RUN`, `COPY`, `ADD`) menghasilkan satu **Layer Read-Only** yang ditumpuk di atas _layer_ sebelumnya.

#### Cara Kerja Build Cache:

* Saat melakukan _build_ ulang, Docker memeriksa setiap instruksi dari atas ke bawah. Jika instruksi dan file yang disalin tidak berubah sejak _build_ terakhir, Docker langsung menggunakan _layer_ dari _cache_ (_CACHED_).
* **Aturan Emas:** Begitu satu _layer_ berubah (misalnya ada perubahan pada kode sumber), **seluruh&#x20;**_**layer**_**&#x20;di bawahnya otomatis dianggap basi (**_**cache invalidated**_**)** dan akan dibangun ulang dari awal.

#### Contoh Urutan yang Salah vs Benar (Optimasi Cache)

**Kurang Optimal (Setiap edit 1 baris kode, `npm install` diulang dari nol):**

```
FROM node:20-alpine
WORKDIR /app
COPY . .                 # Menyalin semua file sekaligus termasuk kode sumber
RUN npm install          # Diulang terus setiap kali kode sumber berubah!
CMD ["node", "server.js"]
```

**Optimal (Memisahkan penyalinan file dependensi dengan kode sumber):**

```
FROM node:20-alpine
WORKDIR /app

# 1. Salin file manifest dependensi terlebih dahulu
COPY package.json package-lock.json ./

# 2. Instal dependensi (Layer ini akan di-cache selama package.json tidak berubah)
RUN npm ci --only=production

# 3. Baru salin kode aplikasi yang sering berubah di bagian paling bawah
COPY . .

USER node
EXPOSE 3000
CMD ["node", "server.js"]
```

### 3. Multi-Stage Builds (Memangkas Ukuran Image)

Aplikasi berbasis bahasa terkompilasi (Go, Java, Rust, C++) atau _frontend_ modern (React, Vue, Angular) membutuhkan _compiler_ dan _build tools_ yang besar saat proses kompilasi, tetapi tidak membutuhkannya saat aplikasi berjalan di produksi.

**Multi-Stage Build** memungkinkan penggunaan beberapa instruksi `FROM` dalam satu `Dockerfile` untuk menyalin hasil kompilasi (_binary_ atau folder `dist/`) ke dalam _base image_ akhir yang sangat kecil.

#### Contoh Multi-Stage Build (Aplikasi Go)

```
# --- TAHAP 1: Build Stage (Menggunakan image SDK lengkap ~800MB) ---
FROM golang:1.22-alpine AS builder

WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download

COPY . .
# Kompilasi binary statis tanpa dependensi C library eksternal
RUN CGO_ENABLED=0 GOOS=linux go build -o /app/server ./cmd/main.go

# --- TAHAP 2: Production Runtime Stage (Menggunakan image minimalis ~15MB) ---
FROM alpine:3.20

WORKDIR /app
# Hanya mengambil file hasil kompilasi dari tahap 'builder'
COPY --from=builder /app/server /app/server

# Membuat user non-root khusus aplikasi
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
USER appuser

EXPOSE 8080
ENTRYPOINT ["/app/server"]
```

_Hasilnya: Ukuran image akhir turun dari \~800 MB menjadi hanya **\~20 MB**, jauh lebih cepat di-push/pull, dan memiliki permukaan serangan (attack surface) yang sangat minim._

### 4. Menggunakan File `.dockerignore`

Sebelum memulai proses _build_, Docker CLI mengirimkan seluruh isi direktori saat ini (_build context_) ke Docker Daemon. File `.dockerignore` berfungsi menyaring file atau folder yang tidak perlu ikut terkirim agar proses _build_ cepat dan rahasia tidak bocor ke dalam _image_.

**Contoh isi file `.dockerignore`:**

```
.git
.gitignore
node_modules
npm-debug.log
Dockerfile
.dockerignore
.env
.env.*
*.md
tmp/
```

### 5. Perintah `docker build` & Rincian Flags

**Sintaks Dasar:**

```
docker build [OPTIONS/FLAGS] PATH_BUILD_CONTEXT
```

#### Parameter (Flags) Paling Penting pada `docker build`

* **`-t <nama_image>:<tag>` (**_**Tag**_**):** Memberikan nama dan versi/tag pada _image_ yang dihasilkan (bisa digunakan berkali-kali dalam satu perintah untuk memberi beberapa tag sekaligus).
* **`-f <nama_file>` (**_**File**_**):** Menentukan nama atau lokasi file `Dockerfile` kustom (jika nama filenya bukan `Dockerfile`, misalnya `Dockerfile.prod`).
* **`--no-cache`:** Memaksa Docker membangun seluruh _layer_ dari awal tanpa menggunakan _cache_ sama sekali (berguna saat ingin memastikan pembaruan paket OS terbaru terunduh).
* **`--build-arg <KEY>=<VALUE>`:** Mengirimkan nilai variabel ke instruksi `ARG` di dalam `Dockerfile` saat proses _build_.
* **`--target <nama_stage>`:** Menghentikan proses _build_ pada tahap tertentu dalam _Multi-Stage Dockerfile_ (sangat berguna untuk menjalankan tahap _testing_ atau _development_).
* **`--platform <os/arch>`:** Membangun _image_ untuk arsitektur CPU tertentu (contoh: `--platform linux/amd64` saat membangun dari laptop Mac Apple Silicon ARM64 untuk di-_deploy_ ke server RHEL x86\_64).
* **`--pull`:** Selalu mencoba menarik versi terbaru dari _base image_ pada instruksi `FROM` sebelum memulai _build_.

#### Contoh Kombinasi Populer `docker build`

```
# Build standar dengan nama dan tag versi, menggunakan context direktori saat ini (.)
docker build -t myapp-backend:1.0.0 -t myapp-backend:latest .

# Build menggunakan Dockerfile khusus produksi tanpa cache dan menyuntikkan build-arg
docker build -f Dockerfile.prod \
  --no-cache \
  --build-arg APP_ENV=production \
  -t registry.perusahaan.com/tim-dev/myapp:1.0.0 .

# Build untuk arsitektur server Linux Intel/AMD dari mesin ARM
docker build --platform linux/amd64 -t myapp-linux:1.0.0 .
```

### 6. Manajemen Image, Tagging, & Docker Registry

Untuk mendistribusikan _image_ lokal ke server lain melalui _Docker Registry_ (Docker Hub, Harbor, GitLab Registry, AWS ECR):

1.  **Login ke Registry:**

    ```
    docker login registry.perusahaan.com
    # Atau untuk Docker Hub cukup:
    docker login
    ```
2.  **Memberi Tag Sesuai Format Registry (`docker tag`):** Format standar penamaan registry adalah `[HOST_REGISTRY[:PORT]/][USERNAME_ATAU_PROYEK/]NAMA_IMAGE:TAG`.

    ```
    docker tag myapp-backend:1.0.0 registry.perusahaan.com/divisi-it/myapp-backend:1.0.0
    ```
3.  **Mengunggah Image ke Registry (`docker push`):**

    ```
    docker push registry.perusahaan.com/divisi-it/myapp-backend:1.0.0
    ```
4.  **Menyimpan & Memindahkan Image Secara Offline (`save` & `load`):** Sangat berguna untuk server _air-gapped_ (server produksi di Red Hat / Oracle Linux yang tidak memiliki akses internet ke registry):

    ```
    # Di mesin yang memiliki image (ekspor image menjadi file arsip .tar)
    docker save -o myapp-backend-1.0.0.tar myapp-backend:1.0.0

    # Transfer file .tar ke server target (misal via scp), lalu muat kembali ke Docker lokal
    docker load -i myapp-backend-1.0.0.tar
    ```
5.  **Melihat Riwayat Layer & Ukuran Tiap Instruksi (`docker history`):**

    ```
    docker history myapp-backend:1.0.0
    ```
