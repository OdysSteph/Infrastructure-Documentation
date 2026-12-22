# Kubernetes Bagian 4 -ConfigMaps, Secrets, Persistent Storage, & StatefulSets

Dokumen ini merupakan bagian keempat dari seri panduan Kubernetes. Pembahasan berfokus pada praktik terbaik memisahkan konfigurasi dan data rahasia dari _container image_ menggunakan **ConfigMap** dan **Secret**, arsitektur penyimpanan data permanen melalui **PersistentVolume (PV)**, **PersistentVolumeClaim (PVC)**, dan **StorageClass**, serta perbedaan antara **Deployment** dengan **StatefulSet** dan **DaemonSet**.

### 1. Memisahkan Konfigurasi dengan `ConfigMap` & `Secret`

Dalam metodologi _12-Factor App_, kode aplikasi (_Docker Image_) harus bersifat universal dan tidak boleh menyimpan pengaturan spesifik lingkungan (seperti URL database `dev` vs `prod` atau kata sandi) secara _hardcoded_.

#### Perbandingan `ConfigMap` vs `Secret`

| **Aspek**                  | **ConfigMap**                                                                                | **Secret**                                                                                |
| -------------------------- | -------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| **Tujuan Penggunaan**      | Data konfigurasi non-sensitif (environment mode, file `nginx.conf`, URL API, jumlah worker). | Data sensitif & kredensial (password database, API key, token JWT, sertifikat TLS).       |
| **Penyimpanan & Encoding** | Disimpan sebagai teks biasa (_plain text_).                                                  | Disimpan dalam format **Base64** (dan dienkripsi _at-rest_ di `etcd` jika dikonfigurasi). |
| **Batasan Ukuran**         | Maksimal 1 MB per objek.                                                                     | Maksimal 1 MB per objek.                                                                  |

#### A. Membuat `ConfigMap` & `Secret` (CLI Imperative vs YAML)

*   **Membuat secara cepat via CLI:**

    ```
    # Membuat ConfigMap dari pasangan key-value langsung
    kubectl create configmap app-config \
      --from-literal=APP_ENV=production \
      --from-literal=LOG_LEVEL=info

    # Membuat ConfigMap dari sebuah file konfigurasi utuh (misal nginx.conf)
    kubectl create configmap nginx-conf --from-file=nginx.conf=./nginx/default.conf

    # Membuat Secret (kubectl otomatis melakukan encode Base64 untuk Anda)
    kubectl create secret generic db-credentials \
      --from-literal=DB_USER=app_admin \
      --from-literal=DB_PASSWORD='SangatRahasia2026!'

    # Membuat Secret khusus sertifikat SSL/TLS (digunakan oleh Ingress)
    kubectl create secret tls company-tls-secret \
      --cert=/etc/pki/tls/certs/app.company.com.fullchain.pem \
      --key=/etc/pki/tls/private/app.company.com.key

    ```

#### B. Dua Cara Menyuntikkan `ConfigMap` & `Secret` ke Dalam Pod

1. **Sebagai Environment Variables (`envFrom` atau `env`):** _(Catatan: Jika nilai ConfigMap/Secret diubah, Pod harus di-restart untuk membaca nilai env baru)._
2. **Sebagai Volume Mount (`volumes`):** _(Kelebihan: Kubernetes otomatis memperbarui isi file di dalam container dalam \~1 menit tanpa perlu me-restart Pod!)_

```
apiVersion: v1
kind: Pod
metadata:
  name: backend-app-pod
spec:
  containers:
    - name: api
      image: myapp-backend:1.0.0
      # Cara 1: Memuat seluruh isi ConfigMap & Secret menjadi Environment Variables sekaligus
      envFrom:
        - configMapRef:
            name: app-config
        - secretRef:
            name: db-credentials
      # Cara 2: Memasang ConfigMap sebagai file konfigurasi di dalam folder container
      volumeMounts:
        - name: config-volume
          mountPath: /etc/nginx/conf.d
          readOnly: true
  volumes:
    - name: config-volume
      configMap:
        name: nginx-conf

```

### 2. Arsitektur Persistent Storage (`PV`, `PVC`, & `StorageClass`)

Seperti halnya Docker, sistem file di dalam Pod bersifat **ephemeral** (hilang saat Pod mati atau pindah ke Worker Node lain). Untuk menyimpan data database secara permanen, Kubernetes memisahkan antara **penyediaan penyimpanan fisik** dengan **permintaan penyimpanan oleh aplikasi**.

#### Tiga Komponen Utama Penyimpanan Kubernetes:

1. **`PersistentVolume` (PV):**
   * Abstraksi ruang penyimpanan fisik di dalam klaster (bisa berasal dari NFS, Ceph, iSCSI, AWS EBS, atau disk lokal node).
   * Bersifat _cluster-scoped_ (tidak terikat pada namespace tertentu).
2. **`PersistentVolumeClaim` (PVC):**
   * "Tiket permintaan" penyimpanan yang dibuat oleh aplikasi/Pod (misalnya: _"Saya butuh disk berukuran 20Gi dengan akses ReadWriteOnce"_).
   * Bersifat _namespaced_. Begitu PVC cocok dengan sebuah PV, keduanya akan terikat (**`Bound`**).
3. **`StorageClass` (SC) — Dynamic Provisioning:**
   * Di lingkungan produksi modern, administrator tidak membuat puluhan PV secara manual. Sebagai gantinya, didefinisikan **StorageClass** (misalnya `local-path` pada K3s, `gp3` pada AWS, atau `ceph-rbd`).
   * Saat pengguna membuat **PVC**, `StorageClass` otomatis menciptakan volume fisik dan objek **PV** secara instan (_Dynamic Provisioning_).

#### Memahami Access Modes pada PV & PVC:

* **`ReadWriteOnce` (`RWO`):** Volume hanya dapat di-mount sebagai _read-write_ oleh **satu Worker Node** pada satu waktu (standar untuk database seperti PostgreSQL/MySQL).
* **`ReadOnlyMany` (`ROX`):** Volume dapat di-mount sebagai _read-only_ oleh banyak node secara bersamaan.
* **`ReadWriteMany` (`RWX`):** Volume dapat di-mount sebagai _read-write_ oleh **banyak Pod di berbagai Worker Node secara bersamaan** (membutuhkan penyimpanan jaringan seperti NFS atau CephFS).

#### Contoh Manifest `pvc.yaml` & Penggunaan di Pod

```
# 1. Permintaan Penyimpanan (PersistentVolumeClaim)
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: postgres-data-pvc
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: local-path  # Sesuaikan dengan hasil 'kubectl get storageclass'
  resources:
    requests:
      storage: 10Gi

---
# 2. Pod yang Menggunakan PVC Tersebut
apiVersion: v1
kind: Pod
metadata:
  name: postgres-pod
spec:
  containers:
    - name: postgres
      image: postgres:16-alpine
      envFrom:
        - secretRef:
            name: db-credentials
      volumeMounts:
        - name: pg-storage
          mountPath: /var/lib/postgresql/data
  volumes:
    - name: pg-storage
      persistentVolumeClaim:
        claimName: postgres-data-pvc

```

### 3. Workloads Khusus: `StatefulSet` vs `Deployment` & `DaemonSet`

#### A. `StatefulSet` (Untuk Aplikasi Stateful / Database Terklaster)

Mengapa kita tidak menggunakan `Deployment` jika ingin menjalankan database dengan 3 replika (misalnya PostgreSQL Primary-Replica, Kafka, atau Elasticsearch)? Karena pada `Deployment`, semua Pod berbagi satu PVC yang sama dan memiliki nama acak (`db-7d9f8b-x2k9p`).

**StatefulSet** dirancang khusus untuk aplikasi _stateful_ dengan karakteristik:

1. **Identitas Jaringan Tetap:** Nama Pod selalu berurutan dan dapat diprediksi (`postgres-0`, `postgres-1`, `postgres-2`), dan tidak berubah meskipun Pod di-restart.
2. **Penyimpanan Terdedikasi per Pod (`volumeClaimTemplates`):** Setiap replika Pod otomatis mendapatkan **PVC miliknya sendiri** (`data-postgres-0`, `data-postgres-1`, dst).
3. **Urutan Startup & Shutdown Teratur:** Pod dibuat secara berurutan dari indeks `0` ke `N-1`, dan dihapus secara terbalik dari `N-1` ke `0`.

#### Contoh Manifest `statefulset.yaml` (Dilengkapi Headless Service)

```
# Headless Service (clusterIP: None) wajib ada untuk memberi alamat DNS unik ke tiap Pod StatefulSet
apiVersion: v1
kind: Service
metadata:
  name: postgres-headless
spec:
  clusterIP: None
  selector:
    app: postgres
  ports:
    - port: 5432

---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
spec:
  serviceName: "postgres-headless"
  replicas: 2
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
        - name: postgres
          image: postgres:16-alpine
          ports:
            - containerPort: 5432
          volumeMounts:
            - name: pgdata
              mountPath: /var/lib/postgresql/data
  # Otomatis menciptakan PVC unik untuk setiap replika Pod (pgdata-postgres-0, pgdata-postgres-1)
  volumeClaimTemplates:
    - metadata:
        name: pgdata
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 20Gi

```

_(Alamat DNS masing-masing Pod dapat diakses langsung melalui `postgres-0.postgres-headless` dan `postgres-1.postgres-headless`)._

#### B. `DaemonSet` (Menjalankan Agen di Setiap Worker Node)

**DaemonSet** memastikan bahwa **tepat satu salinan Pod berjalan di setiap Worker Node** di dalam klaster. Ketika node baru ditambahkan ke klaster, Pod DaemonSet otomatis dipasang ke node tersebut.

* **Kasus Penggunaan Utama:**
  * Agen pengumpul log (_Log Collectors_ seperti Fluent Bit, Promtail).
  * Agen pemantauan node (_Monitoring_ seperti Prometheus Node Exporter).
  * Plugin jaringan klaster (_CNI_ seperti Calico/Flannel).

### 4. Perintah Operasional Configuration & Storage

```
# Melihat daftar ConfigMap, Secret, PV, PVC, dan StorageClass
kubectl get cm,secrets
kubectl get pv,pvc,sc

# Melihat isi Secret dalam bentuk Base64, lalu men-decode-nya di terminal
kubectl get secret db-credentials -o jsonpath='{.data.DB_PASSWORD}' | base64 -d; echo

# Memeriksa alasan jika PVC macet di status 'Pending'
kubectl describe pvc postgres-data-pvc
```
