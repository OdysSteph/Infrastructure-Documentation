# Redis Bagian 1 - Introduction, Internal Architecture, & Core Data Structure

Dokumen ini merupakan bagian pertama dari seri panduan Redis (_Remote Dictionary Server_). Pembahasan dirancang secara mendalam mencakup arsitektur internal _in-memory_, alasan mengapa model _single-threaded_ Redis mampu memproses ratusan ribu operasi per detik, langkah instalasi dan optimasi kernel pada Red Hat / Oracle Linux 9, penggunaan `redis-cli` beserta _flags_-nya, manajemen kunci (_keyspace_ & _TTL_), hingga rincian 5 struktur data inti beserta kompleksitas waktu (_Big-O_) dan studi kasus penerapannya di dunia nyata.

### 1. Apa Itu Redis dan Bagaimana Cara Kerjanya?

**Redis** adalah penyimpanan struktur data di dalam memori (_in-memory data structure store_) berbasis _key-value_ yang bersifat _open-source_. Redis digunakan secara luas sebagai **Database**, **Cache**, **Message Broker**, dan **Streaming Engine** dengan waktu respons di bawah milidetik (_sub-millisecond latency_).

#### Mengapa Redis Sangat Cepat?

1. **Penyimpanan Utama di RAM (**_**In-Memory**_**):** Berbeda dengan database relasional (PostgreSQL/MySQL) yang membaca/menulis data ke disk (SSD/NVMe) menggunakan struktur B-Tree, Redis menyimpan seluruh dataset langsung di **RAM**. Akses RAM jauh lebih cepat (hitungan nanodetik) dibandingkan akses disk (hitungan mikrodetik hingga milidetik).
2. **Arsitektur Single-Threaded dengan I/O Multiplexing (`epoll`):**
   * Eksekusi perintah utama di Redis berjalan pada **satu&#x20;**_**thread**_**&#x20;tunggal**. Karena tidak ada banyak _thread_ yang memperebutkan data yang sama secara bersamaan, Redis terbebas dari _overhead_ **Lock Contention** (_mutex/locks_) dan **CPU Context Switching**.
   * Untuk menangani puluhan ribu koneksi jaringan klien secara bersamaan pada satu _thread_, Redis menggunakan mekanisme **I/O Multiplexing** tingkat kernel Linux (`epoll`), mirip dengan arsitektur _event loop_ pada Nginx.
   * _(Catatan: Pada Redis versi 6 ke atas, Redis menambahkan Multi-Threaded I/O khusus untuk membaca/menulis soket jaringan dan menghapus file besar di latar belakang, sementara eksekusi logika struktur data tetap single-threaded dan atomik)._
3. **Struktur Data Teroptimasi di Tingkat Memori:** Redis tidak sekadar menyimpan string mentah; ia menyimpan struktur data tingkat tinggi (seperti _Hash Table_, _Skip List_, _Quicklist_) dengan pengkodean memori yang sangat efisien.

### 2. Instalasi & Optimasi Kernel di Red Hat / Oracle Linux 9

#### A. Langkah Instalasi Redis

1.  **Instal paket Redis dari repositori resmi:**

    ```
    sudo dnf install -y redis

    ```
2.  **Aktifkan dan jalankan layanan Redis:**

    ```
    sudo systemctl enable --now redis

    ```
3.  **Buka port default Redis (`6379`) di Firewalld** _(hanya jika akan diakses dari server aplikasi lain di jaringan internal; jangan pernah membuka port 6379 ke internet publik!)_:

    ```
    sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="10.10.1.0/24" port protocol="tcp" port="6379" accept'
    sudo firewall-cmd --reload

    ```
4.  **Verifikasi layanan:**

    ```
    redis-cli ping
    # Output yang diharapkan: PONG

    ```

#### B. Optimasi Parameter Kernel Linux untuk Produksi (Wajib di RHEL / OL9)

Agar Redis tidak mengalami lonjakan latensi atau gagal melakukan _background save_ (`BGSAVE`) saat memori terpakai tinggi, terapkan dua pengaturan kernel berikut:

1.  **Aktifkan `vm.overcommit_memory = 1`:** Mencegah kernel Linux menolak proses `fork()` yang dilakukan Redis saat menyimpan _snapshot_ ke disk ketika penggunaan RAM sudah di atas 50%.

    ```
    echo "vm.overcommit_memory = 1" | sudo tee -a /etc/sysctl.d/99-redis.conf
    sudo sysctl -p /etc/sysctl.d/99-redis.conf

    ```
2.  **Nonaktifkan Transparent Huge Pages (THP):** Fitur THP pada kernel Linux sering menyebabkan _latency spike_ (jeda beberapa ratus milidetik) pada proses _fork_ Redis.

    ```
    echo never | sudo tee /sys/kernel/mm/transparent_hugepage/enabled

    ```

### 3. Penggunaan `redis-cli` & Rincian Flags Penting

`redis-cli` adalah antarmuka baris perintah resmi untuk berinteraksi dengan server Redis.

#### Parameter (Flags) Paling Penting pada `redis-cli`

* **`-h <hostname/IP>`:** Menentukan alamat host server Redis (default: `127.0.0.1`).
* **`-p <port>`:** Menentukan nomor port Redis (default: `6379`).
* **`-a <password>`:** Mengirimkan kata sandi autentikasi langsung saat koneksi (untuk keamanan lebih baik di produksi, gunakan variabel lingkungan `REDISCLI_AUTH="password"` agar tidak tercatat di `history` bash).
* **`--user <username>`:** Menentukan username ACL saat login (Redis 6+).
* **`-n <nomor_db>`:** Memilih indeks database logis Redis (default: `0`, tersedia `0` sampai `15`).
* **`--tls`:** Menghubungkan ke server Redis menggunakan enkripsi TLS/SSL.
* **`--stat`:** Menampilkan statistik _real-time_ per detik (jumlah _keys_, penggunaan memori, jumlah klien terhubung, dan _requests per second_).
* **`--bigkeys`:** Memindai seluruh _keyspace_ secara aman menggunakan `SCAN` untuk menemukan kunci-kunci mana yang memakan memori paling besar.
* **`--latency`:** Mengukur latensi waktu respons rata-rata/maksimal server Redis secara berkelanjutan.
* **`--scan --pattern "<pola>"`:** Mencari daftar kunci sesuai pola (misal `user:*`) tanpa memblokir server.

#### Contoh Penggunaan `redis-cli`

```
# Koneksi ke server remote menggunakan environment variable password
REDISCLI_AUTH='RahasiaRedis2026!' redis-cli -h 10.10.1.20 -p 6379

# Memantau metrik performa & jumlah request per detik secara live
redis-cli --stat

# Mencari semua key dengan awalan 'session:' tanpa memblokir server produksi
redis-cli --scan --pattern "session:*"

```

### 4. Manajemen Keyspace & TTL (_Time-To-Live_)

Setiap data di Redis diidentifikasi oleh sebuah **Key** (berupa _binary-safe string_). Konvensi penamaan standar di industri menggunakan tanda titik dua (`:`) sebagai pemisah hierarki, contoh: `user:1001:profile` atau `order:2026:9981`.

#### Perintah Manajemen Key & Kadaluarsa (Expiration)

* **`EXPIRE <key> <detik>`:** Mengatur batas waktu hidup (_TTL_) pada suatu key dalam satuan detik. Begitu waktu habis, Redis otomatis menghapus key tersebut.
* **`PEXPIRE <key> <milidetik>`:** Sama seperti `EXPIRE`, tetapi dalam satuan milidetik.
* **`TTL <key>` / `PTTL <key>`:** Mengecek sisa waktu hidup suatu key:
  * Angka positif (`>= 0`): Sisa waktu hidup dalam detik/milidetik.
  * **`-1`:** Key ada di Redis, tetapi **tidak memiliki batas waktu kadaluarsa** (permanen).
  * **`-2`:** Key sudah kadaluarsa atau tidak ditemukan di Redis.
* **`PERSIST <key>`:** Menghapus status _expiration_ pada key sehingga key menjadi permanen kembali (`TTL` menjadi `-1`).
* **`EXISTS <key>`:** Mengecek keberadaan key (`1` jika ada, `0` jika tidak).
* **`TYPE <key>`:** Melihat tipe struktur data yang tersimpan pada key tersebut (`string`, `hash`, `list`, `set`, `zset`).
* **`DEL <key1> <key2>`:** Menghapus satu atau beberapa key secara sinkron (_blocking_ — dapat menyebabkan jeda sesaat jika key berisi jutaan elemen).
* **`UNLINK <key1> <key2>`:** Menghapus key secara **asinkron (**_**non-blocking**_**)** — langsung memutus referensi key dari memori utama dan membebaskan alokasi memorinya di _background thread_. **Selalu gunakan `UNLINK` untuk menghapus key berukuran besar!**
* **`SCAN <cursor> MATCH <pola> COUNT <jumlah>`:** Mengiterasi daftar key secara bertahap per _batch_ tanpa mengunci server. _(Peringatan: **Jangan pernah** menjalankan perintah `KEYS *` di lingkungan produksi karena perintah tersebut memblokir seluruh eksekusi Redis hingga pemindaian jutaan key selesai!)_

### 5. Lima Struktur Data Inti Redis & Studi Kasus

#### A. Strings (Tipe Dasar & Atomic Counters)

Menyimpan teks, angka (_integer/float_), atau data biner ter serialisasi (seperti JSON string) hingga ukuran maksimal **512 MB** per key.

* **Perintah Utama:**
  * `SET <key> <value> [EX <detik>] [NX|XX]` : Menyimpan nilai. Flag `EX` langsung mengatur TTL secara atomik; `NX` (_Not Exists_) hanya menyimpan jika key belum ada (dasar dari _Distributed Lock_); `XX` hanya menimpa jika key sudah ada.
  * `GET <key>` : Mengambil nilai.
  * `MSET <k1> <v1> <k2> <v2>` & `MGET <k1> <k2>` : Menyimpan atau mengambil banyak key sekaligus dalam satu _round-trip_ jaringan (menghemat latensi).
  * `INCR <key>`, `DECR <key>`, `INCRBY <key> <angka>` : Operasi penambahan/pengurangan angka secara **atomik** ($O(1)$).
* **Studi Kasus & Contoh:**
  *   _Caching JSON & Atomic Counter (Jumlah Views Artikel):_

      ```
      SET article:501:cache '{"title":"Panduan Redis","author":"Budi"}' EX 3600
      GET article:501:cache

      INCR article:501:views
      INCRBY article:501:views 10

      ```

#### B. Hashes (Objek / Kamus Field-Value)

Kumpulan pasangan _field-value_ di dalam satu key. Sangat efisien untuk merepresentasikan objek (seperti profil pengguna atau sesi login) karena Anda dapat membaca atau mengubah satu _field_ spesifik tanpa harus mengambil dan mem-parsing seluruh objek JSON.

* **Perintah Utama (**$O(1)$ **per field):**
  * `HSET <key> <field1> <val1> [<field2> <val2> ...]` : Menyimpan satu atau beberapa field di dalam hash.
  * `HGET <key> <field>` : Mengambil nilai satu field spesifik.
  * `HMGET <key> <field1> <field2>` : Mengambil beberapa field sekaligus.
  * `HGETALL <key>` : Mengambil seluruh field dan nilainya di dalam hash.
  * `HINCRBY <key> <field> <angka>` : Menambah nilai angka pada field tertentu secara atomik.
  * `HDEL <key> <field>` : Menghapus satu field dari dalam hash.
* **Studi Kasus & Contoh:**
  *   _Menyimpan Data Sesi Pengguna (User Session / Shopping Cart):_

      ```
      HSET user:1001 name "Andi Pratama" role "admin" login_count 1
      HGET user:1001 role
      HINCRBY user:1001 login_count 1
      HGETALL user:1001
      EXPIRE user:1001 86400

      ```

#### C. Lists (Linked List / Antrean Tugas)

Kumpulan elemen string yang terurut berdasarkan urutan penyisipan (_insertion order_). Diimplementasikan menggunakan struktur _Quicklist_ sehingga sangat cepat ($O(1)$) untuk menambah atau mengambil elemen dari ujung kiri (_head_) maupun ujung kanan (_tail_).

* **Perintah Utama:**
  * `LPUSH <key> <val1> [<val2>...]` / `RPUSH <key> <val1> [<val2>...]` : Memasukkan elemen ke ujung kiri / kanan list.
  * `LPOP <key>` / `RPOP <key>` : Mengambil sekaligus menghapus elemen paling kiri / kanan.
  * `BRPOP <key> <timeout_detik>` / `BLPOP` : _Blocking Pop_ — menunggu secara efisien jika list kosong sampai ada data baru masuk (dasar dari _Worker Queue_).
  * `LRANGE <key> <start> <stop>` : Membaca rentang elemen tanpa menghapusnya (`LRANGE mylist 0 -1` menampilkan seluruh isi list; `0 9` menampilkan 10 elemen pertama).
  * `LLEN <key>` : Menghitung total elemen di dalam list ($O(1)$).
  * `LTRIM <key> <start> <stop>` : Memangkas list agar hanya menyisakan rentang indeks tertentu (cocok untuk menyimpan _timeline_ atau log terbaru dengan ukuran tetap).
* **Studi Kasus & Contoh:**
  *   _Antrean Pengiriman Email Latar Belakang (Producer-Consumer Queue):_

      ```
      # Producer (Aplikasi Web) mendorong tugas ke kiri antrean
      LPUSH queue:emails '{"to":"user@domain.com","subject":"Reset Password"}'
      LPUSH queue:emails '{"to":"budi@domain.com","subject":"Invoice #102"}'

      # Worker (Konsumen) mengambil tugas tertua dari kanan secara blocking (tunggu maks 30 detik)
      BRPOP queue:emails 30

      ```

#### D. Sets (Kumpulan Elemen Unik Tanpa Urutan)

Kumpulan string yang **tidak berurutan** dan **dijamin unik** (jika Anda memasukkan elemen yang sudah ada, Redis otomatis mengabaikannya). Mendukung operasi himpunan matematika seperti irisan (_intersection_), gabungan (_union_), dan selisih (_difference_).

* **Perintah Utama:**
  * `SADD <key> <member1> [<member2>...]` : Menambahkan anggota unik ke dalam Set ($O(1)$).
  * `SREM <key> <member>` : Menghapus anggota dari Set.
  * `SISMEMBER <key> <member>` : Mengecek apakah suatu elemen ada di dalam Set (`1` = ya, `0` = tidak) dalam waktu $O(1)$.
  * `SMEMBERS <key>` : Menampilkan seluruh anggota Set.
  * `SCARD <key>` : Menghitung jumlah total anggota unik di dalam Set ($O(1)$).
  * `SINTER <key1> <key2>` / `SUNION <key1> <key2>` / `SDIFF <key1> <key2>` : Mencari irisan, gabungan, atau perbedaan antar dua Set.
* **Studi Kasus & Contoh:**
  *   _Melacak Pengunjung Unik Harian & Mencari Teman yang Sama (Mutual Friends):_

      ```
      SADD visitors:2026-11-29 "ip:10.0.0.1" "ip:10.0.0.2" "ip:10.0.0.1"
      SCARD visitors:2026-11-29   # Hasilnya: 2 (duplikat otomatis diabaikan)

      SADD user:1:friends "user:2" "user:3" "user:4"
      SADD user:5:friends "user:3" "user:4" "user:6"
      SINTER user:1:friends user:5:friends   # Hasilnya: "user:3" dan "user:4"

      ```

#### E. Sorted Sets / ZSET (Kumpulan Elemen Unik Terurut Berdasarkan Skor)

Struktur data paling populer dan kuat di Redis. Setiap anggota (_member_) bersifat unik seperti _Set_, tetapi memiliki nilai angka desimal (**Score**) yang membuat seluruh anggota selalu terurut secara otomatis dari skor terkecil ke terbesar menggunakan struktur _Skip List_ ($O(\log N)$).

* **Perintah Utama:**
  * `ZADD <key> <score1> <member1> [<score2> <member2>...]` : Menambahkan anggota beserta skornya (atau memperbarui skor jika anggota sudah ada).
  * `ZINCRBY <key> <increment> <member>` : Menambah skor anggota tertentu secara atomik.
  * `ZRANGE <key> <start> <stop> [REV] [WITHSCORES]` : Mengambil daftar anggota berdasarkan urutan peringkat (`REV` mengurutkan dari skor tertinggi ke terendah).
  * `ZREVRANK <key> <member>` : Melihat posisi peringkat (_ranking_, dimulai dari indeks `0`) suatu anggota dari skor tertinggi.
  * `ZSCORE <key> <member>` : Melihat nilai skor milik anggota tertentu.
  * `ZREMRANGEBYSCORE <key> <min> <max>` : Menghapus semua anggota yang skornya berada dalam rentang tertentu.
* **Studi Kasus & Contoh:**
  *   _Papan Peringkat Game Real-Time (Leaderboard):_

      ```
      ZADD game:leaderboard 1500 "player_andi" 2350 "player_siti" 1900 "player_budi"
      ZINCRBY game:leaderboard 600 "player_andi"   # Skor player_andi menjadi 2100

      # Menampilkan Top 3 pemain dengan skor tertinggi beserta skornya
      ZRANGE game:leaderboard 0 2 REV WITHSCORES

      # Mengecek peringkat 'player_andi' (0 = peringkat 1, 1 = peringkat 2)
      ZREVRANK game:leaderboard "player_andi"
      ```
