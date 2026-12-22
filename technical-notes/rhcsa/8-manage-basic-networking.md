# #8 Manage Basic Networking

> **Prinsip Utama Ujian RHCSA:** Semua konfigurasi **wajib persisten setelah reboot**. Mengubah state sementara (runtime) tanpa menyimpannya ke disk akan dianggap gagal saat mesin di-reboot oleh skrip penilaian.

### A. Configure IPv4 and IPv6 Addresses

#### Penjelasan

Di RHEL modern, jaringan dikelola oleh **NetworkManager** menggunakan CLI `nmcli` (atau TUI `nmtui`). Konfigurasi persisten disimpan dalam format _keyfile_ di `/etc/NetworkManager/system-connections/`.

— **Network Manager Command Line Interface (NMCLI)**

Digunakan untuk mengelola jaringan menggunakan perintah langsung di terminal.

> * **Melihat status koneksi jaringan**
>
> ```
> nmcli device status
> ```
>
> * **Melihat koneksi yang tersedia**
>
> ```
> nmcli connection show
> ```
>
> * **Mengubah IP menjadi static**
>
> ```
> nmcli connection modify enp03s\
> ipv4.method manual \
> ipv4.addresses 192.168.1.30/24 \
> ipv4.gateway 192.168.1.1 \
> ipv4.dns 8.8.8.8
> ```
>
> * **Mengaktifkan koneksi**
>
> ```
> nmcli connection up enp03s
> ```
>
> * **Menonaktifkan koneksi**
>
> ```
> nmcli connection down ens160
> ```

— Network Manager Text User Interface (NMTUI)

Menyediakan antarmuka berbasis teks yang bisa dinavigasikan menggunakan keyboard.

> * **Membuka nmtui**
>
> ```
> nmtui
> ```
>
> * Terdapat beberapa pilihan:
>   1. **Edit a connection** — Mengubah konfigurasi jaringan seperti IP, gateway, dan DNS.
>   2. **Activate a connection** — Mengaktifkan atau menonaktifkan koneksi.
>   3. **Set system hostname** — Mengubah hostname Linux.
> * Misalnya, untuk mengubah IP menjadi static:
>   1. Pilih `Edit a connection`.
>   2. Pilih interface jaringan.
>   3. Ubah IPv4 Configuration menjadi `Manual`.
>   4. Masukkan IP Address, Gateway, dan DNS.
>   5. Simpan konfigurasi.

Pahami dua konsep dasarnya:

* **Device:** Interface fisik/virtual (misal: `eth0`, `ens160`, `enp0s3`).
* **Connection:** Profil konfigurasi yang ditempelkan ke sebuah device (misal: `System eth0`, `static-lan`). Satu device bisa punya banyak profil, tetapi hanya satu yang aktif dalam satu waktu.
* Perintah `ip` (dari `iproute2`) hanya untuk **inspeksi** atau perubahan **sementara** (hilang saat reboot). Gunakan `nmcli` untuk perubahan permanen.

#### Syntax

```
# 1. Cek device dan daftar connection profile
nmcli dev status
nmcli con show

# 2. Buat connection profile baru (IPv4 & IPv6)
nmcli con add type ethernet con-name <nama-profil> ifname <device> \
  ipv4.addresses <ip/prefix> ipv4.gateway <gw> ipv4.method manual \
  ipv6.addresses <ip6/prefix> ipv6.gateway <gw6> ipv6.method manual

# 3. Modifikasi profile yang sudah ada
nmcli con mod <nama-profil> ipv4.addresses <ip/prefix> ipv4.method manual
nmcli con mod <nama-profil> +ipv4.addresses <ip-sekunder/prefix>   # Tambah IP tanpa menimpa

# 4. Terapkan perubahan (WAJIB setelah nmcli con mod)
nmcli con up <nama-profil>

# 5. Verifikasi runtime
ip -br addr
ip route
ip -6 route
```

#### Contoh

Mengonfigurasi profil `ens160` agar menggunakan IPv4 dan IPv6 statis, lalu menambahkan IPv4 sekunder:

```
# Set IPv4 & IPv6 statis pada profil "ens160"
nmcli con mod ens160 \
  ipv4.addresses 192.168.10.50/24 \
  ipv4.gateway 192.168.10.1 \
  ipv4.dns "8.8.8.8 1.1.1.1" \
  ipv4.method manual \
  ipv6.addresses 2001:db8:10::50/64 \
  ipv6.gateway 2001:db8:10::1 \
  ipv6.method manual

# Tambahkan secondary IPv4 (gunakan tanda +)
nmcli con mod ens160 +ipv4.addresses 192.168.10.51/24

# Aktifkan perubahan
nmcli con up ens160

# Verifikasi
ip addr show ens160
ping -c 2 192.168.10.1
ping6 -c 2 2001:db8:10::1
```

#### Practice

1. Cek nama device aktif dan profil koneksinya dengan `nmcli con show`.
2. Ubah profil tersebut agar menggunakan IPv4 `172.25.250.10/24`, gateway `172.25.250.254`, dan IPv6 `fddb:fe2a:ab1e::10/64`.
3. Tambahkan IPv4 kedua `172.25.250.11/24` di interface yang sama tanpa menghapus IP pertama.
4. Aktifkan profil dengan `nmcli con up`, lalu pastikan kedua IPv4 dan IPv6 muncul di `ip -br addr` dan tetap bertahan setelah `reboot`.

#### Common Mistakes

* **Lupa `nmcli con up <profil>`:** Perintah `nmcli con mod` hanya menulis ke file konfigurasi, belum mengubah IP yang sedang berjalan.
* **Lupa tanda `+` saat menambah IP/DNS kedua:** Menjalankan `nmcli con mod <profil> ipv4.addresses <ip-baru>` tanpa `+` akan **menimpa** IP lama.
* **Lupa `ipv4.method manual` / `ipv6.method manual`:** Jika masih `auto`, interface tetap meminta IP dari DHCP/SLAAC bersamaan dengan IP statis.
* **Pakai `ip addr add` untuk konfigurasi ujian:** Perubahan via `ip` langsung hilang saat reboot.
* **Lupa subnet prefix:** Menulis `192.168.10.50` tanpa `/24` akan otomatis diset sebagai `/32` dan memutus akses ke subnet.

### B. Configure Hostname Resolution

#### Penjelasan

Ada dua hal yang tercakup di sini: mengatur **identitas hostname** mesin dan mengatur **cara mesin menerjemahkan hostname menjadi IP**.

Urutan resolusi nama ditentukan oleh baris `hosts:` di `/etc/nsswitch.conf` (default: `files dns`):

1. **Lokal (`/etc/hosts`):** Dicek pertama kali. Cocok untuk mapping statis antar-server di lab/internal tanpa DNS server.
2. **DNS (`/etc/resolv.conf`):** Dicek jika tidak ditemukan di `/etc/hosts`. Di RHEL, file ini **dikelola otomatis oleh NetworkManager**, jadi konfigurasi DNS harus lewat `nmcli`.
3. **Hostname Sistem (`/etc/hostname`):** Diubah secara permanen menggunakan `hostnamectl`.

#### Syntax

```
# 1. Cek dan ubah static hostname (persisten ke /etc/hostname)
hostnamectl status
hostnamectl set-hostname <fqdn>         # Di RHEL 9+ bisa juga: hostnamectl hostname <fqdn>

# 2. Tambah resolusi lokal (/etc/hosts)
# Format: <IP_ADDRESS>   <FQDN>   <SHORT_HOSTNAME/ALIAS>

# 3. Atur DNS server & search domain lewat NetworkManager
nmcli con mod <nama-profil> ipv4.dns "<dns1> <dns2>"
nmcli con mod <nama-profil> ipv4.dns-search "<domain>"
nmcli con mod <nama-profil> ipv4.ignore-auto-dns yes   # Wajib jika pakai DHCP tapi ingin DNS custom
nmcli con up <nama-profil>

# 4. Uji resolusi nama
getent hosts <hostname>     # Mengikuti urutan /etc/nsswitch.conf (/etc/hosts lalu DNS)
dig <hostname>              # Langsung query ke DNS server (mengabaikan /etc/hosts)
```

#### Contoh

Mengatur hostname mesin menjadi `node1.lab.local`, memetakan server internal di `/etc/hosts`, dan mengatur DNS server:

```
# Set hostname
hostnamectl set-hostname node1.lab.local

# Tambahkan mapping lokal ke /etc/hosts
echo "192.168.10.60   db1.lab.local db1" >> /etc/hosts

# Set DNS server & search domain di profil ens160
nmcli con mod ens160 ipv4.dns "192.168.10.2 8.8.8.8"
nmcli con mod ens160 ipv4.dns-search "lab.local"
nmcli con up ens160

# Verifikasi
cat /etc/resolv.conf
getent hosts db1
```

#### Practice

1. Ubah hostname sistem menjadi `servera.example.com` dan verifikasi isi `/etc/hostname`.
2. Tambahkan entry di `/etc/hosts` agar `serverb.example.com` dan alias `serverb` mengarah ke `192.168.10.20`.
3. Konfigurasikan profil network aktif agar menggunakan DNS `1.1.1.1` dengan search domain `example.com`.
4. Uji resolusi `serverb` dengan `getent hosts serverb` dan cek `/etc/resolv.conf` setelah `nmcli con up`.

#### Common Mistakes

* **Edit `/etc/resolv.conf` secara manual:** Perubahan manual akan ditimpa ulang oleh NetworkManager saat service restart atau reboot.
* **Menguji `/etc/hosts` dengan `dig` atau `nslookup`:** Keduanya hanya membaca DNS server dan **mengabaikan** `/etc/hosts`. Gunakan `getent hosts` atau `ping` untuk mengetes `/etc/hosts`.
* **Lupa `ipv4.ignore-auto-dns yes` saat interface masih DHCP:** DNS bawaan dari router DHCP akan tetap masuk dan mendahului DNS manual di `/etc/resolv.conf`.

### C. Configure Network Services to Start Automatically at Boot

#### Penjelasan

Semua service di RHEL diatur oleh **systemd** (`systemctl`). Agar layanan jaringan siap dipakai setelah reboot, ada dua lapisan yang harus dipastikan aktif otomatis:

1. **Network Interface Autoconnect:** Profil di NetworkManager harus memiliki `connection.autoconnect yes` agar IP langsung naik saat booting.
2. **Systemd Service Enablement:** Service jaringan (seperti `NetworkManager`, `sshd`, `firewalld`, `httpd`, `chronyd`) harus berstatus `enabled` dan `active (running)`.

Untuk memastikan service benar-benar mendengar (listening) di port dan IP yang benar, gunakan `ss` (pengganti `netstat`).

#### Syntax

```
# 1. Manajemen status & boot service
systemctl enable --now <service>        # Aktifkan sekarang + otomatis jalan saat boot
systemctl disable --now <service>       # Matikan sekarang + jangan jalan saat boot
systemctl restart <service>             # Terapkan perubahan konfigurasi service
systemctl status <service>              # Cek detail status & log singkat
systemctl is-enabled <service>          # Cek apakah auto-start saat boot
systemctl is-active <service>           # Cek apakah sedang running
systemctl unmask <service>              # Buka kunci jika service dalam status "masked"

# 2. Pastikan koneksi network auto-connect saat boot
nmcli con mod <nama-profil> connection.autoconnect yes

# 3. Verifikasi port yang sedang listening
ss -tulpn                               # -t TCP, -u UDP, -l listening, -p process, -n numeric
```

#### Contoh

Memastikan `httpd` (web server) dan `NetworkManager` menyala saat ini juga sekaligus otomatis berjalan saat boot, lalu memverifikasi port aktif:

```
# Enable dan jalankan service sekaligus
systemctl enable --now httpd
systemctl enable --now NetworkManager

# Pastikan interface naik otomatis saat boot
nmcli con mod ens160 connection.autoconnect yes

# Verifikasi status dan port
systemctl is-active httpd && systemctl is-enabled httpd
ss -tulpn | grep httpd
```

#### Practice

1. Pastikan service `sshd` dan `chronyd` dalam keadaan `active` dan `enabled`.
2. Cek apakah profil koneksi utama memiliki `connection.autoconnect: yes` menggunakan `nmcli con show <profil> | grep autoconnect`.
3. Gunakan `ss -tulpn` untuk melihat di port dan alamat IP berapa `sshd` sedang listening.
4. Lakukan `reboot`, lalu pastikan semua service dan koneksi jaringan langsung aktif tanpa intervensi manual.

#### Common Mistakes

* **Hanya menjalankan `systemctl start` tanpa `enable`:** Service jalan saat itu juga, tetapi mati total setelah reboot.
* **Hanya menjalankan `systemctl enable` tanpa `--now` (atau `start`):** Service baru jalan setelah reboot, tetapi belum berjalan saat ini.
* **Service berstatus `masked`:** Menjalankan `enable` atau `start` pada unit yang di-mask akan gagal. Harus `systemctl unmask <service>` terlebih dahulu.
* **Tidak mengecek alamat bind di `ss -tulpn`:** Service bisa saja berstatus `active`, tetapi hanya listen di `127.0.0.1` (loopback) sehingga tetap tidak bisa diakses dari jaringan luar.

### D. Restrict Network Access Using firewalld and firewall-cmd

#### Penjelasan

`firewalld` adalah frontend dinamis untuk `nftables` yang mengelompokkan aturan ke dalam **Zones** (misal: `public`, `internal`, `dmz`, `trusted`, `drop`). Setiap interface atau source IP/subnet dipetakan ke sebuah zone.

Konsep terpenting di `firewall-cmd` adalah perbedaan **Runtime** vs **Permanent**:

| Mode          | Flag           | Efek Langsung?               | Bertahan Setelah Reload/Reboot? |
| ------------- | -------------- | ---------------------------- | ------------------------------- |
| **Runtime**   | _(tanpa flag)_ | Ya                           | **Tidak**                       |
| **Permanent** | `--permanent`  | **Tidak** (butuh `--reload`) | Ya                              |

#### Syntax

```
# 1. Inspeksi status & aturan
firewall-cmd --state
firewall-cmd --get-default-zone
firewall-cmd --get-active-zones
firewall-cmd --list-all [--zone=<zone>]
firewall-cmd --get-services                     # Daftar nama service yang dikenal firewalld

# 2. Mengizinkan / memblokir service atau port (permanen)
firewall-cmd --permanent --add-service=<service> [--zone=<zone>]
firewall-cmd --permanent --remove-service=<service> [--zone=<zone>]
firewall-cmd --permanent --add-port=<port>/<tcp|udp> [--zone=<zone>]
firewall-cmd --permanent --remove-port=<port>/<tcp|udp> [--zone=<zone>]

# 3. Manajemen zone (interface & source IP)
firewall-cmd --permanent --zone=<zone> --change-interface=<device>
firewall-cmd --permanent --zone=<zone> --add-source=<ip/prefix>

# 4. Rich Rules (aturan granular: berdasarkan source IP, service/port, action)
firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="<ip/prefix>" service name="<service>" <accept|reject|drop>'

# 5. Terapkan konfigurasi permanen ke runtime
firewall-cmd --reload

# Alternatif: simpan semua aturan runtime saat ini ke permanen
firewall-cmd --runtime-to-permanent
```

#### Contoh

Membuka akses HTTP dan port custom `8080/tcp` pada default zone, serta menolak akses SSH khusus dari IP `192.168.10.99`:

```
# Pastikan firewalld berjalan
systemctl enable --now firewalld

# Izinkan HTTP dan port 8080/tcp secara permanen
firewall-cmd --permanent --add-service=http
firewall-cmd --permanent --add-port=8080/tcp

# Blokir akses SSH dari satu IP spesifik dengan rich rule
firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="192.168.10.99" service name="ssh" reject'

# Reload agar aturan permanen langsung aktif
firewall-cmd --reload

# Verifikasi hasil akhir
firewall-cmd --list-all
```

#### Practice

1. Cek zone aktif dan interface yang terpasang padanya menggunakan `firewall-cmd --get-active-zones`.
2. Izinkan traffic `https` dan port `8443/tcp` secara permanen di default zone.
3. Buat rich rule permanen untuk mengizinkan akses port `3306/tcp` **hanya** dari subnet `192.168.10.0/24`.
4. Jalankan `firewall-cmd --reload` dan pastikan semua rule muncul di output `firewall-cmd --list-all`.

#### Common Mistakes

* **Lupa `--permanent`:** Rule langsung bekerja saat dites, tetapi lenyap setelah reload/reboot.
* **Pakai `--permanent` tapi lupa `--reload`:** Rule tersimpan di disk, tetapi belum aktif di runtime sehingga tes koneksi langsung gagal.
* **Mengubah zone yang salah:** Mengedit zone `public` padahal interface sedang menempel di zone `internal` atau `dmz`. Selalu cek dengan `--get-active-zones`.
* **Salah protokol (`tcp` vs `udp`):** Misalnya membuka `53/tcp` saja untuk DNS tanpa `53/udp`, atau salah ketik `8080` tanpa `/tcp`.
* **Jebakan SELinux (Klasik RHCSA):** Membuka port non-standar di `firewalld` (misal `httpd` di port `82/tcp`) **tidak cukup** jika SELinux belum mengizinkan port tersebut (`semanage port -a -t http_port_t -p tcp 82`). Firewall mengatur lalu lintas jaringan; SELinux mengatur izin proses mengakses port.
