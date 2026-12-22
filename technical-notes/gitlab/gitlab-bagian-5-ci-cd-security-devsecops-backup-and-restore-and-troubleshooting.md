# GitLab Bagian 5 - CI/CD Security (DevSecOps), Backup & Restore, & Troubleshooting

Dokumen ini merupakan bagian terakhir dari seri panduan GitLab. Pembahasan mencakup praktik pengamanan pipeline dan kode sumber (**CI/CD Variables Hardening**, **CODEOWNERS**, serta pemindaian keamanan otomatis **DevSecOps**), prosedur pencadangan dan pemulihan bencana (**Backup & Restore**) yang wajib dikuasai administrator server GitLab Self-Managed, pemeliharaan ruang disk (_housekeeping_), serta panduan sistematis mendiagnosis masalah pada server GitLab dan **GitLab Runner**.

### 1. Keamanan Pipeline CI/CD & DevSecOps

#### A. Pengelolaan Rahasia (_Secrets_) dengan CI/CD Variables

Jangan pernah menyimpan kata sandi database, token API, atau kunci SSH secara langsung di dalam file `.gitlab-ci.yml`. Simpan seluruh kredensial di menu **Settings** $\rightarrow$ **CI/CD** $\rightarrow$ **Variables** dengan mengaktifkan dua atribut keamanan berikut:

1. **`Masked` (Disamarkan):** Memastikan nilai variabel otomatis disensor menjadi `[MASKED]` jika tidak sengaja tercetak di dalam log eksekusi _job_ CI/CD. _(Syarat: panjang minimal 8 karakter dan tidak mengandung spasi)._
2. **`Protected` (Dilindungi):** Variabel rahasia (seperti `PROD_SSH_KEY` atau `AWS_SECRET_ACCESS_KEY`) **hanya** disuntikkan ke dalam _pipeline_ yang berjalan pada **Protected Branches** (misal `main`/`production`) atau **Protected Tags**. Hal ini mencegah developer jahat membuat _branch_ baru dan mencuri variabel produksi melalui `echo $PROD_SSH_KEY`.

#### B. Mengatur Peninjau Wajib dengan File `CODEOWNERS`

Dengan meletakkan file bernama **`CODEOWNERS`** di direktori akar repositori, Anda dapat mewajibkan persetujuan (_Approval_) dari tim spesifik setiap kali file krusial diubah dalam _Merge Request_:

```
# Setiap perubahan pada file apa pun wajib ditinjau oleh Tech Lead
* @tech-lead

# Perubahan pada konfigurasi CI/CD, Dockerfile, atau manifest Kubernetes wajib disetujui tim DevOps
.gitlab-ci.yml @devops-team
Dockerfile @devops-team
/k8s/ @devops-team

```

#### C. Pemindaian Keamanan Otomatis (Built-in DevSecOps Templates)

GitLab menyediakan _template_ pemindaian keamanan siap pakai yang dapat langsung disertakan ke dalam `.gitlab-ci.yml` menggunakan kata kunci **`include:`**:

```
stages:
  - test

include:
  # 1. Secret Detection: Mendeteksi jika developer tidak sengaja meng-commit API Key, Token, atau Private Key
  - template: Security/Secret-Detection.gitlab-ci.yml

  # 2. SAST (Static Application Security Testing): Memindai celah keamanan kode sumber (SQL Injection, XSS, dll)
  - template: Security/SAST.gitlab-ci.yml

  # 3. Container Scanning: Memindai kerentanan CVE pada OS dan paket di dalam Docker image hasil build
  - template: Security/Container-Scanning.gitlab-ci.yml

```

### 2. Backup & Restore Server GitLab Self-Managed (Disaster Recovery)

Untuk server GitLab Self-Managed (Omnibus di RHEL / Oracle Linux 9), pencadangan data terbagi menjadi **dua bagian yang sama pentingnya**.

> **Aturan Emas Backup GitLab:** Perintah `gitlab-backup create` **HANYA** mencadangkan database PostgreSQL, repositori Git, _CI/CD artifacts_, dan _Container Registry_. Perintah ini **TIDAK** mencadangkan file konfigurasi dan kunci enkripsi di folder `/etc/gitlab/`! Tanpa file `gitlab-secrets.json`, seluruh _CI/CD Variables_ dan autentikasi 2FA pengguna tidak akan bisa didekripsi saat _restore_.

#### A. Langkah Membuat Cadangan Penuh (_Full Backup_)

1.  **Jalankan pencadangan data aplikasi GitLab:**

    ```
    sudo gitlab-backup create

    ```

    _Parameter berguna:_

    * `CRON=1` : Menyembunyikan output progres berlebih (wajib digunakan saat dijalankan melalui `crontab` otomatis).
    * `SKIP=registry,artifacts` : Melewati pencadangan _Container Registry_ atau artefak CI jika ukurannya terlalu besar dan sudah disimpan di _object storage_ terpisah.
    * File arsip hasil backup otomatis tersimpan di **`/var/opt/gitlab/backups/<timestamp>_<tanggal>_<versi_gitlab>_gitlab_backup.tar`**.
2.  **Cadangkan file konfigurasi dan kunci enkripsi secara terpisah (Wajib!):**

    ```
    sudo tar -czvf /root/gitlab-config-backup-$(date +%F).tar.gz \
      /etc/gitlab/gitlab.rb \
      /etc/gitlab/gitlab-secrets.json

    ```

    _(Simpan kedua file arsip tersebut ke server penyimpanan cadangan eksternal / AWS S3 / MinIO, jangan disimpan di server yang sama!)._

#### B. Langkah Pemulihan Bencana (_Restore Procedure_)

**Syarat Mutlak:** Versi paket `gitlab-ce` pada server baru **harus sama persis** (hingga nomor _patch_ terakhir) dengan versi GitLab saat _backup_ dibuat!

1.  **Salin file arsip `.tar` ke `/var/opt/gitlab/backups/` dan ubah kepemilikannya menjadi user `git`:**

    ```
    sudo chown git:git /var/opt/gitlab/backups/1732890000_2026_11_29_17.5.1_gitlab_backup.tar

    ```
2. **Pulihkan file `/etc/gitlab/gitlab.rb` dan `/etc/gitlab/gitlab-secrets.json`**, lalu jalankan `sudo gitlab-ctl reconfigure`.
3.  **Hentikan proses yang terhubung ke database (`puma` dan `sidekiq`) sambil membiarkan PostgreSQL tetap berjalan:**

    ```
    sudo gitlab-ctl stop puma
    sudo gitlab-ctl stop sidekiq
    sudo gitlab-ctl status

    ```
4.  **Jalankan perintah `gitlab-backup restore` (tulis nama file tanpa akhiran `_gitlab_backup.tar`):**

    ```
    sudo gitlab-backup restore BACKUP=1732890000_2026_11_29_17.5.1

    ```
5.  **Konfigurasi ulang, hidupkan kembali seluruh layanan, dan verifikasi kesehatan sistem:**

    ```
    sudo gitlab-ctl reconfigure
    sudo gitlab-ctl restart
    sudo gitlab-rake gitlab:check SANITIZE=true

    ```

### 3. Pemeliharaan Server & Pembersihan Ruang Disk (_Housekeeping_)

Seiring berjalannya waktu, disk server GitLab dan GitLab Runner akan cepat penuh oleh tumpukan _Docker image_ lama dan _CI/CD artifacts_.

#### A. Perintah Administrasi Harian `gitlab-ctl`

* `sudo gitlab-ctl status`: Melihat status aktif seluruh layanan internal (`puma`, `sidekiq`, `postgresql`, `redis`, `gitaly`, `nginx`).
* `sudo gitlab-ctl tail`: Memantau seluruh file log layanan GitLab secara bersamaan (_real-time_).
* `sudo gitlab-ctl tail puma` atau `sudo gitlab-ctl tail nginx/gitlab_error.log`: Memantau log komponen spesifik.
* `sudo gitlab-ctl restart <nama_layanan>`: Me-restart satu layanan spesifik tanpa mematikan seluruh GitLab.

#### B. Pembersihan Sampah Container Registry (_Garbage Collection_)

Ketika pengguna menghapus _tag_ Docker image dari antarmuka web GitLab, lapisan (_layer_) fisiknya di disk tidak langsung terhapus sampai Anda menjalankan _Garbage Collection_:

```
# Menjalankan pembersihan layer image yang sudah tidak direferensikan (-m = menghapus manifest tak bertag)
sudo gitlab-ctl registry-garbage-collect -m

```

_(Sangat disarankan juga mengaktifkan **Cleanup Policies** di setiap proyek melalui **Settings**_ $\rightarrow$ _**Packages and registries** agar GitLab otomatis menghapus image sementara setelah 7–30 hari)._

### 4. Playbook Troubleshooting GitLab & CI/CD Runner

#### 1. Job CI/CD Macet dengan Pesan _"This job is stuck because you don't have any active runners..."_

* **Penyebab 1 (Ketidakcocokan Tag):** Job di `.gitlab-ci.yml` memiliki tag (misal `tags: [prod-docker]`), tetapi tidak ada Runner aktif yang memiliki tag tersebut.
* **Penyebab 2 (Protected Runner):** Runner Anda ditandai sebagai **Protected** (hanya mau menjalankan _job_ pada _Protected Branches_), sementara _pipeline_ Anda berjalan pada _branch_ fitur biasa (`feature/*`).
  * _Solusi:_ Buka menu Runner di GitLab (**Edit Runner**) dan centang opsi **"Run untagged jobs"** atau nonaktifkan sementara centang **"Protected"** jika Runner memang dipakai untuk semua _branch_.

#### 2. Error `x509: certificate signed by unknown authority` pada GitLab Runner

* **Penyebab:** Server GitLab Self-Managed atau Container Registry menggunakan sertifikat SSL internal perusahaan (_Self-Signed CA_), sehingga container _job_ di dalam Runner menolak terhubung karena tidak mengenali CA tersebut.
*   **Solusi:** Salin file sertifikat Root CA (`ca.crt`) ke server Runner, lalu daftarkan jalurnya di file `/etc/gitlab-runner/config.toml` pada blok `[[runners]]`:

    ```
    [[runners]]
      name = "ol9-docker-runner-01"
      url = "https://gitlab.company.com/"
      tls-ca-file = "/etc/gitlab-runner/certs/ca.crt"
      executor = "docker"

    ```

    Lalu restart layanan Runner: `sudo systemctl restart gitlab-runner`.

#### 3. Error `No space left on device` di Server GitLab Runner

* **Penyebab:** Sisa _Docker image_, _build cache_, dan _stopped containers_ menumpuk hingga menghabiskan seluruh partisi `/var/lib/docker` di mesin Runner.
*   **Solusi:** Bersihkan seluruh sampah Docker dan jadwalkan pembersihan mingguan melalui `cron`:

    ```
    sudo docker system prune -af --volumes

    ```

#### 4. Error `502 Whoops, GitLab is taking too much time to respond` di Browser

* **Penyebab Umum:**
  1. Layanan GitLab baru saja di-restart dan proses **Puma** (Ruby on Rails) masih melakukan pemanasan (_booting_ awal memakan waktu sekitar 45–60 detik).
  2. Server kehabisan RAM sehingga proses Puma dibunuh oleh _OOM Killer_ Linux.
*   **Langkah Cek:**

    ```
    sudo gitlab-ctl status
    free -h
    sudo gitlab-ctl tail puma
    ```
