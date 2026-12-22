# Kubernetes Bagian 2 - Pods, ReplicaSets, Deployments, & Health Probes

Dokumen ini merupakan bagian kedua dari seri panduan Kubernetes. Pembahasan berfokus pada unit komputasi terkecil dalam Kubernetes (**Pod**), pola _Multi-Container Pod_, cara kerja **ReplicaSet** dan **Deployment** untuk menjamin ketersediaan aplikasi (_high availability_), mekanisme _Zero-Downtime Rolling Update_ & _Rollback_, konfigurasi pemeriksaan kesehatan (**Probes**), serta rincian perintah CLI beserta parameter (_flags_) operasionalnya.

### 1. Memahami Pod (Unit Terkecil di Kubernetes)

Di Kubernetes, Anda tidak menjalankan container secara telanjang, melainkan membungkusnya di dalam sebuah objek bernama **Pod**.

#### Apa Itu Pod dan Bagaimana Cara Kerjanya?

* **Pembungkus Container:** Satu Pod biasanya berisi **satu container utama** (misal: aplikasi backend), tetapi dapat juga menampung lebih dari satu container yang saling terikat erat.
* **Berbagi Resource Jaringan & Penyimpanan:** Seluruh container di dalam satu Pod berbagi **alamat IP yang sama** (dapat saling berkomunikasi melalui `localhost` pada port berbeda) dan dapat berbagi direktori penyimpanan (_Volume_) yang sama.
* **Sifat Ephemeral (Sementara):** Pod bersifat fana. Jika sebuah Pod mati atau dihapus, Kubernetes **tidak akan menghidupkan kembali Pod lama tersebut**, melainkan menciptakan Pod baru yang sehat dengan alamat IP baru.

#### Pola Multi-Container Pod Populer

1. **Init Containers (`initContainers`):** Container khusus yang berjalan dan **harus selesai (`Completed`) terlebih dahulu** sebelum container utama dimulai (contoh: menunggu layanan database siap atau menjalankan skrip migrasi skema database).
2. **Sidecar Container:** Container pendamping yang berjalan berdampingan sepanjang siklus hidup container utama untuk tugas pendukung (contoh: agen pengirim log seperti Fluent Bit, atau _service mesh proxy_ seperti Envoy).

### 2. ReplicaSet & Deployment (Self-Healing & Rolling Updates)

Menjalankan Pod secara langsung tidak disarankan di lingkungan produksi karena jika node tempat Pod berada mengalami _crash_, Pod tersebut tidak akan dibuat ulang secara otomatis. Untuk itu, digunakan **Deployment**.

#### Hierarki Kerja Deployment:

`Deployment` $\rightarrow$ mengelola `ReplicaSet` $\rightarrow$ mengelola sekumpulan `Pods`.

1. **ReplicaSet:** Bertugas memastikan jumlah replika Pod yang berjalan selalu sama persis dengan angka `replicas` yang ditentukan. Jika 1 dari 3 Pod mati, ReplicaSet langsung menciptakan 1 Pod pengganti.
2. **Deployment:** Lapisan manajemen di atas ReplicaSet yang mengatur **pembaruan versi aplikasi tanpa downtime (Rolling Update)** serta menyimpan riwayat revisi untuk **Rollback**.

#### Contoh Manifest `deployment.yaml` Lengkap dengan Health Probes

Setiap file manifest YAML Kubernetes memiliki 4 blok utama wajib: `apiVersion`, `kind`, `metadata`, dan `spec`.

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend-api-deployment
  labels:
    app: backend-api
    tier: backend
spec:
  replicas: 3  # Menjalankan 3 replika Pod secara bersamaan
  selector:
    matchLabels:
      app: backend-api  # Harus cocok dengan labels pada template Pod di bawah
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1        # Maksimal 1 Pod ekstra boleh dibuat sementara saat proses update
      maxUnavailable: 0  # Memastikan 0 Pod mati sebelum Pod baru siap (Zero-Downtime!)
  template:
    metadata:
      labels:
        app: backend-api
    spec:
      # 1. Init Container (Berjalan sebelum container utama)
      initContainers:
        - name: wait-for-db
          image: busybox:1.36
          command: ['sh', '-c', 'until nc -z postgres-service 5432; do echo "Menunggu DB..."; sleep 2; done']

      # 2. Container Utama Aplikasi
      containers:
        - name: api-container
          image: myapp-backend:1.0.0
          ports:
            - containerPort: 8080

          # Pemeriksaan kesiapan menerima trafik
          readinessProbe:
            httpGet:
              path: /health/ready
              port: 8080
            initialDelaySeconds: 5
            periodSeconds: 10
            failureThreshold: 3

          # Pemeriksaan apakah aplikasi hidup atau mengalami deadlock/hang
          livenessProbe:
            httpGet:
              path: /health/live
              port: 8080
            initialDelaySeconds: 15
            periodSeconds: 20
            failureThreshold: 3

```

### 3. Cara Kerja Health Probes (`Startup`, `Readiness`, `Liveness`)

`kubelet` menggunakan **Probes** untuk memantau kesehatan internal aplikasi di dalam container (bukan sekadar mengecek apakah PID proses masih berjalan):

| **Jenis Probe**      | **Fungsi Utama**                                                                                                | **Tindakan Kubernetes Jika Probe Gagal**                                                                                         |
| -------------------- | --------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| **`startupProbe`**   | Melindungi aplikasi yang butuh waktu _booting_ lama (seperti Java Spring Boot) agar tidak dibunuh terlalu dini. | Menahan `livenessProbe` dan `readinessProbe` sampai sukses; jika melewati batas `failureThreshold`, container di-restart.        |
| **`readinessProbe`** | Menentukan apakah container sudah **siap menerima lalu lintas pengguna** (misal koneksi ke DB sudah terhubung). | **Tidak me-restart container**, tetapi langsung mencabut IP Pod dari _Service Load Balancer_ agar pengguna tidak mendapat error. |
| **`livenessProbe`**  | Mendeteksi apakah aplikasi mengalami _hang_ atau _deadlock_ meski prosesnya belum _exit_.                       | **Mematikan dan me-restart container** secara otomatis (_self-healing_).                                                         |

### 4. Manajemen Rolling Update, Scaling, & Rollback (`kubectl rollout`)

#### A. Menerapkan & Memantau Pembaruan Aplikasi

```
# Menerapkan file manifest ke klaster
kubectl apply -f deployment.yaml

# Memperbarui image aplikasi ke versi baru secara langsung (Zero-Downtime Rolling Update)
kubectl set image deployment/backend-api-deployment api-container=myapp-backend:1.1.0 --record

# Memantau status progres rolling update secara real-time
kubectl rollout status deployment/backend-api-deployment

```

#### B. Melihat Riwayat & Melakukan Rollback Jika Versi Baru Bermasalah

```
# Melihat daftar riwayat revisi Deployment
kubectl rollout history deployment/backend-api-deployment

# Melihat detail spesifik pada revisi ke-2
kubectl rollout history deployment/backend-api-deployment --revision=2

# Mengembalikan aplikasi ke versi sebelumnya secara instan (Rollback)
kubectl rollout undo deployment/backend-api-deployment

# Mengembalikan aplikasi ke nomor revisi tertentu
kubectl rollout undo deployment/backend-api-deployment --to-revision=1

```

#### C. Melakukan Scaling Jumlah Replika Secara Manual

```
# Menaikkan jumlah Pod menjadi 5 replika seketika
kubectl scale deployment/backend-api-deployment --replicas=5

```

### 5. Perintah Interaksi & Debugging Pod (`logs`, `exec`, `port-forward`)

#### A. Memantau Log Container (`kubectl logs`)

* `kubectl logs <nama-pod>` : Menampilkan log standar dari Pod (jika Pod hanya memiliki 1 container).
* `kubectl logs -f <nama-pod>` (_Follow_) : Memantau aliran log secara _real-time_.
* `kubectl logs --tail=100 -f <nama-pod>` : Menampilkan 100 baris log terakhir saja lalu terus memantaunya.
* `kubectl logs <nama-pod> -c <nama-container>` (_Container_) : Wajib digunakan jika Pod memiliki lebih dari satu container (_Multi-Container / Init Container_).
* `kubectl logs -p <nama-pod>` (_Previous_) : **Sangat penting saat debugging `CrashLoopBackOff`** — menampilkan log dari _instance container sebelumnya_ yang baru saja mati sebelum di-restart oleh `kubelet`.
* `kubectl logs -l app=backend-api --tail=20` : Menggabungkan log dari seluruh Pod yang memiliki label `app=backend-api` sekaligus.

#### B. Masuk ke Dalam Container (`kubectl exec`)

* `kubectl exec -it <nama-pod> -- bash` (atau `sh` untuk image Alpine) : Membuka sesi terminal interaktif di dalam container utama.
* `kubectl exec -it <nama-pod> -c <nama-container> -- sh` : Masuk ke container spesifik di dalam Multi-Container Pod.

#### C. Mengakses Pod Secara Lokal Tanpa Mengekspos Service (`kubectl port-forward`)

Sangat berguna untuk menguji koneksi ke Pod atau database internal dari komputer admin secara sementara dan aman:

```
# Meneruskan port 8080 di mesin lokal ke port 8080 milik Pod spesifik
kubectl port-forward pod/<nama-pod> 8080:8080

# Atau meneruskan langsung ke salah satu Pod sehat di balik Deployment
kubectl port-forward deployment/backend-api-deployment 8080:8080
```
