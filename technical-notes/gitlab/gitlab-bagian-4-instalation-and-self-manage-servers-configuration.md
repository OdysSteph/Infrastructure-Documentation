# GitLab Bagian 4 - Instalation & Self Manage Servers Configuration

Dokumen ini membahas panduan lengkap pembangunan dan konfigurasi server **GitLab Self-Managed** (_GitLab Community Edition / Enterprise Edition_) secara mandiri di atas sistem operasi **Red Hat Enterprise Linux / Oracle Linux 9** maupun **Docker**. Pembahasan mencakup perencanaan kapasitas hardware, arsitektur komponen internal paket Omnibus, konfigurasi file utama `/etc/gitlab/gitlab.rb`, integrasi dengan Nginx Reverse Proxy & SSL eksternal, hingga instalasi dan pendaftaran **GitLab Runner**.

### 1. Perencanaan Kapasitas & Arsitektur Internal Omnibus

GitLab bukanlah sekadar penyimpan file Git biasa, melainkan platform DevOps menyeluruh (_all-in-one_). Ketika Anda menginstal paket resmi **GitLab Omnibus**, di dalamnya sudah terbundel belasan layanan mikro yang saling terintegrasi secara otomatis:

* **Nginx:** _Web server_ dan _reverse proxy_ internal bawaan GitLab.
* **Puma:** _Application server_ berbasis Ruby on Rails yang melayani antarmuka web dan API GitLab.
* **Sidekiq:** _Background job processor_ untuk menjalankan antrean tugas asinkron (pengiriman email, pemrosesan pipeline CI/CD, _merge request_).
* **PostgreSQL:** Database relasional utama untuk menyimpan data pengguna, _issues_, _merge requests_, dan metadata proyek.
* **Redis:** Penyimpanan _in-memory_ untuk _session cache_ dan antrean pekerjaan Sidekiq.
* **Gitaly:** Layanan RPC yang menangani seluruh operasi baca/tulis repositori Git di disk secara langsung.
* **GitLab Workhorse:** _Smart reverse proxy_ yang menangani permintaan HTTP berukuran besar (seperti `git push`, `git pull`, dan unggahan _CI artifacts_) agar tidak membebani proses Puma.

#### Kebutuhan Spesifikasi Hardware Minimal

Karena banyaknya layanan inti yang berjalan bersamaan di dalam satu server:

* **CPU:** Minimal **4 vCPU** (mendukung hingga $\sim 100$ pengguna aktif).
* **RAM:** Minimal **4 GB RAM** (wajib disertai minimal **2–4 GB Swap**; sangat direkomendasikan **8 GB RAM** agar proses berjalan mulus tanpa risiko _OOMKilled_).
* **Storage:** SSD/NVMe minimal **50 GB** (sesuaikan dengan ukuran repositori dan artefak _Container Registry_).
* **Catatan Penting Arsitektur:** Jangan menginstal **GitLab Runner** di dalam mesin virtual/server yang sama dengan **GitLab Server**, karena proses _build_ CI/CD dapat menyedot 100% CPU/RAM dan melumpuhkan antarmuka utama GitLab.

### 2. Metode 1: Instalasi GitLab CE di Red Hat / Oracle Linux 9

#### Langkah 1: Instalasi Dependensi & Konfigurasi Firewalld

1.  **Instal paket pendukung (`curl`, `policycoreutils`, `openssh-server`, `perl`):**

    ```
    sudo dnf install -y curl policycoreutils openssh-server openssh-clients perl
    sudo systemctl enable --now sshd

    ```
2.  **Buka port HTTP (`80`), HTTPS (`443`), dan SSH (`22`) pada Firewalld:**

    ```
    sudo firewall-cmd --permanent --add-service=http
    sudo firewall-cmd --permanent --add-service=https
    sudo firewall-cmd --permanent --add-service=ssh
    sudo firewall-cmd --reload

    ```

#### Langkah 2: Menambahkan Repositori Resmi GitLab & Menginstal Paket

1.  **Tambahkan repositori resmi GitLab Community Edition (`gitlab-ce`):**

    ```
    curl -sS https://packages.gitlab.com/install/repositories/gitlab/gitlab-ce/script.rpm.sh | sudo bash

    ```
2.  **Instal paket `gitlab-ce` dengan langsung menetapkan URL akses utamanya (`EXTERNAL_URL`):**

    ```
    # Jika menggunakan domain dengan SSL otomatis Let's Encrypt:
    sudo EXTERNAL_URL="https://gitlab.company.com" dnf install -y gitlab-ce

    # Atau jika masih menggunakan HTTP / IP lokal internal tanpa SSL publik:
    sudo EXTERNAL_URL="http://10.10.1.30" dnf install -y gitlab-ce

    ```

    _(Proses instalasi dan konfigurasi awal memakan waktu sekitar 3–5 menit)._

#### Langkah 3: Mengambil Password Awal User `root`

Setelah instalasi selesai, GitLab secara otomatis membuatkan kata sandi acak sementara untuk akun administrator **`root`**, yang berlaku selama **24 jam**:

```
sudo cat /etc/gitlab/initial_root_password

```

_(Segera login ke antarmuka web menggunakan username `root` dan kata sandi tersebut, lalu ubah password-nya melalui menu **User Settings**_ $\rightarrow$ _**Password**)._

### 3. Metode 2: Instalasi GitLab CE Menggunakan Docker Compose

Jika Anda ingin menjalankan GitLab di atas lingkungan container Docker pada Oracle Linux 9 (perhatikan flag `:Z` pada _bind mount_ volume agar lolos kebijakan SELinux):

```
services:
  gitlab:
    image: gitlab/gitlab-ce:latest
    container_name: gitlab-server
    restart: always
    hostname: 'gitlab.company.com'
    environment:
      GITLAB_OMNIBUS_CONFIG: |
        external_url 'http://gitlab.company.com'
        gitlab_rails['gitlab_shell_ssh_port'] = 2222
        # Optimasi penghematan RAM untuk server skala kecil (4GB - 8GB RAM)
        puma['worker_processes'] = 2
        sidekiq['concurrency'] = 10
        prometheus_monitoring['enable'] = false
    ports:
      - '80:80'
      - '443:443'
      # Gunakan port 2222 untuk Git SSH agar tidak bentrok dengan port 22 milik SSH server host!
      - '2222:22'
    volumes:
      - '/srv/gitlab/config:/etc/gitlab:Z'
      - '/srv/gitlab/logs:/var/log/gitlab:Z'
      - '/srv/gitlab/data:/var/opt/gitlab:Z'
    shm_size: '256m'

```

### 4. Konfigurasi Utama di `/etc/gitlab/gitlab.rb`

Seluruh pengaturan server GitLab Omnibus dikendalikan melalui satu file terpusat: **`/etc/gitlab/gitlab.rb`**. Setiap kali Anda mengubah file ini, Anda **wajib** menjalankan perintah **`sudo gitlab-ctl reconfigure`** agar perubahan diterapkan ke seluruh layanan internal.

#### A. Mengaktifkan SSL/TLS Gratis Bawaan (Let's Encrypt)

Jika server GitLab Anda memiliki domain publik dan port `80` serta `443` dapat diakses dari internet:

```
external_url 'https://gitlab.company.com'

letsencrypt['enable'] = true
letsencrypt['contact_emails'] = ['admin@company.com']
letsencrypt['auto_renew'] = true
letsencrypt['auto_renew_hour'] = 2
letsencrypt['auto_renew_minute'] = 30

```

#### B. Menjalankan GitLab di Belakang Nginx Reverse Proxy Eksternal

Jika di server Anda sudah berjalan layanan **Nginx eksternal** di port `80`/`443` (seperti pada seri Nginx sebelumnya), Anda dapat mematikan Nginx bawaan GitLab atau membuat Nginx internal mendengarkan pada port lokal (misal `8081`):

1.  **Edit `/etc/gitlab/gitlab.rb`:**

    ```
    # Tetap tulis URL publik yang diakses pengguna (termasuk https jika Nginx eksternal memakai SSL)
    external_url 'https://gitlab.company.com'

    # Nonaktifkan HTTPS internal GitLab karena terminasi SSL dilakukan oleh Nginx eksternal
    nginx['listen_port'] = 8081
    nginx['listen_https'] = false

    ```

    Terapkan dengan: `sudo gitlab-ctl reconfigure`.
2.  **Konfigurasi Virtual Host pada Nginx Eksternal (`/etc/nginx/conf.d/gitlab.conf`):**

    ```
    server {
        listen 443 ssl;
        http2 on;
        server_name gitlab.company.com;

        ssl_certificate     /etc/pki/tls/certs/gitlab.company.com.fullchain.pem;
        ssl_certificate_key /etc/pki/tls/private/gitlab.company.com.key;

        # Izinkan unggahan file/artefak Git berukuran besar
        client_max_body_size 0;

        location / {
            proxy_pass http://127.0.0.1:8081;
            proxy_http_version 1.1;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection "upgrade";
        }
    }

    ```

#### C. Konfigurasi Email Notifikasi (SMTP)

Agar GitLab dapat mengirimkan email reset password, undangan anggota, dan notifikasi _Merge Request_:

```
gitlab_rails['smtp_enable'] = true
gitlab_rails['smtp_address'] = "smtp.gmail.com"
gitlab_rails['smtp_port'] = 587
gitlab_rails['smtp_user_name'] = "noreply@company.com"
gitlab_rails['smtp_password'] = "app-password-anda"
gitlab_rails['smtp_domain'] = "company.com"
gitlab_rails['smtp_authentication'] = "login"
gitlab_rails['smtp_enable_starttls_auto'] = true
gitlab_rails['gitlab_email_from'] = 'noreply@company.com'

```

#### D. Mengaktifkan GitLab Container Registry

Untuk menyimpan Docker image secara internal di dalam proyek GitLab:

```
registry_external_url 'https://registry.gitlab.company.com'
gitlab_rails['registry_enabled'] = true

```

### 5. Instalasi & Pendaftaran GitLab Runner (Server Terpisah)

Untuk mengeksekusi pipeline `.gitlab-ci.yml`, siapkan server pekerja terpisah yang sudah terinstal **Docker Engine** (lihat seri Docker Bagian 1), lalu pasang paket **`gitlab-runner`**:

#### Langkah 1: Instal Paket `gitlab-runner` di RHEL / Oracle Linux 9

```
# 1. Tambahkan repositori resmi GitLab Runner
curl -L "https://packages.gitlab.com/install/repositories/runner/gitlab-runner/script.rpm.sh" | sudo bash

# 2. Instal gitlab-runner
sudo dnf install -y gitlab-runner

# 3. Pastikan layanan aktif
sudo systemctl enable --now gitlab-runner

```

#### Langkah 2: Membuat & Mendaftarkan Runner Baru (`gitlab-runner register`)

Pada GitLab modern (versi 16+), pendaftaran Runner menggunakan **Runner Authentication Token** (`glrt-...`) yang dibuat melalui antarmuka web:

1. Buka antarmuka web GitLab $\rightarrow$ masuk ke **Admin Area** $\rightarrow$ **CI/CD** $\rightarrow$ **Runners** (atau masuk ke _Group/Project_ $\rightarrow$ _Settings_ $\rightarrow$ _CI/CD_ $\rightarrow$ _Runners_).
2. Klik tombol **New instance runner**, isi _Tags_ (misal: `docker, linux, prod`), lalu salin token yang muncul (`glrt-xxxxxxxxxxxx`).
3.  Jalankan perintah pendaftaran di server Runner:

    ```
    sudo gitlab-runner register \
      --non-interactive \
      --url "https://gitlab.company.com/" \
      --token "glrt-xxxxxxxxxxxx" \
      --executor "docker" \
      --docker-image "alpine:3.20" \
      --description "ol9-docker-runner-01"

    ```

    _Flag Penting:_

    * `--executor "docker"` : Menjalankan setiap _job_ CI/CD di dalam container Docker yang terisolasi dan bersih.
    * `--docker-image` : _Image_ default yang digunakan jika suatu _job_ di `.gitlab-ci.yml` tidak mendefinisikan kata kunci `image:`.
4.  **Verifikasi Status Runner:**

    ```
    sudo gitlab-runner verify
    sudo gitlab-runner list

    ```

    _(Pastikan pada halaman web GitLab muncul ikon lingkaran hijau bertuliskan **Online** di samping nama Runner Anda)._
