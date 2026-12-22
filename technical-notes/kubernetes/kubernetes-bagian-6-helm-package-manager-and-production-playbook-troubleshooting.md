# Kubernetes Bagian 6: Helm Package Manager & Production Playbook Troubleshooting

Dokumen ini merupakan bagian terakhir dari seri panduan Kubernetes. Pembahasan berfokus pada cara mengelola paket manifest Kubernetes skala besar secara dinamis dan dapat digunakan ulang menggunakan **Helm**, serta metodologi sistematis (**Playbook Troubleshooting**) untuk mendiagnosis dan memperbaiki kegagalan Pod, Service, dan Node di lingkungan produksi.

### 1. Pengenalan Helm (The Package Manager for Kubernetes)

Ketika satu aplikasi mikroservis membutuhkan 8–10 file manifest YAML (`Deployment`, `Service`, `Ingress`, `ConfigMap`, `Secret`, `PVC`, `HPA`, `NetworkPolicy`) dan harus di-_deploy_ ke lingkungan yang berbeda (`dev`, `staging`, `prod`), mengelola file YAML statis secara manual menjadi sangat sulit dan rawan duplikasi.

**Helm** berperan seperti `dnf` atau `apt` untuk Kubernetes:

* **Chart:** Paket berisi kumpulan _template_ YAML Kubernetes yang sudah diparameterisasi.
* **Values (`values.yaml`):** File konfigurasi berisi nilai variabel (seperti tag image, jumlah replika, domain Ingress, ukuran storage) yang disuntikkan ke dalam _template_ Chart saat proses instalasi.
* **Release:** Instansiasi nyata dari sebuah Chart yang sedang berjalan di dalam klaster Kubernetes (satu Chart dapat diinstal berkali-kali dengan nama _Release_ dan file `values` berbeda).

#### Anatomi Struktur Direktori Helm Chart

```
my-app-chart/
├── Chart.yaml          # Metadata Chart (nama chart, versi chart, appVersion)
├── values.yaml         # Nilai konfigurasi default untuk seluruh template
├── charts/             # Sub-chart dependensi eksternal (misal: chart PostgreSQL/Redis)
└── templates/          # Kumpulan file manifest YAML dengan sintaks Go Template ({{ .Values... }})
    ├── deployment.yaml
    ├── service.yaml
    ├── ingress.yaml
    └── _helpers.tpl    # Fungsi pembantu template (penamaan label standar, dll)


```

### 2. Instalasi & Perintah Operasional Helm (`helm`)

#### A. Instalasi Helm CLI di Red Hat / Oracle Linux 9

```
curl -fsSL https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
helm version


```

#### B. Mengelola Repositori & Memasang Aplikasi Pihak Ketiga

```
# 1. Menambahkan repositori Chart resmi (contoh: Bitnami atau Ingress-Nginx)
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update

# 2. Mencari Chart di dalam repositori
helm search repo ingress-nginx

# 3. Melihat seluruh opsi konfigurasi default yang tersedia pada sebuah Chart
helm show values ingress-nginx/ingress-nginx > custom-values.yaml

# 4. Menginstal Chart ke klaster (flag --create-namespace otomatis membuat namespace jika belum ada)
helm install my-ingress ingress-nginx/ingress-nginx \
  --namespace ingress-nginx \
  --create-namespace \
  -f custom-values.yaml


```

#### C. Manajemen Siklus Hidup Release (`upgrade`, `rollback`, `uninstall`)

* **`helm list -A` (`helm ls -A`):** Menampilkan seluruh _Release_ Helm yang terpasang di semua namespace beserta nomor revisi dan statusnya.
*   **`helm upgrade --install` (Idempotent Deploy — Wajib untuk CI/CD):** Menginstal _Release_ jika belum ada, atau memperbaruinya jika sudah terpasang:

    ```
    helm upgrade --install backend-api ./my-app-chart \
      --namespace production \
      --create-namespace \
      -f values-prod.yaml \
      --set image.tag=1.2.0 \
      --atomic \
      --timeout 5m


    ```

    _Flag Penting:_

    * `-f <file.yaml>` : Menimpa pengaturan default dengan file values kustom.
    * `--set key=value` : Menimpa parameter spesifik langsung dari CLI.
    * `--atomic` : **Sangat disarankan di produksi** — jika proses _upgrade_ gagal atau Pod tidak sehat melewati batas `--timeout`, Helm otomatis melakukan _rollback_ ke versi sebelumnya yang sehat!
* **`helm rollback <nama-release> <nomor-revisi>`:** Mengembalikan aplikasi ke revisi sebelumnya secara instan.
* **`helm template <nama-release> ./my-app-chart -f values-prod.yaml`:** Merender seluruh file YAML hasil gabungan template dan values ke layar terminal tanpa mengirimkannya ke klaster (untuk validasi sebelum _deploy_).
* **`helm uninstall <nama-release> -n <namespace>`:** Menghapus seluruh objek Kubernetes yang dibuat oleh _Release_ tersebut.

### 3. Playbook Troubleshooting Kubernetes (Langkah Sistematis)

Saat aplikasi di Kubernetes bermasalah, ikuti alur investigasi berjenjang dari atas ke bawah (**Cluster/Node** $\rightarrow$ **Pod** $\rightarrow$ **Container** $\rightarrow$ **Network/Storage**).

#### Tahap 1: Pemeriksaan Cepat Status Klaster & Pod

```
kubectl get nodes -o wide                        # Pastikan semua node berstatus 'Ready'
kubectl get pods -n <namespace> -o wide          # Lihat status Pod, jumlah RESTARTS, dan node tempat Pod berjalan
kubectl get events -n <namespace> --sort-by='.lastTimestamp'  # Lihat kronologi kejadian error terbaru di namespace


```

#### Tahap 2: Diagnosis Status Error Klasik pada Pod

##### 1. Status `Pending` (Pod Tidak Pernah Berjalan / Tidak Terjadwal)

* **Langkah Cek:** `kubectl describe pod <nama-pod> -n <namespace>` (lihat bagian `Events:` di baris paling bawah).
* **Penyebab Umum & Solusi:**
  * **`Insufficient cpu` / `Insufficient memory`:** Permintaan `resources.requests` Pod melebihi kapasitas sisa di semua Worker Node. Solusi: Turunkan nilai `requests` atau tambah Worker Node baru.
  * **`unbound immediate PersistentVolumeClaims`:** Pod menunggu PVC yang masih berstatus `Pending`. Periksa `kubectl describe pvc <nama-pvc>` dan pastikan `StorageClass` tersedia.
  * **`node(s) had untolerated taint`:** Node memiliki _Taint_ khusus (misal node Control Plane) dan Pod tidak memiliki _Toleration_ yang sesuai.

##### 2. Status `ImagePullBackOff` atau `ErrImagePull` (Gagal Mengunduh Image)

* **Langkah Cek:** `kubectl describe pod <nama-pod> -n <namespace>`
* **Penyebab Umum & Solusi:**
  * Salah ketik nama image atau tag versi tidak ditemukan di registry (`manifest unknown`).
  * Image berada di _Private Registry_ tetapi Pod belum menyertakan `imagePullSecrets`.
  * Worker Node tidak memiliki akses internet / terblokir firewall atau DNS gagal me-resolve domain registry.

##### 3. Status `CrashLoopBackOff` (Container Berjalan Lalu Mati Berulang Kali)

*   **Langkah Cek:**

    ```
    # Periksa log dari instance container sebelumnya yang baru saja crash (-p)
    kubectl logs -p <nama-pod> -n <namespace>

    # Periksa Exit Code dan alasan kematian di describe pod
    kubectl describe pod <nama-pod> -n <namespace>


    ```
* **Penyebab Umum & Solusi:**
  * **`Exit Code 1`:** Error internal aplikasi (gagal konek database, variabel `.env` / `Secret` kurang, atau sintaks kode error).
  * **`Exit Code 137` (`OOMKilled`):** Container melewati batas `resources.limits.memory`. Solusi: Naikkan batas `limits.memory` pada Deployment.
  * **`livenessProbe` terlalu agresif:** Aplikasi butuh waktu startup lebih lama dari `initialDelaySeconds`, sehingga `kubelet` me-restart container sebelum selesai _booting_. Solusi: Tambahkan `startupProbe` atau perpanjang `initialDelaySeconds`.

##### 4. Status `CreateContainerConfigError`

* **Penyebab Umum:** Pod mereferensikan nama `ConfigMap` atau `Secret` (atau kunci tertentu di dalamnya) yang **belum dibuat** di dalam namespace tersebut. Periksa detail pesan error melalui `kubectl describe pod <nama-pod>`.

##### 5. Pod Berstatus `Running` (`1/1 Ready`), Tetapi Aplikasi Tidak Bisa Diakses dari Luar

* **Langkah Investigasi Jaringan:**
  1. Cek `kubectl get endpoints <nama-service> -n <namespace>` — pastikan daftar IP Pod muncul dan tidak `<none>`.
  2. Pastikan `targetPort` pada YAML `Service` sama persis dengan port yang didengarkan oleh aplikasi di dalam container (misal aplikasi mendengarkan di `8080`, maka `targetPort` harus `8080`).
  3.  Uji koneksi langsung dari dalam klaster menggunakan Pod sementara:

      ```
      kubectl run -it --rm debug-net --image=nicolaka/netshoot -n <namespace> -- curl -Iv http://<nama-service>:<port>


      ```

#### Tahap 3: Pemantauan Penggunaan Resource Real-Time (`kubectl top`)

_(Membutuhkan `metrics-server` terpasang di klaster — sudah aktif secara default di K3s)_:

```
kubectl top nodes                  # Melihat penggunaan CPU & RAM aktual di setiap Worker Node
kubectl top pods -n <namespace>    # Melihat Pod mana yang paling rakus CPU & RAM saat ini

```
