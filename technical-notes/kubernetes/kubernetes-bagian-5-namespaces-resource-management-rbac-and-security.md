# Kubernetes Bagian 5 -Namespaces, Resource Management, RBAC, & Security

Dokumen ini merupakan bagian kelima dari seri panduan Kubernetes. Pembahasan berfokus pada cara mengisolasi lingkungan kerja dalam satu klaster menggunakan **Namespaces**, mengatur alokasi serta batas penggunaan CPU dan RAM (`requests` & `limits`), mengontrol hak akses pengguna dan aplikasi menggunakan **RBAC (Role-Based Access Control)**, mengamankan lalu lintas jaringan internal antar-Pod dengan **NetworkPolicy**, serta menerapkan _hardening_ tingkat container menggunakan **SecurityContext**.

### 1. Isolasi Lingkungan dengan `Namespace`

**Namespace** adalah klaster virtual di dalam satu klaster Kubernetes fisik. Namespace digunakan untuk memisahkan sumber daya berdasarkan lingkungan (`dev`, `staging`, `prod`) atau berdasarkan tim/proyek agar nama objek tidak saling bentrok dan pembatasan akses lebih mudah diterapkan.

#### Namespace Bawaan Sistem Kubernetes:

* **`default`:** Tempat objek dibuat jika Anda tidak menyertakan flag `-n <namespace>`.
* **`kube-system`:** Berisi komponen inti klaster (`kube-apiserver`, `etcd`, `kube-scheduler`, `coredns`, CNI plugin). **Jangan** men-deploy aplikasi pengguna di sini.
* **`kube-public`:** Namespace yang dapat dibaca oleh semua pengguna secara publik (jarang digunakan langsung).
* **`kube-node-lease`:** Menyimpan objek _Lease_ untuk memantau detak jantung (_heartbeat_) kesehatan setiap Worker Node.

#### Perintah Manajemen Namespace:

```
kubectl get namespaces                         # Melihat daftar seluruh namespace (singkatan: kubectl get ns)
kubectl create namespace production            # Membuat namespace baru bernama 'production'
kubectl get all -n production                  # Melihat seluruh Pod, Service, & Deployment di dalam namespace 'production'
kubectl delete namespace staging               # Menghapus namespace beserta SELURUH objek di dalamnya (hati-hati!)
```

### 2. Manajemen Resource CPU & Memory (`requests` vs `limits`)

Tanpa pengaturan sumber daya, satu Pod yang mengalami _memory leak_ dapat menghabiskan seluruh RAM pada Worker Node dan memicu _crash_ pada Pod-Pod penting lainnya di node tersebut.

#### Perbedaan `requests` dan `limits`:

1. **`requests` (Jaminan Minimal untuk Penjadwalan):**
   * Jumlah CPU dan RAM minimal yang **dijamin** tersedia untuk container.
   * Digunakan oleh **`kube-scheduler`** untuk memilih Worker Node mana yang masih memiliki kapasitas kosong yang cukup untuk menampung Pod tersebut. Jika tidak ada node yang memenuhi `requests`, Pod akan macet di status **`Pending`**.
2. **`limits` (Batas Maksimal Penggunaan):**
   * Batas tertinggi CPU dan RAM yang boleh dipakai container.
   * **Jika CPU melebihi `limits`:** Container tidak dimatikan, melainkan mengalami **CPU Throttling** (kecepatan prosesnya dicekik/diperlambat oleh kernel).
   * **Jika Memory melebihi `limits`:** Container langsung dimatikan oleh kernel Linux dengan status **`OOMKilled`** (`Exit Code 137`).

#### Satuan Pengukuran Resource di Kubernetes:

* **CPU:** `1` (atau `1.0`) berarti 1 vCPU / 1 Core penuh. Pecahan ditulis dalam _millicores_: `500m` = 0,5 core, `250m` = 0,25 core.
* **Memory:** Menggunakan satuan biner `Mi` (_Mebibyte_) dan `Gi` (_Gibibyte_). Contoh: `256Mi`, `1Gi`.

#### Contoh Penerapan `resources` & `ResourceQuota`

```
# 1. Mengatur Requests & Limits di dalam Deployment/Pod
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend-api
  namespace: production
spec:
  replicas: 2
  selector:
    matchLabels:
      app: backend-api
  template:
    metadata:
      labels:
        app: backend-api
    spec:
      containers:
        - name: api
          image: myapp-backend:1.0.0
          resources:
            requests:
              cpu: "250m"
              memory: "256Mi"
            limits:
              cpu: "1000m"
              memory: "512Mi"

---
# 2. Membatasi Total Kuota Resource untuk Satu Namespace Utuh (ResourceQuota)
apiVersion: v1
kind: ResourceQuota
metadata:
  name: prod-namespace-quota
  namespace: production
spec:
  hard:
    requests.cpu: "4"
    requests.memory: 8Gi
    limits.cpu: "8"
    limits.memory: 16Gi
    pods: "20"
```

### 3. Kontrol Hak Akses dengan RBAC (_Role-Based Access Control_)

RBAC mengatur **siapa** (_Subject_) boleh melakukan **tindakan apa** (_Verbs_) terhadap **objek mana** (_Resources_).

#### Empat Objek Utama RBAC:

1. **`Role` vs `ClusterRole` (Definisi Izin):**
   * **`Role`:** Mendefinisikan izin hanya di dalam **satu Namespace spesifik** (misal: izin melihat Pod & log di namespace `dev`).
   * **`ClusterRole`:** Mendefinisikan izin di **seluruh klaster** (_cluster-wide_), atau untuk objek non-namespaced seperti `nodes` dan `persistentvolumes`.
2. **`RoleBinding` vs `ClusterRoleBinding` (Pemberian Izin ke Pengguna/Aplikasi):**
   * Menghubungkan `Role` atau `ClusterRole` kepada **User**, **Group**, atau **ServiceAccount** (identitas yang dipakai oleh Pod/aplikasi seperti Jenkins/GitLab Runner untuk mengakses API Kubernetes).

#### Contoh Manifest RBAC (Memberikan Akses Read-Only Pod ke Developer di Namespace `dev`)

```
# 1. Membuat Role dengan izin hanya membaca (get, list, watch) Pods dan Logs
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: dev
  name: pod-reader-role
rules:
  - apiGroups: [""] # "" menandakan Core API Group (pods, services, configmaps)
    resources: ["pods", "pods/log"]
    verbs: ["get", "list", "watch"]

---
# 2. Mengikat Role tersebut ke user 'budi' pada namespace 'dev'
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pods-binding
  namespace: dev
subjects:
  - kind: User
    name: budi
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: pod-reader-role
  apiGroup: rbac.authorization.k8s.io
```

#### Menguji Hak Akses RBAC (`kubectl auth can-i`)

```
# Mengecek apakah Anda sendiri boleh membuat deployment di namespace production
kubectl auth can-i create deployments -n production

# Mengecek simulasi hak akses milik user 'budi'
kubectl auth can-i delete pods -n dev --as=budi
```

### 4. Firewall Internal Antar-Pod dengan `NetworkPolicy`

Secara default, jaringan Kubernetes bersifat terbuka: setiap Pod di namespace mana pun dapat berkomunikasi bebas dengan Pod lain di seluruh klaster. **NetworkPolicy** bertindak sebagai _firewall_ L3/L4 untuk mengisolasi lalu lintas masuk (**Ingress**) dan keluar (**Egress**) pada Pod.

_(Catatan: Klaster harus menggunakan CNI plugin yang mendukung NetworkPolicy seperti Calico atau Cilium)._

#### Contoh: Mengisolasi Database agar Hanya Bisa Diakses oleh Backend API

```
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: db-allow-only-backend
  namespace: production
spec:
  # Menerapkan aturan ini pada Pod yang memiliki label app=postgres-db
  podSelector:
    matchLabels:
      app: postgres-db
  policyTypes:
    - Ingress
  ingress:
    # Hanya mengizinkan koneksi masuk dari Pod berlabel app=backend-api pada port 5432
    - from:
        - podSelector:
            matchLabels:
              app: backend-api
      ports:
        - protocol: TCP
          port: 5432
```

### 5. Pod & Container Hardening dengan `SecurityContext`

Untuk menerapkan praktik keamanan terbaik seperti pada seri Docker (menjalankan sebagai _non-root_, _read-only root filesystem_, dan mencabut kapabilitas Linux), gunakan blok **`securityContext`** di dalam spesifikasi Pod:

```
apiVersion: v1
kind: Pod
metadata:
  name: hardened-web-pod
spec:
  # Pengaturan keamanan tingkat Pod
  securityContext:
    runAsNonRoot: true       # Menolak menjalankan container jika image-nya memakai user root (UID 0)
    runAsUser: 1001          # Memaksa container berjalan sebagai UID 1001
    runAsGroup: 1001
    fsGroup: 1001            # Otomatis mengubah kepemilikan grup volume yang di-mount ke GID 1001
  containers:
    - name: app
      image: myapp-backend:1.0.0
      # Pengaturan keamanan tingkat Container
      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities:
          drop:
            - ALL
      volumeMounts:
        - name: tmp-vol
          mountPath: /tmp
  volumes:
    - name: tmp-vol
      emptyDir: {}  # Ruang sementara di node untuk kebutuhan /tmp aplikasi
```
