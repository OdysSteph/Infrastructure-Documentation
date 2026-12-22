# Docker Bagian 3 - Persistent Storage, SELinux Mounts, & Networking

Dokumen ini merupakan bagian ketiga dari seri panduan Docker. Pembahasan berfokus pada cara menyimpan data agar tidak hilang saat _container_ dihapus (_Persistent Storage_), penanganan konteks keamanan SELinux pada ekosistem Red Hat / Oracle Linux saat melakukan _mounting_ direktori, serta arsitektur jaringan internal Docker dan pemetaan port ke jaringan luar.

### 1. Konsep Penyimpanan di Docker (Ephemeral vs Persistent)

Secara default, seluruh file yang dibuat atau diubah di dalam container disimpan pada _writable container layer_. Sifat penyimpanan ini adalah **ephemeral** (sementara): begitu container dihapus (`docker rm`), seluruh data di dalamnya ikut musnah, dan kecepatan I/O-nya lebih lambat karena melewati _storage driver_ (`overlay2`).

Untuk menyimpan data secara permanen (seperti data database, log aplikasi, atau _file upload_ pengguna), Docker menyediakan tiga mekanisme utama:

| **Tipe Mount**      | **Lokasi Penyimpanan di Host**                                | **Dikelola Oleh**         | **Kasus Penggunaan Utama**                                                                              |
| ------------------- | ------------------------------------------------------------- | ------------------------- | ------------------------------------------------------------------------------------------------------- |
| **1. Volumes**      | `/var/lib/docker/volumes/<nama>/_data`                        | Docker Engine sepenuhnya  | Data database (PostgreSQL, MySQL, Redis), penyimpanan persisten produksi, berbagi data antar container. |
| **2. Bind Mounts**  | Path mana saja di sistem file host (misal: `/opt/app/config`) | Administrator / Sistem OS | Menyuntikkan file konfigurasi (`nginx.conf`), sertifikat SSL, atau kode sumber saat _development_.      |
| **3. tmpfs Mounts** | Memori RAM host (tidak pernah ditulis ke disk)                | Kernel Linux (sementara)  | Menyimpan data sensitif sementara (token, sesi, _secret_) atau file _cache_ berkecepatan tinggi.        |

### 2. Mengelola Docker Volumes & Bind Mounts

#### A. Menggunakan Named Volumes (Direkomendasikan untuk Data Aplikasi)

*   **Perintah Manajemen Volume (`docker volume`):**

    ```
    docker volume create pgdata_prod          # Membuat volume bernama 'pgdata_prod'
    docker volume ls                          # Melihat daftar seluruh volume yang ada
    docker volume inspect pgdata_prod         # Melihat lokasi fisik mountpoint & metadata volume
    docker volume rm pgdata_prod              # Menghapus volume (hanya jika tidak dipakai container)
    docker volume prune                       # Menghapus semua volume menganggur yang tidak terpakai

    ```
*   **Menjalankan Container dengan Named Volume (`-v` atau `--mount`):**

    ```
    # Menggunakan flag -v (Sintaks ringkas: nama_volume:path_di_container)
    docker run -d \
      --name db-postgres \
      -e POSTGRES_PASSWORD=Rahasia123! \
      -v pgdata_prod:/var/lib/postgresql/data \
      postgres:16-alpine

    # Menggunakan flag --mount (Sintaks eksplisit, lebih mudah dibaca)
    docker run -d \
      --name db-postgres \
      -e POSTGRES_PASSWORD=Rahasia123! \
      --mount type=volume,source=pgdata_prod,target=/var/lib/postgresql/data \
      postgres:16-alpine

    ```

#### B. Menggunakan Bind Mounts (Mapping Direktori Host)

* **Flag Penting pada Bind Mount:**
  * `:ro` (_Read-Only_) : Membuat direktori/file yang di-_mount_ hanya bisa dibaca oleh container, tidak bisa diubah atau dihapus dari dalam container (sangat disarankan untuk file konfigurasi).
*   **Contoh Bind Mount:**

    ```
    docker run -d \
      --name web-nginx \
      -p 80:80 \
      -v /opt/nginx/nginx.conf:/etc/nginx/nginx.conf:ro \
      -v /opt/nginx/html:/usr/share/nginx/html:ro \
      nginx:alpine

    ```

#### C. Integrasi SELinux di Red Hat / Oracle Linux 9 (`:z` dan `:Z`)

Pada sistem operasi berbasis Red Hat (RHEL, Oracle Linux, Rocky Linux) dengan **SELinux dalam mode `Enforcing`**, melakukan _Bind Mount_ direktori host ke dalam container sering kali menghasilkan error **`Permission denied`** di dalam container, meskipun _permission_ `chmod` dan `chown` sudah benar.

Hal ini terjadi karena direktori host tidak memiliki label konteks SELinux yang diizinkan untuk diakses oleh proses container (`container_file_t`). Docker menyediakan dua opsi pelabelan otomatis:

* **`:z` (huruf kecil — Shared Content):** Memberi label SELinux agar folder tersebut dapat dibaca/ditulis oleh **beberapa container sekaligus** secara bersamaan.
* **`:Z` (huruf besar — Private Content):** Memberi label SELinux privat sehingga folder tersebut **hanya dapat diakses oleh satu container spesifik ini saja** (mengisolasi dari container lain).
*   **Contoh Penerapan di OL9 / RHEL 9:**

    ```
    # Menambahkan :Z di akhir path mount agar SELinux otomatis melabeli ulang folder host
    docker run -d \
      --name web-app \
      -v /srv/webapp/uploads:/app/uploads:Z \
      -v /srv/webapp/config.yml:/app/config.yml:ro,Z \
      myapp:1.0.0

    ```

    > **Peringatan Penting:** Jangan pernah menggunakan `:z` atau `:Z` pada direktori sistem penting milik host seperti `/etc`, `/usr`, `/var`, atau `/home`, karena akan mengubah konteks SELinux asli milik sistem operasi host dan dapat merusak layanan OS!

### 3. Arsitektur Docker Networking & Driver Jaringan

Docker secara otomatis membuat beberapa antarmuka jaringan virtual di server host. Anda dapat memeriksanya dengan perintah `docker network ls`.

#### Jenis-Jenis Network Driver di Docker

1. **`bridge` (Default Driver):**
   * Membuat jaringan internal terisolasi di dalam satu host Docker (biasanya pada subnet `172.17.0.0/16` untuk `bridge` bawaan).
   * Container yang terhubung ke jaringan `bridge` yang sama dapat saling berkomunikasi, sementara koneksi dari luar harus melalui pemetaan port (`-p`).
   * **Perbedaan Krusial (`default bridge` vs `custom bridge`):**
     * Pada jaringan `bridge` bawaan (`docker0`), container **tidak memiliki resolusi DNS internal** (hanya bisa saling ping menggunakan alamat IP yang bisa berubah-ubah).
     * Pada **User-Defined Custom Bridge Network**, Docker otomatis menjalankan **Embedded DNS Server** (`127.0.0.11`). Container dapat saling memanggil cukup menggunakan **nama container**-nya sebagai hostname!
2. **`host`:**
   * Menghapus isolasi jaringan antara container dan server host. Container langsung menggunakan IP dan port milik server host itu sendiri.
   * Flag `-p` diabaikan pada mode ini. Performa jaringan sangat tinggi, namun tingkat isolasi keamanannya lebih rendah.
3. **`none`:**
   * Mematikan seluruh antarmuka jaringan pada container (hanya memiliki interface `lo` / loopback). Cocok untuk pemrosesan data _offline_ yang tidak butuh akses jaringan sama sekali.
4. **`overlay`:**
   * Jaringan terdistribusi yang menghubungkan beberapa server Docker Engine secara bersamaan (digunakan pada **Docker Swarm**).

### 4. Manajemen Jaringan & Komunikasi Antar-Container

#### Perintah Manajemen Network (`docker network`)

* `docker network ls` : Menampilkan daftar seluruh jaringan Docker.
* `docker network create [OPTIONS] <nama_network>` : Membuat jaringan virtual baru.
  * `--driver bridge` (default) : Menentukan tipe driver jaringan.
  * `--subnet 10.20.0.0/24` : Menentukan rentang IP kustom (sangat penting di lingkungan enterprise agar tidak bentrok dengan IP jaringan kantor/VPN).
  * `--gateway 10.20.0.1` : Menentukan IP gateway jaringan tersebut.
  * `--internal` : Membatasi jaringan agar benar-benar terisolasi dari internet luar (container di dalamnya hanya bisa berkomunikasi satu sama lain).
* `docker network inspect <nama_network>` : Melihat subnet, gateway, dan daftar container yang terhubung beserta IP masing-masing.
* `docker network connect <nama_network> <nama_container>` : Menghubungkan container yang sedang berjalan ke jaringan tambahan (satu container bisa terhubung ke lebih dari satu jaringan).
* `docker network disconnect <nama_network> <nama_container>` : Memutus koneksi container dari suatu jaringan.
* `docker network prune` : Menghapus seluruh jaringan kustom yang tidak sedang digunakan oleh container manapun.

#### Studi Kasus: Menghubungkan Backend API & Database dengan DNS Internal

1.  **Buat Custom Bridge Network dengan subnet khusus:**

    ```
    docker network create --driver bridge --subnet 172.25.0.0/24 app-backend-net

    ```
2.  **Jalankan Database di dalam network tersebut (tanpa mengekspos port ke publik):**

    ```
    docker run -d \
      --name postgres-db \
      --network app-backend-net \
      -e POSTGRES_PASSWORD=SecretPass123 \
      -v pgdata_prod:/var/lib/postgresql/data \
      postgres:16-alpine

    ```

    _(Perhatikan: Kita tidak memakai flag `-p 5432:5432` karena database cukup diakses oleh container backend di jaringan internal yang sama)._
3.  **Jalankan Aplikasi Backend di dalam network yang sama:**

    ```
    docker run -d \
      --name backend-api \
      --network app-backend-net \
      -p 8080:8080 \
      -e DB_HOST=postgres-db \
      -e DB_PORT=5432 \
      myapp-backend:1.0.0

    ```

    _(Container `backend-api` cukup terhubung ke host `postgres-db`; Docker Embedded DNS otomatis menerjemahkan `postgres-db` ke IP internal container database tersebut)._

### 5. Detail Pemetaan Port (`-p`) & Interaksi dengan Firewalld di Red Hat

#### Variasi Sintaks Port Publishing (`-p`)

* **`-p 8080:80`:** Membuka port `8080` pada **semua interface jaringan host (`0.0.0.0`)** dan meneruskannya ke port `80` container.
* **`-p 127.0.0.1:8080:80`:** Hanya mengikat port `8080` pada antarmuka `localhost` host. Tidak dapat diakses langsung dari luar server (sangat disarankan jika di depan container terdapat _Reverse Proxy_ seperti Nginx/HAProxy di host).
* **`-p 8080:80/udp`:** Menentukan protokol UDP secara eksplisit (default adalah TCP).

#### Interaksi Penting dengan `firewalld` di Red Hat / Oracle Linux

Secara default, Docker memanipulasi aturan `iptables`/`nftables` secara langsung saat container dijalankan dengan flag `-p`. Namun, pada RHEL 8/9 dan Oracle Linux 9, setelah aturan `firewalld` di-_reload_ (`sudo firewall-cmd --reload`), Docker perlu diberitahu agar aturan NAT dan _forwarding_ kontainernya tidak terputus:

1.  **Jika jaringan antar-container kehilangan akses internet setelah `firewall-cmd --reload`:** Pastikan antarmuka `docker0` (atau interface bridge kustom) dimasukkan ke dalam zone `trusted` di `firewalld`, atau restart layanan Docker:

    ```
    sudo firewall-cmd --permanent --zone=trusted --add-interface=docker0
    sudo firewall-cmd --reload
    sudo systemctl restart docker

    ```
2.  **Menguji konektivitas jaringan dari dalam container:** Jika di dalam container tidak terpasang utilitas `ping` atau `curl`, Anda dapat menjalankan container utilitas jaringan sementara (`nicolaka/netshoot`) yang menumpang pada _network namespace_ container target:

    ```
    docker run -it --rm --network container:backend-api nicolaka/netshoot sh
    # Di dalam shell netshoot, Anda bisa langsung menjalankan:
    # ss -tulpn | nc -zv postgres-db 5432 | dig postgres-db
    ```
