---
description: >-
  Panduan ini mencakup langkah-langkah instalasi layanan SSH server, konfigurasi
  firewall, hingga pemasangan public key untuk autentikasi tanpa kata sandi di
  Oracle Linux 9.
---

# Setup SSH

### 1. Instalasi dan Aktivasi Layanan SSH Server

Pastikan paket `openssh-server` terpasang dan berjalan di sistem:

1.  **Instal OpenSSH Server** (jika belum terpasang):

    ```
    sudo dnf install -y openssh-server
    ```

    _Verifikasi:_ Pastikan output diakhiri dengan pesan `Complete!` atau `Nothing to do.`.
2.  **Aktifkan dan jalankan layanan `sshd`:**

    ```
    sudo systemctl enable --now sshd
    ```

    _Verifikasi:_ Cek status layanan dengan `sudo systemctl status sshd` dan pastikan muncul tulisan **`active (running)`**.
3.  **Buka port SSH di firewall:**

    ```
    sudo firewall-cmd --permanent --add-service=ssh
    sudo firewall-cmd --reload
    ```

    _Verifikasi:_ Jalankan `sudo firewall-cmd --list-services` dan pastikan **`ssh`** ada dalam daftar layanan yang diizinkan.

### 2. Menambahkan SSH Public Key ke `~/.ssh`

Jika Anda sudah memiliki _public key_ (misalnya dari komputer klien menggunakan perintah `ssh-keygen`), pasang kunci tersebut ke server OL9:

1.  **Buat direktori `~/.ssh` dan atur izin aksesnya** (permission sangat ketat di OL9; jika terlalu terbuka, SSH akan menolak _key_):

    ```
    mkdir -p ~/.ssh
    chmod 700 ~/.ssh
    ```

    _Verifikasi:_ Jalankan `ls -ld ~/.ssh` dan pastikan izin aksesnya tercatat sebagai **`drwx------`**.
2.  **Masukkan&#x20;**_**public key**_**&#x20;ke file `authorized_keys`:** Ganti teks `ssh-ed25519 AAAA...` di bawah dengan isi lengkap _public key_ Anda (bisa dicek di komputer klien melalui `cat ~/.ssh/id_ed25519.pub` atau `cat ~/.ssh/id_rsa.pub`):

    ```
    echo "ssh-ed25519 AAAA... user@host" >> ~/.ssh/authorized_keys
    ```

    _Verifikasi:_ Jalankan `cat ~/.ssh/authorized_keys` dan pastikan satu baris kunci Anda sudah masuk secara utuh tanpa terpotong.
3.  **Atur izin akses file `authorized_keys`:**

    ```
    chmod 600 ~/.ssh/authorized_keys
    ```

    _Verifikasi:_ Jalankan `ls -l ~/.ssh/authorized_keys` dan pastikan izinnya tercatat sebagai **`-rw-------`**.
4.  **Pulihkan konteks SELinux** (wajib di Oracle Linux 9 jika direktori `~/.ssh` dibuat secara manual):

    ```
    restorecon -Rv ~/.ssh
    ```

    _Verifikasi:_ Terminal akan menampilkan pesan _relabeling_ jika konteks diperbarui, atau tidak menampilkan error jika sudah sesuai.

### 3. Pengujian Koneksi

Dari komputer klien Anda, coba hubungkan ke server OL9:

```
ssh username@ip-address-server
```

Jika konfigurasi berhasil, Anda akan langsung masuk ke terminal OL9 tanpa diminta memasukkan kata sandi akun server.

### Catatan Tambahan (Opsional)

*   **Menggunakan `ssh-copy-id`:** Jika akses SSH menggunakan kata sandi saat ini sudah aktif dari komputer klien, langkah pada **Bagian 2** dapat dipersingkat menjadi satu perintah dari komputer klien:

    ```
    ssh-copy-id username@ip-address-server
    ```
* **Menonaktifkan Login Password (Hardening):** Setelah memastikan login menggunakan SSH key berjalan lancar, Anda dapat mematikan login berbasis password dengan mengedit `/etc/ssh/sshd_config` (ubah `PasswordAuthentication no`), lalu jalankan `sudo systemctl restart sshd`.
