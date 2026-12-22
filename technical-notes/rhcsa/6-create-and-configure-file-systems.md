# #6 Create and configure file systems

## Create and Configure File Systems (RHCSA)

> **Prinsip Utama Ujian RHCSA:** Selalu pastikan setiap mount lokal maupun NFS terdaftar di `/etc/fstab` (atau `autofs` jika diminta _on-demand_), dan uji dengan `systemctl daemon-reload && mount -a` sebelum reboot.

### A. Create, Mount, Unmount, and Use VFAT, ext4, and XFS File Systems

#### Penjelasan

RHEL mendukung berbagai jenis filesystem untuk kebutuhan berbeda:

* **XFS:** Default RHEL. Sangat cepat untuk file besar, mendukung _online grow_, tetapi **tidak bisa di-shrink** (dikecilkan).
* **ext4:** Fleksibel, stabil, mendukung _online grow_ dan _offline shrink_.
* **VFAT (FAT32):** Kompatibel lintas OS (Windows/Linux/macOS), sering dipakai untuk partisi EFI atau USB. **Tidak** mendukung permission/ownership Linux standar.

#### Syntax

```
# 1. Membuat filesystem (format)
mkfs.xfs [-L <label>] /dev/<device>
mkfs.ext4 [-L <label>] /dev/<device>
mkfs.vfat [-n <label>] /dev/<device>    # Butuh paket 'dosfstools'

# 2. Mount & Unmount sementara (runtime)
mkdir -p /mnt/<tujuan>
mount /dev/<device> /mnt/<tujuan>
umount /mnt/<tujuan>                    # Atau: umount /dev/<device>

# 3. Cek UUID, mount aktif, & jika target busy saat umount
blkid /dev/<device>
df -hT
lsblk -f
lsof /mnt/<tujuan>                      # Cek proses yang masih mengunci mount point

# 4. Mount permanen di /etc/fstab
# UUID=<uuid>   /mnt/<tujuan>   <xfs|ext4|vfat>   defaults   0 0
systemctl daemon-reload
mount -a

```

#### Contoh

Memformat `/dev/sdb1` sebagai `xfs`, `/dev/sdb2` sebagai `ext4`, dan `/dev/sdb3` sebagai `vfat`, lalu me-mount ketiganya secara permanen:

```
# Format
mkfs.xfs -L DATA_XFS /dev/sdb1
mkfs.ext4 -L DATA_EXT4 /dev/sdb2
mkfs.vfat -n DATA_VFAT /dev/sdb3

# Buat mount point
mkdir -p /mnt/{xfs,ext4,vfat}

# Ambil UUID lalu masukkan ke /etc/fstab (contoh menggunakan LABEL)
cat << 'EOF' >> /etc/fstab
LABEL=DATA_XFS   /mnt/xfs   xfs   defaults  0 0
LABEL=DATA_EXT4  /mnt/ext4  ext4  defaults  0 0
LABEL=DATA_VFAT  /mnt/vfat  vfat  defaults  0 0
EOF

# Terapkan & verifikasi
systemctl daemon-reload
mount -a
df -hT /mnt/{xfs,ext4,vfat}

```

#### Practice

1. Siapkan 3 partisi kecil (masing-masing `200MiB`) di disk lab.
2. Format masing-masing sebagai `xfs`, `ext4`, dan `vfat`.
3. Mount ketiganya secara permanen lewat `/etc/fstab` menggunakan UUID.
4. Uji dengan `systemctl daemon-reload && mount -a`, buat file di masing-masing direktori, lalu coba `umount` salah satunya.

#### Common Mistakes

* **Error `target is busy` saat `umount`:** Biasanya karena shell kamu sendiri masih berada di dalam direktori tersebut (`cd /mnt/data`). Keluar dulu dengan `cd ~` baru jalankan `umount`.
* **Perintah `mkfs.vfat` tidak ditemukan:** Instal dulu paketnya dengan `dnf install -y dosfstools`.
* **Lupa `systemctl daemon-reload` setelah edit `/etc/fstab`:** Selalu jalankan `daemon-reload` agar systemd memperbarui unit mount-nya.

### B. Mount and Unmount Network File Systems Using NFS

#### Penjelasan

**NFS (Network File System)** memungkinkan server Linux me-mount direktori dari server lain melalui jaringan sehingga terasa seperti direktori lokal. Di sisi klien RHEL, kamu membutuhkan paket **`nfs-utils`**.

Untuk mount NFS permanen di `/etc/fstab`, sangat disarankan menambahkan opsi **`_netdev`** agar sistem menunggu jaringan aktif terlebih dahulu sebelum mencoba me-mount NFS saat boot.

#### Syntax

```
# 1. Instal utilitas klien NFS
dnf install -y nfs-utils

# 2. Cek daftar direktori yang di-export oleh NFS server (opsional, tergantung versi NFS)
showmount -e <ip-atau-host-server>

# 3. Mount & Unmount NFS secara manual (runtime)
mkdir -p /mnt/nfs
mount -t nfs <server>:/<path-export> /mnt/nfs
umount /mnt/nfs

# 4. Mount NFS permanen di /etc/fstab
# <server>:/<path-export>   /mnt/nfs   nfs   defaults,_netdev   0 0
systemctl daemon-reload
mount -a

```

#### Contoh

Me-mount share `/exports/shared` dari server `192.168.10.20` ke `/mnt/shared` secara permanen:

```
dnf install -y nfs-utils
mkdir -p /mnt/shared

# Tambahkan ke /etc/fstab
echo "192.168.10.20:/exports/shared  /mnt/shared  nfs  defaults,_netdev  0 0" >> /etc/fstab

# Terapkan & verifikasi
systemctl daemon-reload
mount -a
df -hT /mnt/shared

```

#### Practice

1. Instal paket `nfs-utils`.
2. Cek export yang tersedia di NFS server lab menggunakan `showmount -e <server>`.
3. Mount share tersebut ke `/mnt/nfs_lab` secara permanen di `/etc/fstab` dengan opsi `defaults,_netdev`.
4. Verifikasi dengan `mount -a` dan `df -hT /mnt/nfs_lab`.

#### Common Mistakes

* **Lupa opsi `_netdev` di `/etc/fstab`:** Bisa memperlambat atau menggagalkan proses boot jika jaringan belum siap saat sistem membaca `/etc/fstab`.
* **Lupa menginstal `nfs-utils`:** Perintah `mount -t nfs` akan gagal dengan error _bad option_ atau _helper program not found_.

### C. Configure `autofs`

#### Penjelasan

**`autofs`** me-mount filesystem (paling sering **NFS**, terutama _home directory_ user) secara **otomatis saat diakses (on-demand)** dan otomatis me-unmount setelah tidak dipakai (_idle_, default 5 menit). Jauh lebih hemat resource daripada `/etc/fstab` dan **sangat sering keluar di ujian RHCSA**.

Ada dua jenis pemetaan (_map_) di `autofs`:

1. **Indirect Map:** Memetakan banyak sub-direktori di bawah satu direktori induk (contoh: `/rhome/user1`, `/rhome/user2` menggunakan wildcard `*` dan `&`).
2. **Direct Map:** Memetakan langsung ke satu path absolut tertentu (menggunakan `/-` di master map).

Konfigurasi modular diletakkan di `/etc/auto.master.d/<nama>.autofs`.

#### Syntax

```
# 1. Instal dan aktifkan service autofs
dnf install -y autofs nfs-utils
systemctl enable --now autofs

# 2. Master Map: /etc/auto.master.d/<nama>.autofs
# Format Indirect : <parent-dir>   /etc/auto.<nama>
# Format Direct   : /-             /etc/auto.<nama>

# 3. File Map: /etc/auto.<nama>
# Format Indirect (spesifik) : <subdir>   -<opsi>   <server>:/<path>
# Format Indirect (wildcard) : *          -<opsi>   <server>:/<path>/&
# Format Direct              : /path/penuh -<opsi>  <server>:/<path>

# 4. Terapkan perubahan
systemctl restart autofs

```

#### Contoh

**Kasus Klasik RHCSA:** Me-mount otomatis home directory semua user dari NFS server `192.168.10.20:/rhome/<user>` ke lokal `/rhome/<user>` menggunakan **Indirect Wildcard Map**:

```
# Instal paket
dnf install -y autofs nfs-utils

# 1. Buat Master Map (ekstensi WAJIB .autofs)
echo "/rhome  /etc/auto.rhome" > /etc/auto.master.d/rhome.autofs

# 2. Buat Mapping File (wildcard * cocok dengan nama folder, & menggantikan nama tsb)
echo "*  -rw,sync,fstype=nfs4  192.168.10.20:/rhome/&" > /etc/auto.rhome

# 3. Aktifkan & restart autofs
systemctl enable --now autofs
systemctl restart autofs

# 4. Uji dengan mengakses langsung (mount terjadi otomatis saat di-cd/ls!)
ls /rhome/ldapuser1
df -hT /rhome/ldapuser1

```

#### Practice

1. Instal `autofs` dan pastikan service-nya `enabled` dan `active`.
2. Buat konfigurasi **Direct Map** di `/etc/auto.master.d/direct.autofs` (`/- /etc/auto.direct`) untuk me-mount `<server>:/exports/data` ke `/mnt/auto_data`.
3. Restart `autofs`, lalu akses `ls /mnt/auto_data` dan cek apakah langsung ter-mount di `df -hT`.

#### Common Mistakes

* **Lupa ekstensi `.autofs` di `/etc/auto.master.d/`:** `autofs` hanya membaca file berakhiran `.autofs` di direktori tersebut.
* **Lupa tanda `&` pada wildcard map:** Tanda `*` di kiri harus dipasangkan dengan `&` di kanan (`server:/rhome/&`) agar nama user otomatis disubstitusi.
* **Cek `ls /rhome` kosong lalu panik:** Pada Indirect Map, sub-direktori tidak muncul sebelum kamu mengaksesnya secara eksplisit (misal `cd /rhome/user1` atau `ls /rhome/user1`).

### D. Extend Existing Logical Volumes

#### Penjelasan

Saat kapasitas partisi/LV penuh, kamu bisa memperluasnya secara **online (tanpa unmount dan tanpa menghapus data)**. Alurnya:

1. Cek sisa ruang di **VG** (`vgs`).
2. Jika VG penuh, tambahkan PV baru ke VG (`pvcreate` $\rightarrow$ `vgextend`).
3. Perluas **LV sekaligus filesystem-nya** dalam satu langkah menggunakan `lvextend -r`.

#### Syntax

```
# 1. Cek kapasitas VG dan LV saat ini
vgs
lvs
df -hT

# 2. (Jika VG penuh) Tambah PV baru ke VG
pvcreate /dev/<partisi-baru>
vgextend <nama-vg> /dev/<partisi-baru>

# 3. Extend LV + Filesystem sekaligus (-r = --resizefs)
lvextend -r -L +<tambahan> /dev/<vg>/<lv>       # Tambah ukuran (misal +500M)
lvextend -r -L <ukuran-akhir> /dev/<vg>/<lv>    # Ubah total ukuran (misal 2G)
lvextend -r -l +100%FREE /dev/<vg>/<lv>         # Ambil semua sisa ruang VG

# 4. (Hanya jika lupa flag -r) Resize filesystem manual
xfs_growfs <mount-point>                        # Untuk XFS
resize2fs /dev/<vg>/<lv>                        # Untuk ext4

```

#### Contoh

Memperluas `/dev/vg_data/lv_app` sebesar `500 MiB` secara online:

```
# Cek sisa ruang di vg_data
vgs vg_data

# Perluas LV dan filesystem sekaligus
lvextend -r -L +500M /dev/vg_data/lv_app

# Verifikasi kapasitas baru
lvs /dev/vg_data/lv_app
df -hT

```

#### Practice

1. Cek daftar LV yang sedang ter-mount dengan `lvs` dan `df -hT`.
2. Perluas salah satu LV lab sebesar `+100M` menggunakan `lvextend -r -L +100M /dev/<vg>/<lv>`.
3. Pastikan ukuran di `lvs` dan `df -hT` sama-sama bertambah.

#### Common Mistakes

* **Lupa flag `-r`:** Ukuran LV bertambah di `lvs`, tetapi ruang kosong di `df -h` tidak berubah.
* **Tertukar `+500M` dengan `500M`:** `+500M` berarti _menambah_ 500M; `500M` berarti _menjadikan total_ 500M.

### E. Diagnose and Correct File Permission Problems

#### Penjelasan

Selain permission standar `ugo/rwx`, masalah akses di RHEL sering melibatkan **Special Permissions** (untuk direktori kolaborasi) dan **ACL (Access Control Lists)** (untuk izin spesifik ke satu user/group tertentu tanpa mengubah kepemilikan dasar).

##### 1. Special Permissions (Digit Oktal ke-4)

| **Nama**       | **Oktal** | **Simbol** | **Efek pada Direktori (Paling Penting di RHCSA)**                                     |
| -------------- | --------- | ---------- | ------------------------------------------------------------------------------------- |
| **SUID**       | `4`       | `u+s`      | File dieksekusi sebagai _owner_ file (contoh: `/usr/bin/passwd`)                      |
| **SGID**       | `2`       | `g+s`      | File baru di dalam direktori **otomatis mewarisi Group direktori**                    |
| **Sticky Bit** | `1`       | `o+t`      | User hanya bisa menghapus **file miliknya sendiri** di direktori tsb (contoh: `/tmp`) |

##### 2. ACL (Access Control Lists)

Digunakan saat permission `u/g/o` tidak cukup (misal: memberi akses `rw` khusus ke user `budi` pada file milik `root:sysadmin` tanpa memasukkan `budi` ke grup `sysadmin`). Jika file punya ACL, tanda `+` muncul di ujung output `ls -l` (misal `-rw-rwxr--+`).

#### Syntax

```
# 1. Set Special Permissions
chmod 2770 /srv/shared                  # SGID (2) + rwxrwx--- (770)
chmod g+s /srv/shared                   # Cara simbolik SGID
chmod 1777 /srv/public                  # Sticky Bit (1) + rwxrwxrwx (777)
chmod +t /srv/public                    # Cara simbolik Sticky Bit

# 2. Kelola ACL (getfacl / setfacl)
getfacl <file-atau-dir>                         # Lihat ACL saat ini
setfacl -m u:<user>:<rwx> <target>              # Beri izin spesifik ke user
setfacl -m g:<group>:<rwx> <target>             # Beri izin spesifik ke group
setfacl -m d:u:<user>:<rwx> <direktori>         # Default ACL (diwariskan ke file baru di dalam dir)
setfacl -x u:<user> <target>                    # Hapus entri ACL tertentu
setfacl -b <target>                             # Hapus SEMUA ACL pada target

# 3. Cek & ubah umask (default permission file/dir baru)
umask                                           # Default: 0022 (file 644, dir 755)

```

#### Contoh

**Kasus Klasik RHCSA (Collaborative Directory):** Membuat `/srv/dev` milik grup `devteam`, semua file baru otomatis mewarisi grup `devteam` (SGID), anggota lain tidak bisa menghapus file milik temannya (Sticky Bit), dan user `budi` (non-anggota) tetap diberi akses baca-tulis via ACL:

```
mkdir -p /srv/dev
chown :devteam /srv/dev

# Set SGID (2) + Sticky Bit (1) = 3, ditambah 770 -> 3770
chmod 3770 /srv/dev

# Beri akses rwx khusus untuk user budi via ACL (termasuk default ACL untuk file baru)
setfacl -m u:budi:rwx /srv/dev
setfacl -m d:u:budi:rwx /srv/dev

# Verifikasi
ls -ld /srv/dev
getfacl /srv/dev

```

#### Practice

1. Buat direktori `/tmp/tim` dengan group owner `wheel`.
2. Atur agar hanya anggota `wheel` yang bisa mengaksesnya dan setiap file baru di dalamnya otomatis memiliki group `wheel` (`chmod 2770 /tmp/tim`).
3. Berikan akses `r--` (read-only) khusus kepada satu user lokal lain di luar `wheel` menggunakan `setfacl -m u:<user>:r-x /tmp/tim`.
4. Verifikasi dengan `ls -ld /tmp/tim` (cek huruf `s` dan tanda `+`) serta `getfacl /tmp/tim`.

#### Common Mistakes

* **Muncul huruf `S` atau `T` kapital di `ls -l` (misal `rwS` atau `rwT`):** Artinya SGID/Sticky Bit aktif, tetapi izin `x` (execute) belum diberikan. Direktori tanpa `x` tidak bisa dimasuki (`cd`). Pastikan `g+rwx` aktif agar menjadi `s`/`t` kecil.
* **Lupa `x` pada ACL direktori:** Memberi `setfacl -m u:budi:r /srv/dev` tanpa `x` membuat `budi` tetap mendapat _Permission denied_ saat masuk ke direktori. Untuk direktori, selalu berikan minimal `rx`.
* **Mengabaikan SELinux saat troubleshoot&#x20;**_**Permission denied**_**:** Jika `ls -l` dan `getfacl` sudah benar tetapi akses tetap ditolak, cek konteks SELinux dengan `ls -Z`.
