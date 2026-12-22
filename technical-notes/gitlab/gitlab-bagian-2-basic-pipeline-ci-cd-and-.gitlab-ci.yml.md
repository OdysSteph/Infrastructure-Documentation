# GitLab Bagian 2 - Basic Pipeline CI/CD & .gitlab-ci.yml

Dokumen ini merupakan bagian kedua dari seri panduan GitLab. Pembahasan dirancang secara mendalam mencakup arsitektur kerja **GitLab CI/CD** dan mekanisme komunikasi **GitLab Runner**, perbedaan jenis _Executor_, anatomi lengkap file konfigurasi **`.gitlab-ci.yml`**, manajemen **`artifacts`** vs **`cache`**, eksekusi paralel berkecepatan tinggi menggunakan **`needs` (DAG)**, serta kontrol alur eksekusi menggunakan **`rules`**.

### 1. Arsitektur GitLab CI/CD & Cara Kerja GitLab Runner

GitLab CI/CD bekerja berdasarkan dua komponen utama:

1. **GitLab Server:** Menyimpan kode sumber, membaca file `.gitlab-ci.yml`, menjadwalkan _pipeline_, serta menyimpan log eksekusi dan artefak hasil _build_.
2. **GitLab Runner:** Agen pekerja terpisah (ditulis dalam bahasa Go) yang mengeksekusi perintah-perintah di dalam _job_ CI/CD.

#### Mengapa Arsitektur Runner Sangat Aman? (_Pull-Based Polling_)

Berbeda dengan sistem lama yang mengharuskan server pusat melakukan koneksi SSH masuk ke server _builder_, **GitLab Runner menggunakan mekanisme&#x20;**_**outbound HTTPS polling**_:

* Runner secara berkala menghubungi GitLab Server melalui port `443` (_outbound_) untuk menanyakan: _"Apakah ada job baru yang cocok dengan tag saya?"_.
* Artinya, **server GitLab Runner tidak perlu memiliki IP Publik dan tidak perlu membuka port masuk (**_**inbound firewall**_**) sama sekali**—Runner dapat berjalan dengan aman di balik NAT atau firewall internal kantor.

#### Jenis-Jenis Executor pada GitLab Runner

Saat mendaftarkan Runner, Anda memilih **Executor** yang menentukan lingkungan tempat perintah _job_ dijalankan:

| **Executor**                       | **Cara Kerja & Karakteristik**                                                                                                                                                                                                        | **Rekomendasi Penggunaan**                                                                                 |
| ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| **1. `docker`** _(Paling Populer)_ | Setiap _job_ dijalankan di dalam **container Docker baru yang terisolasi dan bersih**, lalu container dihapus setelah _job_ selesai. Anda bebas menentukan _image_ berbeda per _job_ (misal `node:20`, `golang:1.22`, `python:3.12`). | Standar terbaik untuk hampir seluruh kebutuhan _build_, _unit test_, dan _linting_.                        |
| **2. `kubernetes`**                | Runner terhubung ke API klaster Kubernetes dan menciptakan satu **Pod sementara** untuk mengeksekusi setiap _job_ CI/CD secara _auto-scaling_.                                                                                        | Lingkungan produksi berskala besar yang sudah menggunakan Kubernetes.                                      |
| **3. `shell`**                     | Mengeksekusi perintah langsung menggunakan shell (`bash`) di sistem operasi host tempat `gitlab-runner` terinstal.                                                                                                                    | Tugas administrasi lokal sederhana (tidak terisolasi; perubahan file/paket antar-job bisa saling menimpa). |

### 2. Anatomi File Konfigurasi `.gitlab-ci.yml`

Setiap kali Anda melakukan `git push` atau membuat _Merge Request_, GitLab otomatis mencari file bernama **`.gitlab-ci.yml`** di direktori akar (_root_) repositori Anda.

#### Hierarki Eksekusi: `Pipeline` $\rightarrow$ `Stages` $\rightarrow$ `Jobs`

* **Pipeline:** Satu rangkaian penuh proses CI/CD yang dipicu oleh sebuah _event_ (seperti _push_ atau _MR_).
* **Stages:** Tahapan berurutan di dalam _pipeline_ (misalnya: `lint` $\rightarrow$ `test` $\rightarrow$ `build` $\rightarrow$ `deploy`). Seluruh _job_ pada _stage_ berikutnya hanya akan berjalan jika **semua&#x20;**_**job**_**&#x20;pada&#x20;**_**stage**_**&#x20;sebelumnya berhasil (`passed`)**.
* **Jobs:** Unit pekerjaan terkecil yang berisi perintah shell (`script:`). Seluruh _job_ yang berada di dalam **stage yang sama akan berjalan secara paralel** (jika tersedia cukup Runner).

#### Contoh Struktur Dasar `.gitlab-ci.yml`

```
# Menentukan urutan tahapan pipeline
stages:
  - test
  - build
  - deploy

# Pengaturan default yang berlaku untuk semua job (kecuali ditimpa di dalam job)
default:
  image: node:20-alpine
  tags:
    - docker   # Memilih GitLab Runner yang memiliki tag 'docker'

# Variabel global untuk seluruh pipeline
variables:
  APP_NAME: "backend-service"

# Job 1 (Berjalan paralel dengan Job 2 di stage 'test')
unit-test-job:
  stage: test
  before_script:
    - npm ci
  script:
    - npm run test:unit
  after_script:
    - echo "Pembersihan setelah test selesai (selalu berjalan meski script gagal)"

# Job 2 (Berjalan paralel dengan Job 1 di stage 'test')
lint-code-job:
  stage: test
  script:
    - npm ci
    - npm run lint

# Job 3 (Baru berjalan setelah unit-test-job dan lint-code-job sukses)
build-app-job:
  stage: build
  script:
    - npm ci
    - npm run build
  artifacts:
    paths:
      - dist/
    expire_in: 1 day

# Job 4 (Berjalan di stage terakhir)
deploy-staging-job:
  stage: deploy
  image: alpine:3.20
  script:
    - echo "Men-deploy isi folder dist/ ke server staging..."
    - ls -la dist/

```

### 3. Perbedaan Kritis: `artifacts` vs `cache`

Salah satu kesalahan paling umum dalam menulis `.gitlab-ci.yml` adalah mencampuradukkan fungsi `artifacts` dan `cache`:

| **Aspek**           | **artifacts**                                                                                                                                                                     | **cache**                                                                                                                                                         |
| ------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Tujuan Utama**    | Menyimpan **hasil keluaran&#x20;**_**build**_ (seperti binary kompilasi, folder `dist/`, laporan coverage test) agar dapat diteruskan ke _stage_ berikutnya dan diunduh pengguna. | Menyimpan **dependensi pihak ketiga** (seperti `node_modules/`, `.m2/`, `vendor/`, `.pip/`) agar _pipeline_ berikutnya tidak perlu mengunduh ulang dari internet. |
| **Sifat & Jaminan** | **Wajib tersedia (**_**guaranteed**_**).** Job di _stage_ berikutnya otomatis mengunduh seluruh artefak dari _stage_ sebelumnya.                                                  | **Optimasi (**_**best-effort**_**).** Bisa saja kosong jika cache baru dibersihkan; _job_ harus tetap sanggup mengunduh ulang jika cache tidak ada.               |
| **Cakupan Berbagi** | Antar-_job_ di dalam **satu pipeline yang sama**.                                                                                                                                 | Antar-_pipeline_ yang berbeda pada **branch yang sama** (atau lintas _branch_ dengan kunci sama).                                                                 |

#### Praktik Terbaik Mengonfigurasi `cache` Menggunakan Kunci File Lock (`key: files`)

Agar cache dependensi otomatis diperbarui hanya ketika file `package-lock.json` atau `go.sum` berubah:

```
cache:
  key:
    files:
      - package-lock.json
  paths:
    - node_modules/
  policy: pull-push   # Job mengunduh cache di awal, lalu memperbaruinya di akhir jika ada perubahan

```

_(Tip Performa: Pada job yang hanya membaca dependensi tanpa menginstal paket baru—seperti `lint`—gunakan `policy: pull` agar menghemat waktu unggah ulang cache)._

### 4. Mempercepat Pipeline dengan `needs` (Directed Acyclic Graph / DAG)

Secara default, jika _stage_ `test` memiliki 3 _job_ (misal `lint` 10 detik, `unit-test` 30 detik, dan `integration-test` 5 menit), maka _job_ di _stage_ `build` harus menunggu selama 5 menit penuh hingga semua _job_ selesai.

Dengan kata kunci **`needs`**, Anda dapat memutus ketergantungan kaku antar-_stage_ sehingga sebuah _job_ langsung berjalan seketika setelah _job_ spesifik yang dibutuhkannya selesai:

```
stages:
  - test
  - build

lint-job:
  stage: test
  script:
    - echo "Selesai dalam 10 detik"

integration-test-job:
  stage: test
  script:
    - sleep 300   # Berjalan 5 menit

build-frontend-job:
  stage: build
  # Langsung berjalan di detik ke-11 tanpa perlu menunggu integration-test-job selesai!
  needs:
    - job: lint-job
      artifacts: true
  script:
    - echo "Memulai proses build lebih awal"

```

### 5. Kontrol Alur Eksekusi dengan `rules` & `when`

Kata kunci **`rules`** (pengganti modern untuk `only`/`except`) dievaluasi secara berurutan dari atas ke bawah; aturan pertama yang cocok akan menentukan perilaku _job_.

#### Variabel Bawaan (_Predefined Variables_) yang Sering Digunakan di `rules`:

* `$CI_COMMIT_BRANCH`: Nama _branch_ yang di-_push_ (bernilai kosong jika _pipeline_ dipicu oleh _Merge Request_ atau _Tag_).
* `$CI_COMMIT_TAG`: Nama _tag_ Git jika _pipeline_ dipicu oleh `git push --tags`.
* `$CI_PIPELINE_SOURCE`: Sumber pemicu _pipeline_ (`push`, `merge_request_event`, `schedule`, `web`).
* `$CI_DEFAULT_BRANCH`: Nama _branch_ default proyek (biasanya `main`).

#### Contoh Pola `rules` Sehari-hari di Produksi

```
# Pola 1: Menjalankan job pengujian pada setiap Merge Request dan push ke branch main
test-on-mr-and-main:
  stage: test
  script:
    - npm test
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH

# Pola 2: Hanya menjalankan job jika ada perubahan file di dalam folder 'backend/'
build-backend-only-when-changed:
  stage: build
  script:
    - echo "Membangun ulang backend karena ada perubahan kode..."
  rules:
    - changes:
        - backend/**/*

# Pola 3: Menjalankan deploy ke Produksi secara MANUAL (membutuhkan klik tombol Play di GitLab)
deploy-production:
  stage: deploy
  script:
    - echo "Deploying ke server produksi..."
  rules:
    - if: $CI_COMMIT_BRANCH == "production"
      when: manual
      allow_failure: false   # Menahan status pipeline sebagai 'blocked' hingga tombol manual diklik
```
