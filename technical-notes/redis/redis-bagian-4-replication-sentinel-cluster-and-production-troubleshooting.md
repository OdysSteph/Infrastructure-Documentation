# Redis Bagian 4 - Replication, Sentinel, Cluster, & Production Troubleshooting

Dokumen ini merupakan bagian terakhir dari seri panduan Redis. Pembahasan dirancang secara mendalam mencakup arsitektur ketersediaan tinggi (_High Availability_) melalui **Master-Replica Replication**, pemulihan kegagalan otomatis (_Automatic Failover_) menggunakan **Redis Sentinel**, penskalaan horizontal (_Sharding_) dengan **Redis Cluster**, serta panduan sistematis mendiagnosis lonjakan latensi dan masalah performa di lingkungan produksi.

### 1. Arsitektur Replication (Master-Replica)

Secara default, satu instance Redis merupakan _Single Point of Failure_ dan kapasitas pembacaannya (_read throughput_) terbatas pada satu _thread_ CPU. **Redis Replication** memungkinkan satu server **Master (Primary)** menyalin seluruh datanya secara asinkron ke satu atau lebih server **Replica (Slave)**.

#### Cara Kerja Internal Sinkronisasi Data:

1. **Full Resynchronization (`PSYNC`):** Saat sebuah _Replica_ baru pertama kali terhubung ke _Master_, _Master_ menjalankan proses `BGSAVE` untuk membuat file `dump.rdb` di latar belakang sekaligus menampung semua perintah tulis baru di dalam _Replication Backlog Buffer_. Setelah snapshot selesai, file RDB dikirimkan ke _Replica_, dimuat ke RAM, dan perintah di buffer dialirkan.
2. **Partial Resynchronization & Command Streaming:** Setelah sinkronisasi awal selesai, setiap kali _Master_ menerima perintah tulis (`SET`, `HSET`, `DEL`), _Master_ langsung mengalirkan (_stream_) perintah tersebut ke seluruh _Replica_ secara _real-time_.
3. **Read-Only Replicas:** Secara default (`replica-read-only yes`), _Replica_ hanya melayani operasi baca (`GET`, `HGET`, `ZRANGE`) untuk membagi beban aplikasi (_Read Scaling_), sementara seluruh operasi tulis wajib diarahkan ke _Master_.

#### Konfigurasi Replication

Pada server **Replica** (`/etc/redis/redis.conf`):

```
# Menentukan alamat IP dan Port server Master
replicaof 10.10.1.20 6379

# Kata sandi autentikasi untuk terhubung ke server Master
masterauth "v9K#mP2$xL8@qR5!wZ7&nB4*cJ6^tY1"

# Mencegah Replica melayani operasi tulis secara langsung
replica-read-only yes

# Jika koneksi ke Master terputus, Replica tetap melayani data baca yang ada (stale data)
replica-serve-stale-data yes


```

_(Catatan: Pada server **Master**, pastikan `requirepass` dikonfigurasi dengan kata sandi yang sama dan `bind` mengizinkan IP dari server Replica)._

**Memeriksa Status Replication (`INFO replication`):**

```
redis-cli INFO replication
# Pada Master akan terlihat: role:master, connected_slaves:2, slave0:ip=10.10.1.21,state=online...
# Pada Replica akan terlihat: role:slave, master_link_status:up


```

### 2. Redis Sentinel (High Availability & Automatic Failover)

Replication saja belum cukup untuk menjamin _High Availability_ karena jika server _Master_ mati, _Replica_ tidak akan otomatis naik pangkat menjadi _Master_ baru. **Redis Sentinel** adalah sistem terdistribusi yang memantau kesehatan instance _Master_ dan _Replica_ serta melakukan **Automatic Failover**.

#### Empat Tugas Utama Redis Sentinel:

1. **Monitoring:** Terus memeriksa apakah _Master_ dan _Replica_ merespons perintah `PING` sesuai jadwal.
2. **Notification:** Mengirimkan peringatan melalui API/skrip eksternal jika terjadi kegagalan node.
3. **Automatic Failover:** Jika _Master_ mati, Sentinel memilih salah satu _Replica_ terbaik, mempromosikannya menjadi _Master_ baru, dan mengarahkan ulang _Replica_ lainnya agar menyinkronkan data dari _Master_ baru tersebut.
4. **Configuration Provider:** Bertindak sebagai sumber informasi bagi klien/aplikasi (_Service Discovery_) untuk menanyakan siapa alamat IP _Master_ yang aktif saat ini.

#### Konsep Quorum & Split-Brain Prevention

* Redis Sentinel **wajib dijalankan minimal sebanyak 3 node** (atau jumlah ganjil: 3, 5, 7) di server terpisah untuk mencegah kondisi _Split-Brain_ (dua server menganggap dirinya Master secara bersamaan).
* **SDOWN (**_**Subjectively Down**_**):** Satu node Sentinel mendeteksi bahwa _Master_ tidak merespons `PING` melewati batas `down-after-milliseconds`.
* **ODOWN (**_**Objectively Down**_**):** Sejumlah node Sentinel (minimal sesuai angka **`quorum`**, biasanya `2` pada klaster 3 Sentinel) sepakat bahwa _Master_ benar-benar mati, sehingga proses _Failover_ resmi dimulai.

#### Contoh Konfigurasi `/etc/redis/sentinel.conf` (Port Default `26379`)

```
port 26379
daemonize yes
pidfile /var/run/redis-sentinel.pid
logfile /var/log/redis/sentinel.log
dir /tmp

# Memantau master bernama 'mymaster' di IP 10.10.1.20:6379 dengan quorum = 2
sentinel monitor mymaster 10.10.1.20 6379 2

# Kata sandi untuk terhubung ke Master dan Replica
sentinel auth-pass mymaster "v9K#mP2$xL8@qR5!wZ7&nB4*cJ6^tY1"

# Waktu tunggu (milidetik) sebelum Master dianggap tidak merespons (5 detik)
sentinel down-after-milliseconds mymaster 5000

# Jumlah Replica yang melakukan sinkronisasi ulang secara bersamaan setelah failover
sentinel parallel-syncs mymaster 1

# Batas waktu maksimal proses failover (3 menit)
sentinel failover-timeout mymaster 180000


```

**Menjalankan & Memeriksa Status Sentinel:**

```
sudo systemctl enable --now redis-sentinel
redis-cli -p 26379 SENTINEL master mymaster
redis-cli -p 26379 SENTINEL replicas mymaster


```

### 3. Redis Cluster (Horizontal Scaling & Sharding)

Ketika ukuran dataset melampaui kapasitas RAM satu server fisik (misalnya butuh 256 GB RAM) atau beban tulis (_write throughput_) melebihi kapasitas satu CPU, Anda membutuhkan **Redis Cluster**.

#### Cara Kerja Sharding dengan 16.384 Hash Slots

* Redis Cluster membagi seluruh ruang kunci (_keyspace_) menjadi **16.384 Hash Slots** (`0` sampai `16383`).
*   Setiap kali Anda menyimpan sebuah key, Redis menghitung lokasi slot-nya menggunakan algoritma **CRC16**:

    \$$\text{Hash Slot} = \text{CRC16}(\text{key}) \pmod{16384}\$$
* Slot tersebut didistribusikan secara merata ke beberapa node _Master_ (contoh pada klaster minimal 6 node = 3 Master + 3 Replica):
  * **Master A:** Memegang slot `0 – 5460` (dibackup oleh Replica A1)
  * **Master B:** Memegang slot `5461 – 10922` (dibackup oleh Replica B1)
  * **Master C:** Memegang slot `10923 – 16383` (dibackup oleh Replica C1)

#### Trik Hash Tags `{...}` untuk Operasi Multi-Key di Cluster

Pada Redis Cluster, perintah yang melibatkan banyak key sekaligus (seperti `MGET`, `SINTER`, atau transaksi `MULTI/EXEC`) akan gagal dengan error `CROSSSLOT Keys in request don't hash to the same slot` jika key-key tersebut berada di node Master yang berbeda.

Untuk memaksa beberapa key disimpan di **slot dan node yang sama**, apit bagian kunci yang sama dengan kurung kurawal `{...}`:

```
# Ketiga key ini dijamin masuk ke Hash Slot yang sama karena Redis hanya menghitung hash dari string 'user:1001'
SET {user:1001}:profile "Andi"
SET {user:1001}:balance "500000"
MGET {user:1001}:profile {user:1001}:balance


```

### 4. Playbook Troubleshooting Performa & Latensi Produksi

Karena Redis beroperasi di satu _thread_ utama, satu operasi lambat saja dapat menahan antrean ribuan perintah klien lainnya dan menyebabkan _timeout_ berantai di aplikasi.

#### 1. Memeriksa Perintah Lambat (`SLOWLOG`)

Redis mencatat setiap perintah yang waktu eksekusinya melebihi batas tertentu (default `10.000` mikrodetik = `10 ms`, diatur via `slowlog-log-slower-than`).

```
# Menampilkan 10 perintah paling lambat terakhir (durasi ditampilkan dalam mikrodetik)
redis-cli SLOWLOG GET 10

# Melihat total jumlah perintah lambat yang pernah tercatat
redis-cli SLOWLOG LEN

# Mengosongkan catatan slowlog setelah selesai investigasi
redis-cli SLOWLOG RESET


```

_Penyebab umum muncul di Slowlog:_ Penggunaan perintah kompleksitas $O(N)$ pada dataset besar seperti `KEYS *`, `SMEMBERS` / `HGETALL` pada key berisi ratusan ribu item, atau `DEL` pada key raksasa (ganti dengan `UNLINK`).

#### 2. Mengukur Latensi Jaringan & Sistem (`--latency` & `--intrinsic-latency`)

```
# 1. Mengukur waktu respons bolak-balik (RTT) dari klien ke server Redis secara real-time
redis-cli --latency

# 2. Mengukur latensi murni kernel/CPU server lokal tanpa faktor jaringan (jalankan di server Redis selama 10 detik)
redis-cli --intrinsic-latency 10


```

#### 3. Mendeteksi Big Keys (`--bigkeys` & `--memkeys`)

Key yang menyimpan jutaan elemen (misalnya satu _List_ atau _Hash_ berukuran 500 MB) sering menjadi penyebab lonjakan latensi dan ketidakseimbangan memori di klaster:

```
# Memindai seluruh database dengan perintah SCAN secara aman untuk mencari key terbesar per tipe data
redis-cli --bigkeys

# Menghitung konsumsi byte memori aktual untuk key terbesar (Redis 7+)
redis-cli --memkeys


```

#### 4. Memantau Aliran Perintah Secara Langsung (`MONITOR`)

Menampilkan setiap perintah yang masuk ke server Redis secara _real-time_:

```
redis-cli MONITOR


```

> **Peringatan Keras Produksi:** Perintah `MONITOR` memotong kapasitas _throughput_ Redis hingga **50% lebih lambat** selama dijalankan! Gunakan hanya selama beberapa detik untuk _debugging_ darurat, lalu segera tekan `Ctrl+C`.

#### 5. Checklist Cepat Saat Aplikasi Mengalami Error Koneksi Redis

* **`READONLY You can't write against a read only replica`:** Aplikasi Anda terhubung ke alamat IP server _Replica_ (bukan _Master_), atau baru saja terjadi _failover_ Sentinel dan library klien aplikasi belum memperbarui koneksi ke _Master_ yang baru.
* **`LOADING Redis is loading the dataset in memory`:** Server Redis baru saja di-restart dan sedang memuat file `dump.rdb` atau `appendonly.aof` berukuran besar ke RAM.
* **`OOM command not allowed when used memory > 'maxmemory'`:** RAM Redis sudah penuh 100% sesuai batas `maxmemory` dan kebijakan eviction diatur ke `noeviction`. Periksa penggunaan memori dengan `INFO memory` atau ubah kebijakan ke `allkeys-lru`.
* **`MISCONF Redis is configured to save RDB snapshots, but it is currently not able to persist on disk`:** Proses `BGSAVE` gagal (hampir selalu disebabkan oleh **partisi disk `/var/lib/redis` penuh 100%** atau masalah _permission_ direktori). Segera bebaskan ruang disk server!
