# Kubernetes Bagian 1 - Introduction, Cluster Architecture, & Basic CLI (kubectl)

Dokumen ini merupakan bagian pertama dari seri panduan Kubernetes (sering disingkat **K8s**). Pembahasan mencakup alasan dibutuhkannya orkestrasi container, arsitektur internal komponen _Control Plane_ dan _Worker Nodes_, langkah instalasi `kubectl` dan klaster ringan untuk latihan di Red Hat / Oracle Linux 9, manajemen akses multi-klaster (`kubeconfig`), serta perbedaan pendekatan _Imperative_ vs _Declarative_.

### 1. Mengapa Butuh Kubernetes jika Sudah Ada Docker?

Docker dan Docker Compose sangat andal untuk menjalankan beberapa container di **satu server tunggal**. Namun, ketika aplikasi tumbuh menjadi puluhan atau ratusan layanan di atas banyak server (_multi-host_), muncul masalah yang tidak bisa diselesaikan oleh Docker biasa:

* **Single Point of Failure:** Jika satu server fisik/VM tempat Docker berjalan mati (_crash_), seluruh container di dalamnya ikut mati dan tidak otomatis pindah ke server lain.
* **Auto-Scaling & Load Balancing Otomatis:** Docker tidak secara otomatis menambah jumlah replika container saat trafik CPU/RAM melonjak, lalu menguranginya kembali saat sepi.
* **Self-Healing:** Jika sebuah proses container mengalami _hang_ (meski proses utamanya belum _exit_), Docker tidak otomatis menggantinya dengan container baru yang sehat.
* **Zero-Downtime Rolling Updates & Rollback:** Memperbarui versi aplikasi di puluhan server secara bertahap dan membatalkannya seketika jika ditemukan _bug_.

**Kubernetes** adalah sistem orkestrasi container _open-source_ yang mengotomatiskan proses _deployment_, _scaling_, jaringan, dan pemulihan mandiri (_self-healing_) di atas sekumpulan server (**Cluster**).

### 2. Arsitektur Cluster Kubernetes (Control Plane vs Worker Nodes)

Sebuah **Kubernetes Cluster** terdiri dari dua jenis mesin/node utama: **Control Plane** (otak pengatur klaster) dan **Worker Nodes** (mesin pekerja tempat aplikasi berjalan).

#### A. Komponen Control Plane (Master Node)

1. **`kube-apiserver` (Pintu Gerbang Utama):**
   * Satu-satunya komponen yang berinteraksi langsung dengan pengguna (`kubectl`), komponen internal K8s, dan layanan eksternal melalui REST API.
   * Melakukan autentikasi, otorisasi (RBAC), dan validasi setiap permintaan sebelum menyimpannya ke database klaster.
2. **`etcd` (Database Klaster / Source of Truth):**
   * Penyimpanan data _key-value_ terdistribusi yang sangat konsisten.
   * Menyimpan seluruh _state_ (keadaan), konfigurasi, daftar Pod, Secret, dan jaringan klaster. Jika `etcd` hilang tanpa _backup_, seluruh klaster hilang.
3. **`kube-scheduler` (Penjadwal Beban Kerja):**
   * Memantau Pod baru yang belum memiliki tempat tinggal (_unassigned_).
   * Memilih _Worker Node_ terbaik untuk menjalankan Pod tersebut berdasarkan ketersediaan CPU/RAM, kebijakan _affinity/anti-affinity_, dan aturan _taints/tolerations_.
4. **`kube-controller-manager` (Pengendali Desired State):**
   * Menjalankan berbagai _controller loop_ di latar belakang yang terus membandingkan **Current State** (keadaan nyata saat ini) dengan **Desired State** (keadaan yang diinginkan).
   * Contoh: _Node Controller_ (mendeteksi jika ada node mati), _ReplicaSet Controller_ (memastikan jumlah Pod selalu sesuai target, misalnya 3 replika).

#### B. Komponen Worker Nodes (Mesin Tempat Aplikasi Berjalan)

1. **`kubelet` (Agen Utama di Setiap Node):**
   * Berjalan sebagai layanan `systemd` di setiap Worker Node.
   * Menerima instruksi spesifikasi Pod (_PodSpec_) dari `kube-apiserver` dan memastikan container di dalam Pod tersebut berjalan sehat. Jika container mati, `kubelet` melaporkannya dan menjalankannya ulang.
2. **`kube-proxy` (Pengatur Lalu Lintas Jaringan Node):**
   * Mengelola aturan jaringan (`iptables` atau `IPVS`) di level sistem operasi pada setiap node agar komunikasi jaringan menuju _Service_ dan _Pod_ dapat diteruskan dengan benar.
3. **Container Runtime (`containerd` / `CRI-O`):**
   * Perangkat lunak tingkat rendah yang benar-benar menarik _image_ dari registry dan menjalankan container di atas kernel Linux. _(Catatan: Kubernetes tidak lagi menggunakan Docker Engine secara langsung sebagai runtime, melainkan langsung berkomunikasi dengan `containerd` melalui standar CRI)._

#### Alur Kerja Saat Menjalankan Aplikasi (`kubectl apply`)

1. Admin menjalankan perintah `kubectl apply -f deployment.yaml`.
2. `kube-apiserver` memvalidasi file YAML tersebut dan mencatat _Desired State_ ke dalam **`etcd`**.
3. `kube-controller-manager` melihat ada definisi _Deployment_ baru dan menciptakan objek _Pod_ yang belum terjadwal.
4. `kube-scheduler` melihat ada _Pod_ tanpa node, menghitung node dengan resource terbaik, lalu menetapkan node tujuan ke `kube-apiserver`.
5. `kubelet` di _Worker Node_ terpilih melihat ada tugas Pod baru untuknya, memerintahkan **`containerd`** untuk mengunduh _image_ dan menjalankan container, lalu melapor kembali ke `kube-apiserver`.

### 3. Instalasi `kubectl` & Setup Cluster Latihan di RHEL / Oracle Linux 9

Untuk belajar dan menguji konfigurasi Kubernetes secara lokal di satu server Red Hat / Oracle Linux 9 tanpa membutuhkan banyak VM, **K3s** (distribusi Kubernetes ringan bersertifikat CNCF) atau **Minikube** adalah pilihan paling efisien.

#### A. Instalasi `kubectl` (CLI Resmi Kubernetes)

```
# 1. Unduh binary kubectl versi stabil terbaru
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"

# 2. Pasang binary ke /usr/local/bin dengan permission eksekusi
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
rm -f kubectl

# 3. Verifikasi instalasi
kubectl version --client
```

#### B. Setup Cluster Lokal Cepat Menggunakan K3s (Cocok untuk OL9 / RHEL 9)

```
# 1. Instal K3s (otomatis memasang Control Plane + Worker + containerd + CoreDNS)
curl -sfL https://get.k3s.io | sh -

# 2. Salin konfigurasi akses klaster (kubeconfig) ke direktori user biasa agar tidak perlu sudo
mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown $(id -u):$(id -g) ~/.kube/config
chmod 600 ~/.kube/config

# 3. Verifikasi bahwa klaster sudah aktif dan berstatus 'Ready'
kubectl get nodes
```

_(Output yang diharapkan: status node tercatat **`Ready`** dalam waktu sekitar 20–30 detik)._

### 4. Manajemen Koneksi Multi-Cluster (`kubeconfig` & Contexts)

Dalam dunia nyata, seorang engineer sering mengelola beberapa klaster sekaligus (misalnya `dev-cluster`, `staging-cluster`, dan `prod-cluster`). Informasi alamat API Server, sertifikat autentikasi, dan nama klaster disimpan di file **`~/.kube/config`**.

#### Perintah Manajemen Context (`kubectl config`)

* `kubectl config view` : Menampilkan isi file `~/.kube/config` (data sertifikat sensitif otomatis disamarkan sebagai `DATA+OMITTED`).
* `kubectl config get-contexts` : Menampilkan daftar seluruh klaster/konteks yang tersedia; tanda bintang (`*`) menunjukkan klaster aktif saat ini.
* `kubectl config current-context` : Memastikan ke klaster mana perintah `kubectl` saat ini diarahkan (wajib dicek sebelum menjalankan perintah berbahaya!).
* `kubectl config use-context <nama-context>` : Berpindah klaster aktif ke klaster lain.
* `kubectl config set-context --current --namespace=<nama-ns>` : Mengubah _namespace_ default pada klaster aktif sehingga tidak perlu mengetik `-n <nama-ns>` berulang kali.

### 5. Pendekatan Imperative vs Declarative & Rincian Flags Dasar

Terdapat dua cara mengelola objek di Kubernetes:

1. **Imperative (Perintah Langsung):** Mengetikkan perintah CLI untuk membuat/mengubah objek secara langsung. Cepat untuk _debugging_ atau membuat kerangka awal YAML, tetapi sulit dilacak riwayat perubahannya.
2. **Declarative (File Manifest YAML — Best Practice Produksi):** Menuliskan _Desired State_ dalam file `.yaml` dan menyimpannya di Git, lalu menerapkannya dengan `kubectl apply`.

#### Perintah Dasar `kubectl` & Parameter (Flags) Penting

* **`kubectl get <jenis_objek>`** (Menampilkan daftar objek seperti `nodes`, `pods`, `services`, `deployments`):
  * `-o wide` (_Output wide_) : Menampilkan kolom informasi tambahan seperti alamat IP Pod dan nama Worker Node tempat Pod berjalan.
  * `-o yaml` atau `-o json` : Menampilkan seluruh konfigurasi lengkap objek dalam format YAML atau JSON.
  * `-n <namespace>` : Melihat objek di dalam _namespace_ tertentu.
  * `-A` atau `--all-namespaces` : Menampilkan objek dari **seluruh** _namespace_ di dalam klaster sekaligus.
  * `-w` (_Watch_) : Memantau perubahan status objek secara _real-time_ (seperti `watch` di Linux).
  * `-l <key>=<value>` (_Selector/Label_) : Menyaring objek berdasarkan label tertentu (contoh: `kubectl get pods -l app=backend`).
* **`kubectl describe <jenis_objek> <nama_objek>`:**
  * Menampilkan detail mendalam tentang sebuah objek, termasuk bagian **`Events:`** di paling bawah yang sangat krusial untuk mengetahui alasan mengapa sebuah Pod gagal _start_ atau gagal menarik _image_.
* **`kubectl apply -f <file_atau_folder>`:**
  * Menerapkan atau memperbarui konfigurasi dari file YAML (atau seluruh file YAML di dalam suatu folder) secara deklaratif.
  * `--dry-run=client -o yaml` : Mensimulasikan pembuatan objek di sisi klien tanpa benar-benar mengirimkannya ke klaster (trik paling cepat untuk menghasilkan _template_ YAML bersih!).
* **`kubectl delete -f <file.yaml>` atau `kubectl delete <jenis_objek> <nama>`:**
  * Menghapus objek dari klaster.
  * `--force --grace-period=0` : Menghapus paksa Pod yang macet di status `Terminating`.

#### Trik Cepat Menghasilkan Template YAML (`--dry-run=client`)

Daripada menulis struktur YAML yang panjang dari nol secara manual, gunakan perintah imperative dengan flag `--dry-run=client -o yaml` lalu simpan ke file:

```
kubectl run web-nginx --image=nginx:1.27-alpine --port=80 --dry-run=client -o yaml > pod-nginx.yaml
```
