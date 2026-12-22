# Docker Bagian 5 - Container Security (Hardening), Resource Limits, & Troubleshooting

Dokumen ini merupakan bagian terakhir dari seri panduan Docker. Pembahasan berfokus pada praktik keamanan terbaik (_hardening_) sebelum menjalankan container di server produksi (RHEL / Oracle Linux 9), pembatasan penggunaan CPU dan memori agar server host tetap stabil, manajemen rotasi log, serta teknik _debugging_ mendalam saat terjadi kendala.

### 1. Container Security & Hardening (Praktik Terbaik Produksi)

Secara default, proses di dalam container berjalan sebagai user `root` (`UID 0`). Jika penyerang berhasil menemukan celah keamanan pada aplikasi dan keluar dari isolasi container (_container breakout_), mereka akan memiliki hak akses `root` di server host.

#### A. Menjalankan Container sebagai Non-Root User

1.  **Di dalam `Dockerfile` (Paling Direkomendasikan):** Buat user khusus dengan hak akses minimal sebelum menjalankan aplikasi:

    ```
    FROM alpine:3.20
    RUN addgroup -S appgroup && adduser -S appuser -G appgroup
    WORKDIR /app
    COPY --chown=appuser:appgroup ./binary /app/server
    USER appuser
    ENTRYPOINT ["/app/server"]
    ```
2.  **Menimpa User saat `docker run` (`-u` / `--user`):** Memaksa container berjalan menggunakan `UID:GID` spesifik dari luar:

    ```
    docker run -d --user 1001:1001 --name safe-app myapp:1.0.0
    ```

#### B. Read-Only Root Filesystem (`--read-only`)

Mencegah penyerang menulis skrip berbahaya atau memodifikasi file aplikasi di dalam container dengan membuat sistem file utama bersifat _read-only_. Jika aplikasi membutuhkan direktori sementara (seperti `/tmp`), berikan ruang khusus di RAM menggunakan `--tmpfs`.

```
docker run -d \
  --name hardened-api \
  --read-only \
  --tmpfs /tmp:rw,noexec,nosuid,size=64m \
  myapp-backend:1.0.0
```

#### C. Membatasi Linux Capabilities (`--cap-drop` & `--cap-add`)

Kernel Linux memecah hak akses `root` menjadi puluhan kapabilitas kecil (_Linux Capabilities_). Secara default, Docker masih memberikan sekitar 14 kapabilitas ke dalam container. Praktik terbaiknya adalah **mencabut semua kapabilitas (`ALL`)** dan hanya menambahkan kembali kapabilitas yang benar-benar diperlukan aplikasi.

```
# Mencabut seluruh kapabilitas root, lalu hanya mengizinkan binding ke port rendah (<1024) seperti port 80
docker run -d \
  --name secure-nginx \
  --cap-drop ALL \
  --cap-add NET_BIND_SERVICE \
  -p 80:80 \
  nginx:alpine
```

#### D. Mencegah Eskalasi Hak Akses (`no-new-privileges`)

Mencegah proses di dalam container mendapatkan hak akses lebih tinggi daripada proses induknya (misalnya melalui _binary_ `setuid` atau `sudo`).

```
docker run -d \
  --name restricted-app \
  --security-opt no-new-privileges:true \
  myapp:1.0.0
```

#### E. Penerapan Hardening di `docker-compose.yml`

Seluruh konfigurasi keamanan di atas dapat digabungkan secara rapi di dalam file `docker-compose.yml`:

```
services:
  backend-api:
    image: myapp-backend:1.0.0
    user: "1001:1001"
    read_only: true
    tmpfs:
      - /tmp:size=64m,noexec,nosuid
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
```

### 2. Pembatasan Resource CPU, Memori, & Disk Log

Tanpa pembatasan, satu container yang mengalami _memory leak_ atau lonjakan trafik dapat menghabiskan seluruh RAM server host, memicu **OOM Killer** (_Out-Of-Memory Killer_) kernel Linux yang berisiko mematikan layanan penting lainnya (seperti `sshd` atau database).

#### A. Pembatasan Memori & CPU (`docker run`)

* **`-m` / `--memory <ukuran>`:** Batas maksimal RAM yang boleh dipakai container (misal: `512m`, `2g`). Jika melebihi batas ini, container akan dihentikan dengan status `OOMKilled` (`Exit Code 137`).
* **`--memory-swap <ukuran>`:** Total gabungan RAM + Swap. Jika diisi sama persis dengan `--memory` (contoh: `-m 1g --memory-swap 1g`), maka container dilarang menggunakan Swap sama sekali.
* **`--cpus <angka>`:** Membatasi maksimal inti CPU yang boleh digunakan container (misal: `--cpus="1.5"` berarti maksimal 1,5 core CPU).
* **`--pids-limit <jumlah>`:** Membatasi jumlah maksimal proses/thread di dalam container untuk mencegah serangan _fork bomb_.

```
docker run -d \
  --name controlled-api \
  --memory="1g" \
  --memory-swap="1g" \
  --cpus="1.5" \
  --pids-limit=200 \
  myapp-backend:1.0.0
```

#### B. Pembatasan Resource di `docker-compose.yml`

```
services:
  backend-api:
    image: myapp-backend:1.0.0
    deploy:
      resources:
        limits:
          cpus: "1.50"
          memory: 1G
          pids: 200
        reservations:
          cpus: "0.50"
          memory: 256M
```

#### C. Mencegah Disk Penuh Akibat Log Container (Log Rotation)

Secara default, Docker menyimpan log dalam format JSON tanpa batas ukuran (`json-file`), yang sering menyebabkan partisi `/var/lib/docker` penuh 100% di server produksi.

Atur rotasi log secara global dengan membuat/mengedit file **`/etc/docker/daemon.json`**:

```
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "50m",
    "max-file": "3"
  }
}
```

_(Konfigurasi di atas membatasi setiap container maksimal memiliki 3 file log berukuran masing-masing 50 MB = maksimal 150 MB per container)._

Terapkan perubahan konfigurasi daemon:

```
sudo systemctl reload docker
```

### 3. Teknik Debugging & Troubleshooting Container

#### A. Membedah Metadata & Penyebab Crash (`docker inspect`)

Perintah `docker inspect` menampilkan seluruh konfigurasi internal, alamat IP, _mount point_, _environment variable_, hingga status kematian container dalam format JSON.

*   **Mengecek penyebab container mati (Exit Code & OOMKilled):**

    ```
    docker inspect --format '{{.State.Status}} | ExitCode: {{.State.ExitCode}} | OOMKilled: {{.State.OOMKilled}} | Error: {{.State.Error}}' <nama_container>
    ```

    _Arti Exit Code yang paling sering ditemui:_

    * **`Exit Code 0`:** Proses berhenti secara normal (selesai bertugas).
    * **`Exit Code 1`:** Error internal di dalam aplikasi (misal: gagal konek ke database, sintaks error, file konfigurasi tidak ditemukan).
    * **`Exit Code 126` / `127`:** Perintah pada `ENTRYPOINT`/`CMD` tidak memiliki izin eksekusi (`chmod +x`) atau perintah tidak ditemukan di dalam image.
    * **`Exit Code 137` (`128 + 9`):** Container dimatikan paksa oleh sinyal `SIGKILL` — hampir selalu disebabkan oleh **OOMKilled (kehabisan RAM)** atau perintah `docker kill`.
    * **`Exit Code 143` (`128 + 15`):** Container menerima sinyal `SIGTERM` (berhenti secara normal melalui `docker stop`).
*   **Mengecek alamat IP internal container dengan cepat:**

    ```
    docker inspect --format '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' <nama_container>
    ```

#### B. Pemantauan Resource Real-Time (`docker stats` & `docker top`)

* **`docker stats`:** Menampilkan penggunaan CPU, Memori, Network I/O, dan Block I/O secara _real-time_ untuk semua container yang berjalan (mirip perintah `top` di Linux).
  * `docker stats --no-stream` : Menampilkan hasil pengukuran satu kali saja lalu langsung keluar (cocok untuk skrip monitoring).
* **`docker top <nama_container>`:** Menampilkan daftar proses yang berjalan di dalam container dari sudut pandang kernel server host (terlihat `PID` asli di host).
* **`docker diff <nama_container>`:** Melacak file apa saja yang ditambahkan (`A`), diubah (`C`), atau dihapus (`D`) di dalam sistem file container sejak pertama kali dijalankan (sangat berguna untuk mendeteksi aplikasi yang diam-diam menulis file log/cache di dalam layer container).

#### C. Debugging Container yang Langsung Crash (CrashLoopBackOff)

Jika sebuah container langsung mati dalam hitungan detik setelah dijalankan sehingga Anda tidak sempat masuk menggunakan `docker exec`:

1.  **Periksa log terakhirnya terlebih dahulu:**

    ```
    docker logs --tail 50 <nama_container>
    ```
2.  **Timpa `ENTRYPOINT` saat `docker run` untuk masuk ke shell secara manual:** Menjalankan image tersebut dengan mengganti proses utamanya menjadi `sh` atau `bash` agar container tetap hidup dan Anda bisa memeriksa isi direktori serta menguji perintah aplikasinya secara manual:

    ```
    docker run -it --rm --entrypoint sh myapp-backend:1.0.0
    ```
3.  **Mengekspor isi sistem file container yang mati untuk diperiksa (`docker cp`):** Perintah `docker cp` tetap dapat menyalin file keluar meskipun container dalam keadaan berhenti (`Exited`):

    ```
    docker cp <nama_container_mati>:/app/logs/error.log ./error_debug.log
    ```

#### D. Pemantauan Event Docker Daemon (`docker events`)

Menampilkan aliran kejadian (_events_) secara _real-time_ dari Docker Engine (seperti _start_, _die_, _oom_, _kill_, _health\_status_):

```
docker events --filter 'type=container' --since '1h'
```
