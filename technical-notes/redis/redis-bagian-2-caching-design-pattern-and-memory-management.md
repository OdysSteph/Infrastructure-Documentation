# Redis Bagian 2 - Caching Design Pattern & Memory Management

Dokumen ini merupakan bagian kedua dari seri panduan Redis. Pembahasan dirancang secara mendalam mencakup arsitektur pola desain _caching_ di depan database utama (PostgreSQL/MySQL), cara mengatasi tiga masalah kegagalan _cache_ paling kritis di lingkungan produksi (**Cache Stampede**, **Cache Penetration**, dan **Cache Avalanche**), teknik _Distributed Lock_, hingga konfigurasi batas memori (`maxmemory`) dan algoritma penghapusan otomatis (**Eviction Policies**).

### 1. Pola Desain Caching (Caching Strategies)

Dalam arsitektur aplikasi modern, Redis ditempatkan sebagai lapisan memori berkecepatan tinggi di antara aplikasi backend dan database relasional utama untuk menekan latensi dan mengurangi beban CPU/IOPS database.

#### A. Cache-Aside (_Lazy Loading_ — Paling Populer)

Aplikasi bertindak sebagai koordinator utama yang berkomunikasi dengan Redis maupun Database secara terpisah.

* **Alur Pembacaan (**_**Read Flow**_**):**
  1. Aplikasi memeriksa apakah data ada di Redis (`GET product:101`).
  2. **Cache Hit:** Jika ada, Redis langsung mengembalikan data ke aplikasi (selesai dalam $<1\text{ ms}$).
  3. **Cache Miss:** Jika tidak ada, aplikasi melakukan query ke Database utama, menyimpan hasilnya ke Redis dengan batas waktu hidup (`SET product:101 <json> EX 3600`), lalu mengembalikan data ke klien.
* **Alur Pembaruan (**_**Write Flow**_**):**
  1. Aplikasi menulis/memperbarui data langsung ke Database utama.
  2. Aplikasi **menghapus (**_**invalidate**_**)** key lama di Redis (`DEL product:101` atau `UNLINK product:101`) daripada menimpanya. Penghapusan jauh lebih aman daripada pembaruan (_update_) untuk mencegah _race condition_ antar dua proses yang menulis bersamaan.
* **Kelebihan:** Hanya data yang benar-benar diminta pengguna yang masuk ke RAM Redis; jika Redis mati sementara, aplikasi tetap bisa berjalan dengan mengambil data dari Database.
* **Kekurangan:** Permintaan pertama (_initial miss_) selalu sedikit lebih lambat; ada potensi _stale data_ (data usang) jika database diubah dari luar aplikasi tanpa menghapus cache.

#### B. Write-Through

Aplikasi memperlakukan Redis sebagai penyimpanan utama untuk penulisan; setiap kali data ditulis ke Redis, lapisan _cache_ secara sinkron langsung menulisnya juga ke Database utama dalam satu transaksi.

* **Kelebihan:** Data di Redis selalu konsisten 100% dengan Database (_no stale data_).
* **Kekurangan:** Latensi operasi tulis (_write_) menjadi lebih lambat karena harus menunggu dua proses penulisan selesai; sebagian besar data yang ditulis mungkin jarang dibaca kembali (memboroskan RAM).

#### C. Write-Behind (_Write-Back_)

Aplikasi hanya menulis data ke Redis dan langsung mengembalikan respons sukses ke klien. Sebuah proses latar belakang (_asynchronous worker_) akan mengumpulkan perubahan tersebut dan menyimpannya secara berkelompok (_batching_) ke Database setiap beberapa detik.

* **Kelebihan:** Performa tulis (_write throughput_) sangat tinggi (cocok untuk pencatatan metrik, _likes_, atau _view counter_).
* **Kekurangan:** Berisiko kehilangan data jika server Redis mati (_crash_) sebelum data sempat disinkronkan ke Database.

### 2. Tiga Masalah Klasik Caching & Solusinya di Produksi

#### 1. Cache Stampede (_Thundering Herd Problem_)

* **Masalah:** Sebuah key _cache_ yang sangat populer (misalnya halaman utama promo _flash sale_) mencapai waktu kadaluarsa (`TTL` habis). Pada detik yang sama, 10.000 pengguna mengakses halaman tersebut bersamaan. Semuanya mengalami _Cache Miss_ dan serentak menembak query berat ke Database utama hingga Database _down_.
*   **Solusi A — Distributed Mutex Lock (`SET NX PX`):** Hanya izinkan **satu** proses/request pertama yang mendapatkan kunci (_lock_) untuk mengambil data dari Database dan mengisi ulang cache, sementara 9.999 request lainnya menunggu sejenak (_sleep_ 50ms) lalu membaca ulang dari Redis.

    ```
    # 1. Proses worker mencoba mengunci pembuatan cache secara atomik (hanya sukses jika key belum ada, auto-expire 5 detik)
    SET lock:product:101 "worker-uuid-123" NX PX 5000

    # 2. Jika mendapat respons "OK", ambil data dari DB, isi cache, lalu hapus lock secara aman (via Lua Script)
    SET product:101 "<data_json>" EX 3600

    ```
* **Solusi B — Probabilistic Early Expiration (PER):** Memperbarui cache secara acak di latar belakang beberapa detik _sebelum_ `TTL` aslinya benar-benar habis.

#### 2. Cache Penetration

* **Masalah:** Penyerang (atau _bug_ aplikasi) terus-menerus meminta data dengan ID yang **tidak pernah ada** di Database (misal: `GET /api/users/-9999` atau UUID acak jutaan kali). Karena data tidak ada di Database, _cache_ tidak pernah terisi, sehingga setiap serangan selalu menembus langsung ke Database.
*   **Solusi A — Caching Nilai Kosong (**_**Null Caching**_**):** Jika query ke Database mengembalikan hasil kosong (`NULL` / `404`), tetap simpan penanda kosong ke Redis dengan `TTL` singkat (misalnya 60–120 detik):

    ```
    SET user:-9999 "NULL" EX 60

    ```
* **Solusi B — Bloom Filter:** Menggunakan struktur data probabilistik (modul `RedisBloom` dengan perintah `BF.EXISTS`) di depan cache untuk memverifikasi dengan cepat apakah suatu ID mungkin ada di database sebelum melakukan query.

#### 3. Cache Avalanche

* **Masalah:** Ribuan key cache dimuat secara bersamaan saat aplikasi _startup_ dengan nilai `TTL` yang identik (misal semuanya diset `EX 3600`). Tepat 1 jam kemudian, ribuan key tersebut kadaluarsa serentak pada detik yang sama, menyebabkan lonjakan beban ekstrem ke Database.
*   **Solusi — TTL Jitter (Menambahkan Angka Acak pada TTL):** Tambahkan nilai waktu acak (_random jitter_, misalnya antara 1 hingga 300 detik) pada setiap `TTL` saat menyimpan cache agar waktu kadaluarsanya tersebar merata:

    ```
    # Contoh logika di kode aplikasi:
    ttl_dasar = 3600
    jitter = random.randint(1, 300)
    redis.set("product:101", data_json, ex=(ttl_dasar + jitter))

    ```

### 3. Manajemen Memori & Eviction Policies (`redis.conf`)

Karena kapasitas RAM server terbatas, administrator wajib mengatur batas maksimal memori yang boleh digunakan Redis di file konfigurasi `/etc/redis/redis.conf` agar Redis tidak memicu **OOM Killer** kernel Linux.

#### Konfigurasi Dasar Memori di `/etc/redis/redis.conf`

```
# Menetapkan batas maksimal RAM yang boleh digunakan Redis (sisakan ~20-30% RAM server untuk OS & proses fork BGSAVE)
maxmemory 4gb

# Menentukan kebijakan penghapusan key otomatis ketika penggunaan RAM menyentuh batas maxmemory
maxmemory-policy allkeys-lru

# Jumlah sampel key yang diperiksa secara acak oleh algoritma LRU/LFU (default 5; naikkan ke 10 untuk akurasi lebih tinggi)
maxmemory-samples 10

```

#### Memahami 8 Algoritma `maxmemory-policy` (Eviction Policies)

Ketika memori mencapai batas `maxmemory` dan ada perintah penulisan baru (`SET`, `HSET`, `LPUSH`), Redis akan memilih tindakan berdasarkan kebijakan berikut:

| **Kebijakan (maxmemory-policy)** | **Perilaku & Cara Kerja**                                                                                                                                    | **Rekomendasi Penggunaan**                                                                                                                             |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **`noeviction`** _(Default)_     | **Tidak menghapus data apa pun.** Mengembalikan pesan error `(error) OOM command not allowed when used memory > 'maxmemory'` pada setiap operasi tulis baru. | Gunakan **hanya** jika Redis dipakai sebagai _primary database_ / antrean yang datanya haram hilang.                                                   |
| **`allkeys-lru`**                | Menghapus key yang **paling lama tidak diakses** (_Least Recently Used_) dari **seluruh** key yang ada (baik yang punya TTL maupun permanen).                | **Pilihan terbaik & paling umum** saat Redis digunakan murni sebagai _general-purpose cache_.                                                          |
| **`volatile-lru`**               | Menghapus key yang paling lama tidak diakses (_LRU_), tetapi **hanya** dari kelompok key yang memiliki batas `TTL` (`EXPIRE`).                               | Gunakan jika Anda mencampur data cache (punya TTL) dan data sesi/konfigurasi permanen (tanpa TTL) dalam satu instance Redis.                           |
| **`allkeys-lfu`**                | Menghapus key yang **paling jarang diakses frekuensinya** (_Least Frequently Used_) dari seluruh key.                                                        | Sangat efektif jika ada pola akses populer jangka panjang (misal katalog produk _best-seller_ tetap bertahan meski baru-baru ini sempat jeda diakses). |
| **`volatile-lfu`**               | Sama seperti `allkeys-lfu`, tetapi hanya berlaku pada key yang memiliki `TTL`.                                                                               | Alternatif `volatile-lru` untuk beban kerja dengan perbedaan frekuensi akses yang tajam.                                                               |
| **`allkeys-random`**             | Menghapus key secara acak dari seluruh key yang ada.                                                                                                         | Jarang dipakai; hanya jika seluruh key memiliki probabilitas akses yang seragam.                                                                       |
| **`volatile-random`**            | Menghapus key secara acak hanya dari kelompok key yang memiliki `TTL`.                                                                                       | Jarang dipakai.                                                                                                                                        |
| **`volatile-ttl`**               | Menghapus key yang **sisa waktu hidup (`TTL`)-nya paling singkat** (paling cepat akan kadaluarsa).                                                           | Berguna jika aplikasi Anda sudah mengatur prioritas masa berlaku data melalui durasi `TTL`.                                                            |

### 4. Pemantauan & Optimasi Memori (`INFO memory` & `MEMORY USAGE`)

Untuk mengaudit penggunaan RAM dan efisiensi _cache_ di server produksi:

1.  **Melihat Statistik Memori Lengkap:**

    ```
    redis-cli INFO memory

    ```

    _Metrik kritis yang wajib diperhatikan:_

    * `used_memory_human` : Total memori aktual yang dialokasikan oleh data Redis.
    * `used_memory_rss_human` : Total memori fisik (_Resident Set Size_) yang dialokasikan oleh sistem operasi Linux untuk proses Redis.
    * `mem_fragmentation_ratio` : Rasio antara `used_memory_rss` dibagi `used_memory`:
      * **Ideal (`1.0` – `1.5`):** Penggunaan memori sehat dan efisien.
      * **Tinggi (`> 1.5`):** Terjadi **fragmentasi memori** parah di level OS. Aktifkan defragmentasi otomatis dengan `CONFIG SET activedefrag yes`.
      * **Kurang dari `1.0` (`< 1.0`):** Berbahaya! Sebagian memori Redis sudah terdorong masuk ke **Swap disk**, yang akan menghancurkan performa latensi Redis.
2.  **Menghitung Rasio Keberhasilan Cache (**_**Cache Hit Ratio**_**):**

    ```
    redis-cli INFO stats | grep -E "keyspace_hits|keyspace_misses"

    ```

    \$$\text{Hit Ratio} = \frac{\text{keyspace\\\_hits\}}{\text{keyspace\\\_hits} + \text{keyspace\\\_misses\}} \times 100\\%\$$

    _(Target standar di lingkungan produksi yang sehat adalah **di atas 85%–95%**)._
3.  **Memeriksa Ukuran Memori Satu Key Spesifik (dalam Byte):**

    ```
    redis-cli MEMORY USAGE user:1001
    ```
