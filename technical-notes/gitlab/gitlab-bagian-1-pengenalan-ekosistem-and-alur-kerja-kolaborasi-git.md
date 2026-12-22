# GitLab Bagian 1 - Pengenalan Ekosistem & Alur Kerja Kolaborasi Git

Dokumen ini merupakan bagian pertama dari seri panduan GitLab. Pembahasan dirancang secara mendalam mencakup arsitektur hierarki organisasi di GitLab, manajemen hak akses berbasis peran (_Role-Based Access Control_), konfigurasi autentikasi aman (SSH Ed25519 & Access Tokens), perintah esensial Git CLI beserta _flags_ operasionalnya, strategi _branching_ (_GitLab Flow_ vs _Trunk-Based Development_), serta praktik terbaik pengelolaan **Merge Request (MR)** dan perlindungan _branch_.

### 1. Ekosistem & Struktur Hierarki GitLab

GitLab tersedia dalam dua model penerapan:

1. **GitLab SaaS (`gitlab.com`):** Layanan _cloud_ yang dikelola sepenuhnya oleh GitLab Inc.
2. **GitLab Self-Managed:** Server GitLab yang diinstal dan dikelola sendiri di infrastruktur internal (tersedia edisi **Community Edition / CE** yang gratis dan _open-source_, serta **Enterprise Edition / EE** untuk fitur skala korporasi).

#### Hierarki Organisasi di GitLab

Untuk mengelola puluhan hingga ratusan repositori secara rapi di lingkungan perusahaan, GitLab menggunakan struktur hierarki bertingkat:

```
Instance (Server GitLab)
 └── Group (Misal: divisi-engineering)
      ├── Subgroup (Misal: backend-team)
      │    ├── Project: auth-service (Repositori Git + CI/CD + Container Registry)
      │    └── Project: payment-service
      └── Subgroup (Misal: infra-devops)
           └── Project: k8s-manifests

```

* **Group & Subgroup:** Berfungsi sebagai folder logis untuk mengelompokkan proyek, mewariskan hak akses anggota secara otomatis ke proyek di bawahnya, serta berbagi variabel CI/CD dan _Group Runners_.
* **Project:** Unit terkecil yang menampung kode sumber (repositori Git), _Issues_, _Merge Requests_, _CI/CD Pipelines_, _Container Registry_, dan _Package Registry_.

### 2. Manajemen Hak Akses & Roles di GitLab

Setiap anggota yang ditambahkan ke dalam _Group_ atau _Project_ diberikan salah satu dari 5 peran (_Roles_) standar dengan prinsip _Least Privilege_:

| **Role**          | **Hak Akses Utama & Batasan**                                                                                                                                                                                                            | **Target Pengguna**                                                   |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| **1. Guest**      | Hanya bisa melihat proyek publik/internal, membuat _Issue_, dan memberi komentar. **Tidak bisa** melihat atau melakukan `git clone` kode sumber.                                                                                         | Klien, tim bisnis, _Product Owner_ non-teknis.                        |
| **2. Reporter**   | Bisa membaca dan melakukan `git clone` kode sumber, melihat hasil _CI/CD pipeline_, dan melaporkan _bug_. **Tidak bisa** melakukan `git push` atau membuat _Merge Request_.                                                              | Tim QA (_Quality Assurance_), auditor keamanan, _stakeholder_ teknis. |
| **3. Developer**  | Bisa membuat _branch_ baru, melakukan `git push` ke _branch_ non-proteksi, membuat _Merge Request_, dan menjalankan _pipeline_ CI/CD. **Tidak bisa** melakukan `push` atau `merge` langsung ke _Protected Branch_ (`main`/`production`). | Software Engineer / Developer harian.                                 |
| **4. Maintainer** | Bisa melakukan `merge` ke _Protected Branch_, mengelola pengaturan proyek, menambah anggota (hingga level Maintainer), mengelola _CI/CD Variables_, dan membuat _Protected Tags_.                                                        | Tech Lead, Senior Engineer, DevOps Engineer.                          |
| **5. Owner**      | Akses penuh tingkat tertinggi di _Group_ atau _Project_, termasuk menghapus proyek/grup, mentransfer kepemilikan, dan mengatur penagihan/kebijakan keamanan grup.                                                                        | Engineering Manager, Head of IT / DevOps Lead.                        |

### 3. Konfigurasi Autentikasi Aman (SSH Keys & Access Tokens)

GitLab tidak mengizinkan autentikasi menggunakan kata sandi akun biasa saat melakukan `git clone` atau `git push` melalui HTTPS. Gunakan salah satu dari dua metode aman berikut:

#### A. Menggunakan SSH Key Modern (`Ed25519`) — Direkomendasikan untuk Developer

1.  **Buat pasangan kunci SSH Ed25519 di komputer lokal / workstation RHEL 9:**

    ```
    ssh-keygen -t ed25519 -C "budi@company.com"

    ```
2.  **Salin kunci publik (**_**Public Key**_**):**

    ```
    cat ~/.ssh/id_ed25519.pub

    ```
3. **Daftarkan ke GitLab:** Buka profil Anda di GitLab $\rightarrow$ **Preferences** $\rightarrow$ **SSH Keys** $\rightarrow$ **Add new key**, tempelkan kunci publik, tentukan tanggal kedaluwarsa (_Expiration date_), lalu klik **Add key**.
4.  **Uji koneksi SSH:**

    ```
    ssh -T git@gitlab.company.com
    # Output sukses: Welcome to GitLab, @budi!

    ```

#### B. Menggunakan Access Tokens (Untuk Otomasi & Skrip CLI)

* **Personal Access Token (PAT):** Token terikat pada akun pengguna pribadi untuk mengakses GitLab API atau melakukan operasi Git via HTTPS.
* **Project / Group Access Token:** Token yang terikat pada proyek/grup tertentu (bukan akun manusia), sehingga skrip otomasi tidak akan rusak ketika seorang karyawan keluar dari perusahaan.
* **Deploy Token:** Token khusus _read-only_ untuk menarik kode (`read_repository`) atau mengunduh image (`read_registry`) dari server produksi tanpa memberikan akses ke API GitLab.

### 4. Perintah Esensial Git CLI & Rincian Flags Operasional

Berikut adalah perintah-perintah Git CLI yang wajib dikuasai untuk kolaborasi tim yang bersih dan bebas konflik:

#### A. Mengambil & Memperbarui Kode dari Remote

* `git clone <url_repo> [--depth 1]`: Mengunduh repositori ke lokal. Flag `--depth 1` (_shallow clone_) hanya mengunduh 1 _commit_ terakhir saja (sangat menghemat waktu dan kuota saat menarik repositori berukuran gigabyte di server atau CI/CD).
* `git fetch --all --prune`: Mengambil daftar _branch_ dan _commit_ terbaru dari server tanpa mengubah kode lokal Anda, sekaligus menghapus referensi _remote branch_ lokal yang sudah dihapus di GitLab (`--prune` / `-p`).
* `git pull --rebase origin main`: Mengambil perubahan terbaru dari `main` dan menaruh ulang _commit_ lokal Anda di atasnya secara linear (menghindari munculnya _merge commit_ sampah seperti _"Merge branch 'main' into feature-x"_).

#### B. Manajemen Branch & Commit

* `git switch -c feature/login-api` (atau `git checkout -b feature/login-api`): Membuat _branch_ baru sekaligus langsung berpindah ke _branch_ tersebut.
* `git commit -m "feat(auth): tambah validasi token JWT"`: Menyimpan perubahan ke riwayat Git (disarankan mengikuti standar _Conventional Commits_: `feat:`, `fix:`, `docs:`, `refactor:`, `chore:`).
* `git commit --amend --no-edit`: Menambahkan perubahan yang terlupa ke dalam _commit_ terakhir tanpa mengubah pesan _commit_-nya _(jangan lakukan ini jika commit sudah di-push ke branch bersama!)_.
* `git push -u origin feature/login-api`: Mengirimkan _branch_ baru ke GitLab dan mengatur _upstream tracking_ (`-u`) agar ke depannya cukup mengetik `git push`.

#### C. Menyimpan Pekerjaan Sementara & Memindahkan Commit

* `git stash push -m "wip: kerjakan validasi form"`: Menyimpan sementara perubahan yang belum siap di-_commit_ agar Anda bisa berpindah ke _branch_ lain untuk memperbaiki _bug_ mendesak.
* `git stash pop`: Mengembalikan perubahan yang disimpan di _stash_ paling atas dan menghapusnya dari daftar _stash_.
* `git cherry-pick <commit-hash>`: Menyalin satu _commit_ spesifik dari suatu _branch_ dan menerapkannya ke _branch_ aktif saat ini (sangat berguna untuk menerapkan perbaikan _hotfix_ dari _branch_ produksi ke _branch_ pengembangan).

#### D. Membatalkan Perubahan dengan Aman (`revert` vs `reset`)

* `git revert <commit-hash>`: **Aman untuk branch bersama (`main`).** Membuat sebuah _commit_ baru yang secara kebalikan membatalkan efek dari `<commit-hash>` tanpa menghapus riwayat sejarah Git.
* `git reset --soft HEAD~1`: Membatalkan 1 _commit_ terakhir di lokal, tetapi tetap mempertahankan seluruh perubahan kode di area _Staging_ (`git status` hijau).
* `git reset --hard origin/main`: **Destruktif!** Menghapus seluruh perubahan lokal yang belum di-_push_ dan memaksa kode lokal sama persis 100% dengan `origin/main`.

### 5. Strategi Branching: GitLab Flow vs Trunk-Based Development

#### 1. GitLab Flow (Environment Branches)

Cocok untuk tim yang memiliki tahapan rilis terpisah (`staging` dan `production`):

* **`main`:** Selalu berisi kode yang siap diuji di lingkungan _staging/integration_.
* **Feature Branches (`feature/*`, `fix/*`):** Dibuat dari `main`. Setelah selesai, digabungkan kembali ke `main` melalui **Merge Request** dan otomatis di-_deploy_ ke lingkungan _Staging_.
* **`production` (atau `release/*`):** Ketika kode di `main` sudah lolos pengujian QA, dibuat _Merge Request_ dari `main` ke `production` untuk memicu rilis ke server produksi.

#### 2. Trunk-Based Development (Direkomendasikan untuk CI/CD Modern)

* Hanya ada **satu&#x20;**_**branch**_**&#x20;utama jangka panjang (`main`)**.
* Developer membuat _branch_ fitur berumur pendek (_short-lived branches_, maksimal 1–2 hari), lalu menggabungkannya ke `main` via _Merge Request_ yang dilindungi oleh pengujian otomatis (_CI Pipeline_).
* Rilis ke produksi dilakukan dengan membuat **Git Tag** berformat _Semantic Versioning_ (misal: `v1.4.2`).

### 6. Merge Request (MR), Protected Branches, & Penyelesaian Konflik

#### Aturan Perlindungan Branch (`Protected Branches`)

Masuk ke **Settings** $\rightarrow$ **Repository** $\rightarrow$ **Protected branches** pada proyek GitLab untuk mengamankan `main` dan `production`:

* **Allowed to merge:** Atur hanya ke **Maintainers**.
* **Allowed to push and merge:** Atur ke **No one** (memaksa seluruh perubahan kode—termasuk oleh Maintainer—wajib melewati proses _Merge Request_ dan _CI Pipeline_).
* **Require approval from code owners:** Aktifkan agar setiap MR wajib ditinjau dan disetujui (_Approve_) minimal oleh 1–2 rekan tim sebelum tombol _Merge_ aktif.

#### Langkah Menyelesaikan Merge Conflict di Lokal

Ketika dua developer mengubah baris kode yang sama pada file yang sama, GitLab akan menahan proses _Merge_ dan meminta penyelesaian konflik:

```
# 1. Pastikan branch lokal Anda memiliki daftar commit terbaru dari server
git fetch origin

# 2. Pindah ke branch fitur Anda dan gabungkan perubahan terbaru dari 'main'
git switch feature/pembayaran
git merge origin/main

# 3. Buka file yang bertanda CONFLICT di editor, pilih kode yang benar, dan hapus penanda <<<<<<<, =======, >>>>>>>
# 4. Tandai konflik sudah selesai dan selesaikan merge
git add .
git commit -m "chore: resolve merge conflict with main"
git push origin feature/pembayaran
```
