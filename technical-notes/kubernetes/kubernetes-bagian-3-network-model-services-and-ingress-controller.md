# Kubernetes Bagian 3 - Network Model, Services, & Ingress Controller

Dokumen ini merupakan bagian ketiga dari seri panduan Kubernetes. Pembahasan berfokus pada cara kerja jaringan internal Kubernetes (_Cluster Networking_), mengatasi sifat IP Pod yang sementara menggunakan objek **Service** (`ClusterIP`, `NodePort`, `LoadBalancer`), resolusi nama domain internal menggunakan **CoreDNS**, serta pengelolaan lalu lintas HTTP/HTTPS dari luar klaster menggunakan **Ingress** dan **Ingress Controller**.

### 1. Model Jaringan Kubernetes (The Kubernetes Network Model)

Berbeda dengan jaringan Docker bawaan yang sering bergantung pada _port mapping_ antar-host, Kubernetes menerapkan model jaringan datar (_Flat Network_) yang diatur oleh plugin **CNI (Container Network Interface)** seperti **Calico**, **Flannel**, atau **Cilium**.

#### Tiga Aturan Fundamental Jaringan Kubernetes:

1. **Setiap Pod memiliki alamat IP unik sendiri** di dalam klaster.
2. **Pod-to-Pod Communication:** Semua Pod di suatu node dapat berkomunikasi langsung dengan semua Pod di node lain **tanpa melalui NAT** (_Network Address Translation_).
3. **Node-to-Pod Communication:** Agen sistem pada node (seperti `kubelet`) dapat berkomunikasi langsung dengan semua Pod yang berjalan di node tersebut.

#### Masalah Utama IP Pod: Sifat Sementara (_Ephemeral_)

Walaupun setiap Pod memiliki IP sendiri, **alamat IP Pod selalu berubah** setiap kali Pod mati dan dibuat ulang oleh _Deployment_ atau saat dilakukan _scaling_. Aplikasi frontend tidak mungkin menyimpan daftar IP Pod backend secara statis. Untuk mengatasi hal ini, Kubernetes menyediakan abstraksi bernama **Service**.

### 2. Objek `Service` & Jenis-Jenisnya

**Service** adalah abstraksi jaringan yang menyediakan **satu alamat IP statis (`ClusterIP`) dan nama DNS tetap** di depan sekumpulan Pod yang dinamis. Service menemukan Pod tujuannya menggunakan **Label Selector** (`selector`).

#### Mekanisme Kerja Service (`Endpoints` & `kube-proxy`):

* Ketika Anda membuat Service dengan `selector: app=backend-api`, Kubernetes otomatis membuat objek pendamping bernama **`Endpoints`** yang terus memantau dan mencatat daftar IP seluruh Pod sehat (`Ready`) yang memiliki label `app=backend-api`.
* Komponen **`kube-proxy`** di setiap node menerjemahkan aturan ini ke dalam `iptables` atau `IPVS` kernel Linux untuk melakukan _load balancing_ secara acak/round-robin ke seluruh IP Pod di dalam `Endpoints`.

#### Empat Tipe Utama Service di Kubernetes

| **Tipe Service**               | **Aksesibilitas**                              | **Cara Kerja & Kasus Penggunaan Utama**                                                                                                                                                                               |
| ------------------------------ | ---------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **1. `ClusterIP`** _(Default)_ | **Hanya dari dalam klaster**                   | Memberikan IP virtual internal. Digunakan untuk komunikasi antar-layanan internal (misalnya Backend API terhubung ke Database PostgreSQL atau Redis).                                                                 |
| **2. `NodePort`**              | **Dari luar klaster** (`<IP-Node>:<NodePort>`) | Membuka port statis yang sama (rentang default **`30000–32767`**) pada **seluruh Worker Node**, lalu meneruskannya ke `ClusterIP` Service. Cocok untuk pengujian atau klaster _on-premise_ tanpa Load Balancer cloud. |
| **3. `LoadBalancer`**          | **Dari internet / jaringan luar**              | Otomatis memesan _External Load Balancer_ dari penyedia Cloud (AWS ELB, GCP LB, Azure LB) atau _bare-metal LB_ (MetalLB) yang mengarahkan trafik ke `NodePort`.                                                       |
| **4. `ExternalName`**          | **Internal ke Eksternal**                      | Memetakan nama Service internal ke domain eksternal menggunakan catatan `CNAME` DNS (misalnya mengarahkan service `legacy-db` ke `db.perusahaan.com`).                                                                |

#### Contoh Manifest `service.yaml` (`ClusterIP` dan `NodePort`)

```
# 1. Service Internal (ClusterIP) untuk Database
apiVersion: v1
kind: Service
metadata:
  name: postgres-service
spec:
  type: ClusterIP  # Default jika tidak ditulis
  selector:
    app: postgres-db
  ports:
    - name: postgres
      protocol: TCP
      port: 5432        # Port yang dipanggil oleh Pod lain di dalam klaster
      targetPort: 5432  # Port aktual tempat proses container mendengarkan

---
# 2. Service Eksternal (NodePort) untuk Frontend/API
apiVersion: v1
kind: Service
metadata:
  name: backend-api-service
spec:
  type: NodePort
  selector:
    app: backend-api
  ports:
    - name: http
      protocol: TCP
      port: 80          # Port internal Service (ClusterIP)
      targetPort: 8080  # Port aplikasi di dalam container Pod
      nodePort: 30080   # Port eksternal yang dibuka di setiap Worker Node (opsional; jika kosong dipilih acak)

```

### 3. Service Discovery dengan CoreDNS

Setiap klaster Kubernetes menjalankan layanan DNS internal bernama **CoreDNS** (di dalam namespace `kube-system`). CoreDNS otomatis mendaftarkan catatan DNS (_A/AAAA record_) untuk setiap Service yang dibuat.

#### Format Penamaan DNS Internal di Kubernetes:

* **Dalam Namespace yang Sama:** Cukup panggil nama Service-nya langsung! Contoh: `http://backend-api-service` atau `postgres-service:5432`.
* **Lintas Namespace (Cross-Namespace):** Gunakan format `<nama-service>.<nama-namespace>.svc.cluster.local` (atau singkatnya `<nama-service>.<nama-namespace>`). Contoh: Pod di namespace `frontend` ingin memanggil Service `auth-service` di namespace `security`: `http://auth-service.security.svc.cluster.local`

### 4. Ingress & Ingress Controller (HTTP/HTTPS Routing)

Jika Anda memiliki 20 layanan web/API berbeda dan semuanya diekspos menggunakan tipe `LoadBalancer` atau `NodePort`, Anda akan memboroskan banyak IP publik, membuka puluhan port firewall, dan kesulitan mengelola sertifikat SSL di tiap layanan.

**Ingress** memecahkan masalah ini dengan bertindak sebagai **pintu gerbang tunggal (Reverse Proxy L7)** di atas port `80` dan `443`, mirip dengan fungsi Nginx Reverse Proxy pada materi sebelumnya.

#### Perbedaan Penting: `Ingress` vs `Ingress Controller`

1. **Ingress Resource:** File manifest YAML yang berisi **aturan routing** (misalnya: domain `api.company.com` diarahkan ke `backend-api-service`, dan `app.company.com` diarahkan ke `frontend-service`).
2. **Ingress Controller:** Aplikasi proxy nyata (berjalan sebagai Pod di dalam klaster) yang membaca aturan YAML `Ingress` tersebut dan mengeksekusinya. Contoh paling populer adalah **NGINX Ingress Controller** (`ingress-nginx`) dan **Traefik** (bawaan K3s).

#### Contoh Manifest `ingress.yaml` (Host-Based & Path-Based Routing + TLS)

```
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: company-main-ingress
  annotations:
    # Anotasi khusus NGINX Ingress Controller (misal menaikkan batas upload menjadi 50MB)
    nginx.ingress.kubernetes.io/proxy-body-size: "50m"
spec:
  ingressClassName: nginx  # Menentukan Ingress Controller yang digunakan
  tls:
    - hosts:
        - app.company.com
      secretName: company-tls-secret  # Mengambil sertifikat SSL dari objek Kubernetes Secret
  rules:
    # Aturan 1: Host-Based Routing untuk Aplikasi Utama
    - host: app.company.com
      http:
        paths:
          # Path-Based Routing: '/api' diarahkan ke Backend Service
          - path: /api
            pathType: Prefix
            backend:
              service:
                name: backend-api-service
                port:
                  number: 80
          # Sisanya ('/') diarahkan ke Frontend Service
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend-web-service
                port:
                  number: 80

```

### 5. Perintah Operasional & Troubleshooting Jaringan Kubernetes

Ketika koneksi antar-Pod atau akses menuju Service gagal (`Connection refused` atau `Timeout`), lakukan langkah pemeriksaan berikut secara berurutan:

1.  **Periksa daftar Service dan IP/Port-nya:**

    ```
    kubectl get svc -o wide

    ```
2.  **Periksa apakah Service berhasil menemukan Pod target (`Endpoints`):**

    ```
    kubectl get endpoints <nama-service>

    ```

    > **Aturan Emas Debugging Service:** Jika kolom `ENDPOINTS` menampilkan `<none>`, artinya `selector` pada file YAML Service Anda **tidak cocok** dengan `labels` pada Pod, atau semua Pod target sedang gagal melewati `readinessProbe`!
3.  **Periksa detail aturan routing & backend Ingress:**

    ```
    kubectl describe ingress <nama-ingress>

    ```
4.  **Menjalankan Pod Utilitas Jaringan Sementara (`dnsutils` / `netshoot`) untuk Menguji DNS & Port dari Dalam Klaster:**

    ```
    kubectl run -it --rm net-debug --image=nicolaka/netshoot -- sh
    # Di dalam shell Pod net-debug, jalankan pengujian:
    # nslookup backend-api-service
    # curl -Iv http://backend-api-service:80/health
    # nc -zv postgres-service 5432
    ```
