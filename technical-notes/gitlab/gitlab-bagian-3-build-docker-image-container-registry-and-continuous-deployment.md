# GitLab Bagian 3 - Build Docker Image, Container Registry, & Continuous Deployment

Dokumen ini merupakan bagian ketiga dari seri panduan GitLab. Pembahasan menghubungkan alur kerja CI/CD GitLab secara langsung dengan ekosistem **Docker**, **Red Hat / Oracle Linux 9**, dan **Kubernetes**. Cakupan materi meliputi penggunaan **GitLab Container Registry**, tiga metode membangun _Docker image_ di dalam pipeline (**Docker-in-Docker**, **Socket Binding**, dan **Kaniko**), _Continuous Deployment_ (CD) otomatis ke server Linux via SSH, pengelolaan **Environments**, serta _deployment_ ke klaster Kubernetes.

### 1. GitLab Container Registry & Variabel Bawaan

Setiap proyek di GitLab dilengkapi dengan **Container Registry** pribadi bawaan untuk menyimpan _Docker image_ hasil _build_ CI/CD secara aman tanpa perlu membayar layanan _registry_ eksternal.

#### Variabel Bawaan Otomatis di Setiap Job CI/CD

GitLab otomatis menyuntikkan kredensial sementara ke dalam setiap _job_ sehingga Anda tidak perlu menuliskan username/password secara manual:

* **`$CI_REGISTRY`:** Alamat domain registry GitLab (misal: `registry.gitlab.company.com`).
* **`$CI_REGISTRY_IMAGE`:** Alamat lengkap repositori image untuk proyek tersebut (misal: `registry.gitlab.company.com/backend-team/auth-service`).
* **`$CI_REGISTRY_USER` & `$CI_REGISTRY_PASSWORD`:** Kredensial sementara yang otomatis aktif selama _job_ berjalan dan langsung hangus setelah _job_ selesai.
* **`$CI_COMMIT_SHORT_SHA`:** 8 karakter pertama dari hash _commit_ Git (sangat ideal digunakan sebagai _immutable tag_ versi image).

### 2. Tiga Metode Membangun Docker Image di dalam CI/CD

Ketika GitLab Runner menggunakan _Docker Executor_, proses _job_ sudah berjalan di dalam sebuah container. Untuk membangun _Docker image_ baru dari dalam lingkungan container tersebut, terdapat tiga pendekatan utama:

#### Metode 1: Docker-in-Docker (`docker:dind`) — Standar Resmi GitLab

Menjalankan daemon Docker terpisah sebagai _service container_ di samping container utama _job_. _(Membutuhkan pengaturan `privileged = true` pada konfigurasi `/etc/gitlab-runner/config.toml` di server Runner)_.

```
build-docker-dind:
  stage: build
  image: docker:27.3.1
  services:
    - docker:27.3.1-dind
  variables:
    # Mengaktifkan komunikasi TLS aman antara klien Docker dan service dind
    DOCKER_TLS_CERTDIR: "/certs"
  before_script:
    - echo "$CI_REGISTRY_PASSWORD" | docker login $CI_REGISTRY -u $CI_REGISTRY_USER --password-stdin
  script:
    - docker build -t $CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA -t $CI_REGISTRY_IMAGE:latest .
    - docker push $CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA
    - docker push $CI_REGISTRY_IMAGE:latest
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH

```

#### Metode 2: Kaniko (`gcr.io/kaniko-project/executor`) — Tanpa `privileged` (Best Practice Keamanan)

**Kaniko** adalah alat _open-source_ dari Google yang mampu membangun _Docker image_ dari `Dockerfile` dan mendorongnya ke _registry_ **sepenuhnya di&#x20;**_**user-space**_**&#x20;tanpa membutuhkan Docker Daemon dan tanpa hak akses `privileged`**. Sangat direkomendasikan untuk _Kubernetes Executor_ atau lingkungan dengan kebijakan keamanan ketat.

```
build-docker-kaniko:
  stage: build
  image:
    name: gcr.io/kaniko-project/executor:v1.23.2-debug
    entrypoint: [""]
  script:
    # Membuat file konfigurasi autentikasi registry untuk Kaniko
    - mkdir -p /kaniko/.docker
    - echo "{\"auths\":{\"${CI_REGISTRY}\":{\"auth\":\"$(printf "%s:%s" "${CI_REGISTRY_USER}" "${CI_REGISTRY_PASSWORD}" | base64 | tr -d '\n')\"}}}" > /kaniko/.docker/config.json
    # Membangun dan langsung mengirim image ke GitLab Container Registry
    - /kaniko/executor
      --context "${CI_PROJECT_DIR}"
      --dockerfile "${CI_PROJECT_DIR}/Dockerfile"
      --destination "${CI_REGISTRY_IMAGE}:${CI_COMMIT_SHORT_SHA}"
      --destination "${CI_REGISTRY_IMAGE}:latest"
      --cache=true
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH

```

#### Metode 3: Docker Socket Binding (`/var/run/docker.sock`)

Me-mount soket Docker milik server host langsung ke dalam container _job_ (`volumes = ["/var/run/docker.sock:/var/run/docker.sock"]` di `config.toml`).

* **Kelebihan:** _Build_ sangat cepat karena langsung memanfaatkan _layer cache_ Docker di server host.
* **Kekurangan:** Risiko keamanan tinggi (container _job_ memiliki kendali penuh atas Docker daemon di mesin host); hindari penggunaan metode ini untuk repositori yang dapat diubah oleh pihak eksternal.

### 3. Continuous Deployment (CD) ke Server RHEL / Oracle Linux 9 via SSH

Setelah _image_ berhasil diunggah ke _GitLab Container Registry_, langkah berikutnya adalah menyuruh server aplikasi (RHEL / Oracle Linux 9 yang menjalankan Docker Compose) menarik _image_ versi terbaru dan me-restart container secara otomatis tanpa _downtime_.

#### Persiapan di Server Target (RHEL / Oracle Linux 9):

1.  Buat user khusus untuk _deployment_ (misal `deploy-user`) dan masukkan ke grup `docker`:

    ```
    sudo useradd -m -G docker deploy-user

    ```
2. Buat kunci SSH khusus CI/CD (tanpa _passphrase_), simpan _Public Key_ ke `/home/deploy-user/.ssh/authorized_keys`, dan simpan _Private Key_ sebagai **CI/CD Variable** bertipe _File_ atau _Masked Variable_ bernama `SSH_PRIVATE_KEY` di GitLab (**Settings** $\rightarrow$ **CI/CD** $\rightarrow$ **Variables**).
3. Login satu kali di server target menggunakan **Deploy Token** GitLab (`docker login registry.gitlab.company.com`) agar server selalu memiliki izin menarik _image_ dari _registry_.

#### Contoh Job Continuous Deployment di `.gitlab-ci.yml`

```
deploy-to-ol9-server:
  stage: deploy
  image: alpine:3.20
  environment:
    name: production
    url: https://api.company.com
  before_script:
    - apk add --no-cache openssh-client
    - eval $(ssh-agent -s)
    # Memuat Private Key dari CI/CD Variable ke dalam ssh-agent memori
    - echo "$SSH_PRIVATE_KEY" | tr -d '\r' | ssh-add -
    - mkdir -p ~/.ssh && chmod 700 ~/.ssh
    # Memverifikasi fingerprint host server tujuan (atau gunakan ssh-keyscan)
    - ssh-keyscan -H "$PROD_SERVER_IP" >> ~/.ssh/known_hosts
    - chmod 644 ~/.ssh/known_hosts
  script:
    - |
      ssh deploy-user@$PROD_SERVER_IP "
        cd /opt/myapp &&
        export IMAGE_TAG=$CI_COMMIT_SHORT_SHA &&
        docker compose pull backend-api &&
        docker compose up -d --remove-orphans backend-api &&
        docker image prune -f
      "
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
      when: manual

```

### 4. Pengelolaan Environments & Review Apps

Kata kunci **`environment:`** di dalam `.gitlab-ci.yml` memungkinkan GitLab melacak versi kode mana yang sedang berjalan di setiap lingkungan (`development`, `staging`, `production`) melalui menu **Operate** $\rightarrow$ **Environments**:

* **Riwayat Deployment & Rollback Satu Klik:** Jika rilis terbaru di `production` mengalami _bug_, tim operasional dapat langsung membuka menu **Environments** dan menekan tombol **Rollback** untuk menjalankan ulang _job deployment_ dengan versi _commit_ sebelumnya secara instan.
* **Dynamic Environments (Review Apps):** Untuk setiap _Merge Request_, GitLab dapat otomatis membuat lingkungan pratinjau sementara (misal `review/mr-42` dengan URL `https://mr-42.staging.company.com`) dan otomatis menghapusnya (`on_stop`) begitu _Merge Request_ ditutup atau digabungkan.

### 5. Continuous Deployment ke Klaster Kubernetes

Terdapat dua arsitektur utama untuk melakukan _deployment_ dari GitLab CI/CD ke klaster Kubernetes:

#### Pendekatan A: Push-Based Deployment (`kubectl` / `helm` dari Pipeline)

Simpan isi file `kubeconfig` (dengan hak akses _ServiceAccount_ terbatas hanya pada _namespace_ tujuan) ke dalam CI/CD Variable bertipe **File** bernama `KUBECONFIG_DATA`:

```
deploy-to-k8s:
  stage: deploy
  image:
    name: alpine/helm:3.16.2
    entrypoint: [""]
  environment:
    name: production
  script:
    - mkdir -p ~/.kube
    - cat "$KUBECONFIG_DATA" > ~/.kube/config
    - chmod 600 ~/.kube/config
    # Melakukan zero-downtime upgrade menggunakan Helm dengan fitur otomatis rollback (--atomic)
    - helm upgrade --install backend-api ./charts/backend-api
      --namespace production
      --create-namespace
      --set image.repository=$CI_REGISTRY_IMAGE
      --set image.tag=$CI_COMMIT_SHORT_SHA
      --atomic
      --timeout 5m
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH

```

#### Pendekatan B: Pull-Based GitOps (`GitLab Agent for Kubernetes`)

Untuk keamanan klaster produksi tingkat lanjut tanpa perlu membuka port API Server Kubernetes (`6443`) ke luar atau menyimpan kredensial `kubeconfig` di CI/CD Variables:

1. Pasang **GitLab Agent (`agentk`)** di dalam klaster Kubernetes Anda menggunakan Helm.
2. `agentk` membangun koneksi terenkripsi keluar (_outbound_) menuju GitLab Server.
3. Setiap kali _pipeline_ memperbarui tag versi _image_ di repositori manifest Kubernetes (GitOps repo), `agentk` otomatis mendeteksi
