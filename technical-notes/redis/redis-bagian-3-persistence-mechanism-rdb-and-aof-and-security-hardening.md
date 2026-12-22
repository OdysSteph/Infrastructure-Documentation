# Redis Bagian 3 - Persistence Mechanism (RDB & AOF) & Security Hardening

Dokumen ini merupakan bagian ketiga dari seri panduan Redis. Pembahasan dirancang secara mendalam mencakup cara menjaga agar data di dalam RAM tidak hilang saat server _restart_ atau mengalami mati listrik melalui mekanisme **RDB (**_**Redis Database Snapshot**_**)**, **AOF (**_**Append-Only File**_**)**, dan **Hybrid Persistence**, langkah-langkah pengamanan tingkat produksi (**Security Hardening**, **ACL**, **TLS**, serta penonaktifan perintah destruktif), hingga konfigurasi _deployment_ Redis yang aman di Docker dan Kubernetes.

### 1. Arsitektur Persistence: Menjaga Data di RAM Tetap Aman di Disk

Secara alami, seluruh data Redis berada di RAM yang bersifat _volatile_. Agar data tetap bertahan (_durable_) setelah server di-reboot, Redis menyediakan dua mekanisme penyimpanan ke disk yang dapat dijalankan secara terpisah maupun digabungkan.

#### A. RDB (_Redis Database_ — Point-in-Time Snapshot)

RDB bekerja dengan cara mengambil potret (_snapshot_) seluruh isi dataset di memori pada interval waktu tertentu dan menyimpannya ke dalam satu file biner terkompresi bernama **`dump.rdb`**.

##### Cara Kerja Internal RDB (`BGSAVE` & _Copy-on-Write_):

1. Ketika syarat waktu/perubahan terpenuhi, proses utama Redis memanggil sistem `fork()` pada kernel Linux untuk menciptakan proses anak (_child process_) di latar belakang (`BGSAVE`).
2. Berkat mekanisme **Copy-on-Write (CoW)** pada kernel Linux, proses anak berbagi halaman memori fisik yang sama dengan proses induk tanpa menggandakan penggunaan RAM, lalu menulis seluruh dataset ke file sementara di disk.
3. Begitu penulisan selesai, file sementara menggantikan `dump.rdb` yang lama secara atomik.

* **Kelebihan RDB:**
  * File `dump.rdb` sangat ringkas dan terkompresi (ideal untuk _disaster recovery_ dan _backup_ harian ke object storage seperti AWS S3 / MinIO).
  * Proses pemulihan (_restart/recovery_) untuk dataset berukuran puluhan GB berjalan **jauh lebih cepat** dibandingkan AOF.
  * Dampak performa terhadap proses utama sangat minim karena seluruh I/O disk dikerjakan oleh _child process_.
* **Kekurangan RDB:**
  * **Berpotensi kehilangan data terbaru** di antara dua jadwal _snapshot_ (misalnya, jika snapshot diatur setiap 5 menit dan server mati pada menit ke-4, maka data 4 menit terakhir akan hilang).
  * Operasi `fork()` dapat menyebabkan jeda (_latency spike_) beberapa milidetik hingga ratusan milidetik jika ukuran dataset di RAM sangat besar (misalnya > 32 GB).

##### Konfigurasi RDB di `/etc/redis/redis.conf`:

```
# Format: save <detik> <minimal_jumlah_perubahan_key>
save 3600 1      # Simpan snapshot jika minimal 1 key berubah dalam 1 jam (3600 detik)
save 300 100     # Simpan snapshot jika minimal 100 key berubah dalam 5 menit (300 detik)
save 60 10000    # Simpan snapshot jika minimal 10.000 key berubah dalam 1 menit

# Menghentikan operasi tulis jika proses background save terakhir gagal (mencegah ketidaksadaran admin saat disk penuh)
stop-writes-on-bgsave-error yes

# Mengompresi string di dalam file RDB menggunakan algoritma LZF
rdbcompression yes

# Menambahkan checksum CRC64 di akhir file untuk mendeteksi korupsi file
rdbchecksum yes

dbfilename dump.rdb
dir /var/lib/redis
```

#### B. AOF (_Append-Only File_ — Write-Ahead Log)

AOF bekerja dengan mencatat **setiap perintah penulisan** (`SET`, `HSET`, `LPUSH`, `DEL`) yang diterima server ke bagian akhir file teks/log bernama **`appendonly.aof`**. Saat Redis di-restart, ia akan memutar ulang (_replay_) seluruh perintah di dalam file AOF untuk membangun kembali kondisi data terakhir di RAM.

##### Tiga Kebijakan Sinkronisasi Disk (`appendfsync`):

Sistem operasi Linux biasanya menahan penulisan file di _OS Page Cache_ sebelum benar-benar menulisnya ke disk fisik. Redis mengontrol hal ini melalui `appendfsync`:

1. **`appendfsync always`:** Melakukan `fsync()` ke disk pada **setiap satu perintah tulis**. Paling aman (0 kehilangan data), tetapi sangat lambat karena terbatas oleh kecepatan IOPS disk.
2. **`appendfsync everysec`** _**(Rekomendasi Standar Produksi)**_**:** Menulis ke buffer OS secara langsung dan melakukan `fsync()` ke disk **setiap 1 detik sekali** di _background thread_. Performa hampir secepat RDB, dengan risiko kehilangan data maksimal hanya **1 detik** saat listrik padam mendadak.
3. **`appendfsync no`:** Menyerahkan sepenuhnya kapan data ditulis ke disk kepada kernel Linux (biasanya setiap \~30 detik). Paling cepat, tetapi paling berisiko kehilangan data.

##### Mekanisme AOF Rewrite (`BGREWRITEAOF`):

Seiring waktu, file AOF akan membengkak karena mencatat riwayat perintah yang sudah usang (misalnya melakukan `INCR counter` 1 juta kali tercatat sebagai 1 juta baris perintah). Redis secara otomatis menjalankan **`BGREWRITEAOF`** di latar belakang untuk memadatkan file AOF menjadi kumpulan perintah seminimal mungkin yang menghasilkan _state_ akhir yang sama (misal cukup 1 baris `SET counter 1000000`).

#### C. Hybrid Persistence (RDB + AOF — Best Practice Redis 4.0+)

Menggabungkan kecepatan _recovery_ RDB dengan durabilitas tinggi AOF. Ketika fitur ini diaktifkan (`aof-use-rdb-preamble yes`), saat Redis melakukan _AOF Rewrite_, bagian awal file AOF ditulis dalam format biner **RDB**, diikuti oleh catatan perintah terbaru setelahnya dalam format **AOF**.

##### Konfigurasi Optimal Hybrid Persistence di `/etc/redis/redis.conf`:

```
appendonly yes
appendfilename "appendonly.aof"
appenddirname "appendonlydir"        # Redis 7.0+ menggunakan Multi-Part AOF di dalam direktori khusus

appendfsync everysec
no-appendfsync-on-rewrite no

# Memicu AOF rewrite otomatis jika ukuran file tumbuh 100% dari ukuran rewrite terakhir dan minimal 64MB
auto-aof-rewrite-percentage 100
auto-aof-rewrite-min-size 64mb

# Mengaktifkan mode Hybrid (RDB Preamble di dalam AOF)
aof-use-rdb-preamble yes
```

#### Perintah Manual Manajemen Persistence & Backup:

```
redis-cli BGSAVE            # Memicu pembuatan snapshot RDB di latar belakang secara manual
redis-cli LASTSAVE          # Menampilkan Unix Timestamp kapan terakhir kali snapshot RDB berhasil disimpan
redis-cli BGREWRITEAOF      # Memicu pemadatan/penulisan ulang file AOF di latar belakang
```

### 2. Security Hardening Redis di Lingkungan Produksi

Secara historis, ribuan server Redis di internet diretas (_ransomware_ atau penanaman SSH key melalui `CONFIG SET dir /root/.ssh`) karena administrator membiarkan port `6379` terbuka tanpa autentikasi.

#### Langkah 1: Mengikat Interface Jaringan (`bind`) & `protected-mode`

Di file `/etc/redis/redis.conf`:

```
# JANGAN PERNAH menggunakan 'bind 0.0.0.0' pada server yang memiliki IP publik langsung!
# Ikat hanya pada localhost dan IP jaringan internal/VPN server
bind 127.0.0.1 10.10.1.20

# Mengaktifkan protected-mode sebagai lapisan pengaman kedua
protected-mode yes
```

#### Langkah 2: Autentikasi Kata Sandi Kuat (`requirepass`)

Tetapkan kata sandi yang sangat panjang dan acak (minimal 32 karakter) karena Redis mampu memproses ratusan ribu percobaan autentikasi per detik (_brute-force_ sangat cepat jika kata sandi lemah):

```
requirepass "v9K#mP2$xL8@qR5!wZ7&nB4*cJ6^tY1"
```

#### Langkah 3: Manajemen Hak Akses Granular dengan ACL (Redis 6.0+)

Daripada memberikan akses penuh (`default` user) ke semua aplikasi, buat akun **ACL (**_**Access Control List**_**)** terpisah untuk setiap aplikasi dengan prinsip _Least Privilege_.

##### Sintaks Aturan ACL:

* `on` / `off` : Mengaktifkan atau menonaktifkan user.
* `>password` : Menetapkan kata sandi untuk user.
* `~pola_key:*` : Membatasi user hanya boleh mengakses key dengan awalan tertentu (`~*` = semua key).
* `+@kategori` / `-@kategori` / `+perintah` / `-perintah` : Mengizinkan atau melarang kategori/perintah spesifik (misal `-@dangerous`, `-FLUSHALL`, `+GET`, `+SET`).

##### Contoh Penerapan ACL via `redis-cli` & Simpan Permanen:

```
# 1. Membuat user 'app_backend' yang hanya boleh membaca/menulis key berawalan 'app:' dan dilarang menjalankan perintah berbahaya
redis-cli ACL SETUSER app_backend on ">PassBackendKuat2026!" "~app:*" "+@read" "+@write" "-@dangerous"

# 2. Membuat user 'monitoring_agent' yang hanya boleh menjalankan perintah INFO dan PING
redis-cli ACL SETUSER monitoring_agent on ">PassMonitor2026!" "+INFO" "+PING"

# 3. Melihat daftar seluruh user ACL yang aktif
redis-cli ACL LIST

# 4. Wajib: Menyimpan konfigurasi ACL ke disk (aclfile) agar tidak hilang saat Redis restart
redis-cli ACL SAVE
```

_(Pastikan direktif `aclfile /etc/redis/users.acl` aktif di `/etc/redis/redis.conf` dengan izin file `600` milik user `redis`)._

#### Langkah 4: Menyembunyikan / Menonaktifkan Perintah Destruktif

Jika tidak menggunakan ACL penuh, nonaktifkan perintah berbahaya di `/etc/redis/redis.conf` dengan me-rename-nya menjadi string kosong `""`:

```
rename-command FLUSHALL ""
rename-command FLUSHDB ""
rename-command DEBUG ""
rename-command CONFIG "CONFIG_9a8f7e6d"
```

#### Langkah 5: Enkripsi Lalu Lintas Jaringan dengan TLS/SSL

Jika koneksi antara aplikasi dan Redis melewati jaringan antar-datacenter atau _public cloud_, aktifkan enkripsi TLS di `/etc/redis/redis.conf`:

```
port 0                      # Mematikan port TCP non-enkripsi (6379)
tls-port 6379               # Mengaktifkan enkripsi TLS pada port 6379
tls-cert-file /etc/redis/tls/redis.crt
tls-key-file /etc/redis/tls/redis.key
tls-ca-cert-file /etc/redis/tls/ca.crt
tls-protocols "TLSv1.2 TLSv1.3"
```

### 3. Menjalankan Redis Secara Aman di Docker & Kubernetes

#### A. Contoh `docker-compose.yml` Redis Siap Produksi (RHEL / Oracle Linux 9)

Menggunakan _custom_ `redis.conf` dan _Named Volume_ untuk menyimpan data AOF + RDB secara permanen:

```
services:
  redis:
    image: redis:7.4-alpine
    container_name: prod-redis
    restart: unless-stopped
    command: ["redis-server", "/usr/local/etc/redis/redis.conf"]
    ports:
      # Hanya mengikat port ke localhost host agar tidak terekspos ke jaringan publik
      - "127.0.0.1:6379:6379"
    volumes:
      - ./redis.conf:/usr/local/etc/redis/redis.conf:ro,Z
      - redis_data:/data
    sysctls:
      - net.core.somaxconn=1024
    healthcheck:
      test: ["CMD", "redis-cli", "-a", "${REDIS_PASSWORD}", "ping"]
      interval: 10s
      timeout: 5s
      retries: 3

volumes:
  redis_data:
```

#### B. Contoh Manifest Kubernetes (`StatefulSet` + `Secret`)

Untuk _deployment_ Redis di Kubernetes yang membutuhkan penyimpanan persisten:

```
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: redis-master
spec:
  serviceName: "redis-service"
  replicas: 1
  selector:
    matchLabels:
      app: redis
  template:
    metadata:
      labels:
        app: redis
    spec:
      containers:
        - name: redis
          image: redis:7.4-alpine
          command:
            - redis-server
            - "--appendonly"
            - "yes"
            - "--requirepass"
            - "$(REDIS_PASSWORD)"
          env:
            - name: REDIS_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: redis-secret
                  key: password
          ports:
            - containerPort: 6379
          volumeMounts:
            - name: redis-storage
              mountPath: /data
  volumeClaimTemplates:
    - metadata:
        name: redis-storage
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 10Gi
```
