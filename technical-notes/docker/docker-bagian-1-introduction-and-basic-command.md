# Docker Bagian 1 - Introduction & Basic Command

Dokumen ini merupakan bagian pertama dari seri panduan Docker. Pembahasan mencakup konsep dasar kontainerisasi, arsitektur mesin Docker, langkah instalasi pada ekosistem Red Hat Linux (RHEL / Oracle Linux 9), serta manajemen siklus hidup (_lifecycle_) container beserta rincian parameter (_flags_) yang paling sering digunakan.

### 1. Konsep Dasar: Virtual Machine (VM) vs Container

Sebelum menjalankan perintah Docker, penting untuk memahami perbedaan mendasar antara teknologi virtualisasi tradisional (VM) dan kontainerisasi:

| **Aspek**         | **Virtual Machine (VM)**                                                                      | **Docker Container**                                                                                    |
| ----------------- | --------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| **Arsitektur**    | Berjalan di atas _Hypervisor_ dan membawa **Guest OS lengkap** (kernel sendiri) di setiap VM. | Berbagi **Kernel Host OS** yang sama, hanya membungkus aplikasi beserta _library/dependencies_-nya.     |
| **Ukuran**        | Besar (Gigabyte — puluhan GB per VM).                                                         | Sangat ringan (Megabyte — ratusan MB per image).                                                        |
| **Waktu Booting** | Lambat (hitungan menit).                                                                      | Sangat cepat (hitungan milidetik hingga detik).                                                         |
| **Isolasi**       | Isolasi tingkat perangkat keras (_hardware-level_).                                           | Isolasi tingkat proses (_process-level_) menggunakan fitur kernel Linux (**Namespaces** & **Cgroups**). |

#### Teknologi Kernel Linux di Balik Docker:

1. **Namespaces:** Mengisolasi apa yang bisa _dilihat_ oleh container (proses `PID`, jaringan `NET`, _filesystem_ `MNT`, _hostname_ `UTS`, dan user `USER`).
2. **Control Groups (`cgroups`):** Membatasi seberapa banyak _resource_ perangkat keras (CPU, RAM, Disk I/O) yang boleh _digunakan_ oleh container agar tidak menghabiskan sumber daya server host.

### 2. Arsitektur & Komponen Utama Docker

Docker bekerja menggunakan arsitektur **Client-Server**:

1. **Docker Client (`docker`):** Antarmuka CLI tempat pengguna mengetikkan perintah (seperti `docker run`, `docker ps`), yang kemudian mengirim instruksi melalui REST API ke _Docker Daemon_.
2. **Docker Daemon (`dockerd`):** Layanan latar belakang (_background service_) yang mengelola objek Docker (Images, Containers, Networks, Volumes).
3. **containerd & runc:** Komponen tingkat rendah (_container runtime_) yang bertugas menarik _image_ dan berinteraksi langsung dengan kernel Linux untuk menciptakan serta menjalankan proses container.
4. **Docker Image:** _Template_ bersifat _read-only_ (tidak bisa diubah) yang berisi sistem file dasar, kode aplikasi, dan konfigurasi yang dibutuhkan untuk menjalankan aplikasi.
5. **Docker Container:** Instansiasi yang hidup (_runnable instance_) dari sebuah _Docker Image_. Satu _image_ dapat dijalankan menjadi puluhan _container_ yang terisolasi satu sama lain.
6. **Docker Registry:** Tempat penyimpanan dan distribusi _Docker Image_ (contoh: **Docker Hub** sebagai _public registry_, atau Harbor / GitLab Container Registry sebagai _private registry_).

### 3. Instalasi Docker CE di Red Hat / Oracle Linux 9

Pada RHEL 9 dan Oracle Linux 9, paket bawaan sistem biasanya menggunakan `podman`. Untuk memasang **Docker Engine (Docker CE)** resmi:

1.  **Hapus paket Podman/Buildah yang berpotensi konflik** (opsional jika tidak digunakan):

    ```
    sudo dnf remove -y podman buildah

    ```
2.  **Tambahkan repositori resmi Docker CE:**

    ```
    sudo dnf install -y dnf-utils
    sudo dnf config-manager --add-repo https://download.docker.com/linux/rhel/docker-ce.repo

    ```
3.  **Instal Docker Engine, CLI, dan Compose Plugin:**

    ```
    sudo dnf install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

    ```
4.  **Aktifkan dan jalankan layanan Docker:**

    ```
    sudo systemctl enable --now docker

    ```
5.  **Izinkan user non-root menjalankan perintah Docker** (agar tidak perlu mengetik `sudo` setiap saat):

    ```
    sudo usermod -aG docker $USER
    newgrp docker

    ```
6.  **Verifikasi instalasi:**

    ```
    docker version
    docker run --rm hello-world

    ```

### 4. Menjalankan Container (`docker run`) & Rincian Flags

Perintah `docker run` adalah gabungan dari `docker pull` (jika image belum ada di lokal), `docker create`, dan `docker start`.

**Sintaks Dasar:**

```
docker run [OPTIONS/FLAGS] IMAGE[:TAG] [COMMAND] [ARG...]

```

#### Parameter (Flags) Paling Penting pada `docker run`

* **`-d` (**_**Detached**_**):** Menjalankan container di latar belakang (_background_) dan mencetak ID container ke terminal. Jika tidak memakai `-d`, terminal akan terkunci (_attached_) menampilkan log container.
* **`-i` (**_**Interactive**_**) & `-t` (**_**TTY**_**):** Biasanya digabung menjadi **`-it`**. Digunakan saat ingin masuk dan berinteraksi langsung dengan shell/terminal di dalam container (misalnya saat menjalankan container Ubuntu/Alpine).
* **`--name <nama>`:** Memberikan nama khusus yang mudah diingat pada container (jika tidak diisi, Docker akan memberikan nama acak seperti `vigorous_darwin`).
* **`-p <port_host>:<port_container>` (**_**Publish**_**):** Memetakan port di server host ke port di dalam container agar aplikasi bisa diakses dari luar.
* **`-P` (**_**Publish All**_**):** Otomatis memetakan semua port yang di-`EXPOSE` oleh image ke port acak di server host.
* **`-e <KEY>=<VALUE>` (**_**Environment**_**):** Menyuntikkan variabel lingkungan (_environment variables_) ke dalam container (seperti password database, mode produksi, dll).
* **`--env-file <nama_file>`:** Memuat banyak variabel lingkungan sekaligus dari sebuah file `.env`.
* **`--rm` (**_**Remove**_**):** Otomatis menghapus container beserta sistem filenya begitu container berhenti (_exit_). Sangat berguna untuk container pengujian sementara.
* **`--restart <policy>`:** Mengatur kebijakan _auto-restart_ jika container mati atau server reboot:
  * `no` (default): Tidak pernah restart otomatis.
  * `always`: Selalu restart apapun penyebab berhentinya (termasuk saat server reboot).
  * `unless-stopped`: Selalu restart kecuali jika container dihentikan secara manual oleh admin (`docker stop`).
  * `on-failure[:max-retries]`: Hanya restart jika container berhenti karena error (_exit code_ bukan `0`).
* **`-v <host_path>:<container_path>` (**_**Volume / Bind Mount**_**):** Menghubungkan direktori/volume penyimpanan agar data tidak hilang saat container dihapus.

#### Contoh Kombinasi Populer `docker run`

1.  **Menjalankan Web Server Nginx di background dengan auto-restart:**

    ```
    docker run -d \
      --name web-nginx \
      --restart unless-stopped \
      -p 8080:80 \
      nginx:alpine

    ```

    _(Mengakses `http://IP-SERVER:8080` akan diteruskan ke port `80` di dalam container `web-nginx`)._
2.  **Menjalankan Database PostgreSQL dengan Environment Variable:**

    ```
    docker run -d \
      --name db-postgres \
      --restart unless-stopped \
      -e POSTGRES_USER=admin \
      -e POSTGRES_PASSWORD=Rahasia123! \
      -e POSTGRES_DB=app_db \
      -p 5432:5432 \
      postgres:16-alpine

    ```
3.  **Menjalankan Container Interaktif Sementara untuk Debugging:**

    ```
    docker run -it --rm alpine:latest sh

    ```

    _(Masuk ke shell Alpine Linux; begitu Anda mengetik `exit`, container langsung otomatis dihapus karena flag `--rm`)._

### 5. Manajemen Siklus Hidup (Lifecycle) Container

#### A. Melihat Daftar Container (`docker ps`)

* `docker ps` : Menampilkan container yang **sedang berjalan** (_running_) saja.
* `docker ps -a` (_All_) : Menampilkan **semua** container, termasuk yang sudah berhenti (_Exited_), _Created_, atau _Paused_.
* `docker ps -q` (_Quiet_) : Hanya menampilkan ID container (sangat berguna untuk digabungkan dengan perintah lain).
* `docker ps -s` (_Size_) : Menampilkan ukuran disk yang digunakan oleh masing-masing container.
*   **Contoh:**

    ```
    docker ps -a --format "table {{.ID}}\t{{.Names}}\t{{.Status}}\t{{.Ports}}"

    ```

#### B. Menghentikan, Memulai Ulang, dan Menghapus Container

* `docker stop <nama/id>` : Menghentikan container secara halus (_graceful shutdown_ — mengirim sinyal `SIGTERM`, menunggu 10 detik, lalu `SIGKILL`).
  * `docker stop -t 30 web-nginx` : Memberi waktu tunggu (_timeout_) 30 detik sebelum dipaksa mati.
* `docker start <nama/id>` : Menjalankan kembali container yang berstatus `Exited`.
* `docker restart <nama/id>` : Menghentikan lalu menjalankan ulang container.
* `docker kill <nama/id>` : Mematikan proses container secara paksa dan seketika (`SIGKILL`) tanpa menunggu proses bersih-bersih selesai.
* `docker rm <nama/id>` : Menghapus container yang sudah berhenti.
  * `docker rm -f <nama/id>` (_Force_) : Menghapus paksa container meskipun masih dalam keadaan berjalan (_running_).
  * `docker rm -v <nama/id>` (_Volumes_) : Menghapus container sekaligus _anonymous volume_ yang melekat padanya.

### 6. Interaksi, Logging, & Pembersihan Sistem

#### A. Masuk & Menjalankan Perintah di Dalam Container (`docker exec`)

Digunakan untuk menjalankan perintah tambahan di dalam container yang **sedang berjalan**.

* `docker exec -it <nama/id> bash` (atau `sh` untuk image berbasis Alpine) : Membuka sesi terminal interaktif di dalam container.
* `docker exec -u root -it <nama/id> sh` : Masuk ke container secara paksa sebagai user `root` (jika default user container adalah non-root).
* `docker exec <nama/id> cat /etc/os-release` : Menjalankan satu perintah langsung tanpa masuk ke mode interaktif.

#### B. Memantau Log Aplikasi (`docker logs`)

Menampilkan output `STDOUT` dan `STDERR` dari proses utama di dalam container.

* `docker logs <nama/id>` : Menampilkan seluruh riwayat log sejak container dijalankan.
* `docker logs -f <nama/id>` (_Follow_) : Memantau log secara _real-time_ (seperti `tail -f`).
* `docker logs --tail 100 -f <nama/id>` : Menampilkan 100 baris log terakhir saja lalu terus memantaunya secara _real-time_ (sangat disarankan pada container yang sudah berjalan berhari-hari agar terminal tidak _hang_).
* `docker logs -t <nama/id>` (_Timestamps_) : Menampilkan stempel waktu di setiap baris log.
* `docker logs --since 15m <nama/id>` : Hanya menampilkan log dalam 15 menit terakhir.

#### C. Manajemen Image Dasar & Pembersihan Disk (`docker images` & `prune`)

* `docker images` : Menampilkan daftar _Docker Image_ yang tersimpan di penyimpanan lokal server.
* `docker pull <image>:<tag>` : Mengunduh _image_ dari Docker Registry tanpa langsung menjalankannya.
* `docker rmi <image>:<tag>` : Menghapus _image_ dari penyimpanan lokal (gunakan `-f` untuk menghapus paksa).
* **Membersihkan Sampah Docker (`prune`):**
  * `docker container prune` : Menghapus semua container yang berstatus `Exited`.
  * `docker image prune -a` : Menghapus semua _image_ yang tidak sedang digunakan oleh container manapun.
  * `docker system df` : Mengecek berapa banyak ruang disk yang dipakai oleh Images, Containers, dan Volumes.
  * `docker system prune -af` : Membersihkan seluruh container mati, jaringan tidak terpakai, _build cache_, dan semua _image_ yang tidak digunakan sekaligus dalam satu perintah.
