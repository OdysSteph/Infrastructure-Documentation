# #5 Configure local storage

## Configure Local Storage (RHCSA)

> **Prinsip Utama Ujian RHCSA:** Kesalahan di `/etc/fstab` bisa membuat sistem gagal boot (_emergency mode_). Selalu uji dengan `mount -a` dan `systemctl daemon-reload` sebelum melakukan `reboot`.

### A. List, Create, and Delete Partitions on GPT Disks

#### Penjelasan

**GPT (GUID Partition Table)** adalah standar tabel partisi modern pengganti MBR yang mendukung disk > 2 TB dan hingga 128 partisi primer. Di RHEL, kamu bisa mengelola partisi GPT menggunakan `parted` (bisa _one-liner_ / skrip) atau `fdisk` / `gdisk` (interaktif).

Setelah mengubah tabel partisi, selalu beritahu kernel agar membaca ulang tabel partisi menggunakan `udevadm settle` atau `partprobe`.

#### Syntax

```
# 1. Inspeksi disk dan partisi
lsblk -f                                # Lihat struktur disk, filesystem, UUID, mountpoint
parted /dev/<disk> print                # Lihat tabel partisi disk tertentu

# 2. Inisialisasi disk baru menjadi GPT
parted /dev/<disk> mklabel gpt

# 3. Buat partisi GPT (non-interaktif dengan parted)
parted /dev/<disk> mkpart <nama> <fs-type> <start> <end>
# Contoh fs-type: xfs, ext4, linux-swap (ini hanya penanda tipe, belum memformat!)

# 4. Tandai partisi sebagai LVM (opsional tapi disarankan untuk PV)
parted /dev/<disk> set <nomor-partisi> lvm on

# 5. Hapus partisi
parted /dev/<disk> rm <nomor-partisi>

# 6. Sinkronisasi tabel partisi ke kernel
udevadm settle

```

#### Contoh

Membuat tabel partisi GPT pada `/dev/sdb`, menambahkan partisi pertama sebesar 2 GiB, dan partisi kedua sebesar 1 GiB untuk LVM:

```
# Buat label GPT
parted /dev/sdb mklabel gpt

# Buat partisi 1 (1MiB - 2049MiB = 2GiB)
parted /dev/sdb mkpart primary xfs 1MiB 2049MiB

# Buat partisi 2 (2049MiB - 3073MiB = 1GiB) dan set flag LVM
parted /dev/sdb mkpart data 2049MiB 3073MiB
parted /dev/sdb set 2 lvm on

# Pastikan kernel mengenali partisi baru
udevadm settle
lsblk /dev/sdb

```

#### Practice

1. Cek disk kosong yang tersedia di mesin lab dengan `lsblk`.
2. Inisialisasi disk tersebut dengan label `gpt` menggunakan `parted`.
3. Buat satu partisi berukuran `500MiB`, lalu verifikasi dengan `parted /dev/<disk> print`.
4. Hapus partisi tersebut menggunakan `parted /dev/<disk> rm 1` dan jalankan `udevadm settle`.

#### Common Mistakes

* **Lupa `udevadm settle`:** Partisi baru kadang belum muncul di `/dev/` jika kernel belum selesai memproses event `udev`.
* **Salah mengira `mkpart ... xfs` sudah memformat partisi:** Parameter `xfs` di `parted` hanya memberi label tipe partisi, bukan membuat filesystem. Tetap harus dijalankan `mkfs.xfs`.
* **Menghapus partisi yang sedang di-mount:** Selalu `umount` partisi terlebih dahulu sebelum menghapusnya.

### B. Create and Remove Physical Volumes

#### Penjelasan

**LVM (Logical Volume Manager)** memecah storage menjadi 3 lapisan: **Physical Volume (PV)** $\rightarrow$ **Volume Group (VG)** $\rightarrow$ **Logical Volume (LV)**.

**PV** adalah fondasi paling bawah: berupa seluruh disk mentah (misal `/dev/sdb`) atau sebuah partisi (misal `/dev/sdb1`) yang diinisialisasi agar bisa dikelola oleh LVM.

#### Syntax

```
# 1. Buat Physical Volume
pvcreate /dev/<partisi-atau-disk>

# 2. Inspeksi Physical Volume
pvs                                     # Ringkasan singkat
pvdisplay                               # Detail lengkap

# 3. Hapus Physical Volume (harus tidak tergabung di VG manapun)
pvremove /dev/<partisi-atau-disk>

```

#### Contoh

Menginisialisasi `/dev/sdb1` dan `/dev/sdb2` menjadi PV, lalu menghapus `/dev/sdb2`:

```
pvcreate /dev/sdb1 /dev/sdb2
pvs

# Hapus PV yang tidak terpakai
pvremove /dev/sdb2

```

#### Practice

1. Buat dua partisi berukuran masing-masing `500MiB` di disk lab.
2. Jadikan kedua partisi tersebut sebagai PV dengan `pvcreate`.
3. Cek statusnya dengan `pvs` dan `pvdisplay`.
4. Hapus salah satu PV menggunakan `pvremove`.

#### Common Mistakes

* **Menjalankan `pvremove` saat PV masih di dalam VG:** Perintah akan gagal. PV harus dikeluarkan dulu dari VG (`vgreduce`) atau VG-nya dihapus dulu (`vgremove`).
* **Menimpa disk yang sudah ada datanya:** Selalu pastikan target `pvcreate` benar dengan `lsblk -f` sebelum eksekusi.

### C. Assign Physical Volumes to Volume Groups

#### Penjelasan

**Volume Group (VG)** adalah gabungan dari satu atau lebih PV menjadi satu _storage pool_ besar. Di dalam VG, ruang penyimpanan dibagi menjadi blok-blok kecil yang disebut **Physical Extents (PE)** (ukuran default: `4 MiB`).

#### Syntax

```
# 1. Buat Volume Group baru (opsional: -s untuk menentukan ukuran PE)
vgcreate <nama-vg> /dev/<pv1> [/dev/<pv2>]
vgcreate -s 16M <nama-vg> /dev/<pv1>    # Set ukuran PE menjadi 16 MiB

# 2. Inspeksi Volume Group
vgs
vgdisplay <nama-vg>

# 3. Tambah / kurangi PV pada VG yang sudah ada
vgextend <nama-vg> /dev/<pv-baru>
vgreduce <nama-vg> /dev/<pv-lama>

# 4. Hapus Volume Group (harus kosong dari LV)
vgremove <nama-vg>

```

#### Contoh

Membuat VG bernama `vg_data` dengan ukuran PE `8 MiB` menggunakan `/dev/sdb1`, lalu memperluasnya dengan `/dev/sdb2`:

```
vgcreate -s 8M vg_data /dev/sdb1
vgextend vg_data /dev/sdb2

# Verifikasi ukuran total dan PE size
vgs
vgdisplay vg_data | grep "PE Size"

```

#### Practice

1. Buat VG bernama `vg_lab` dengan PE size `16M` dari PV yang sudah kamu buat.
2. Verifikasi ukuran PE dan kapasitas kosong dengan `vgdisplay vg_lab`.
3. Tambahkan satu PV lagi ke `vg_lab` menggunakan `vgextend`, lalu cek kenaikan kapasitasnya di `vgs`.

#### Common Mistakes

* **Lupa flag `-s` saat soal ujian meminta PE size khusus:** Ukuran PE paling mudah ditentukan saat `vgcreate`. Soal RHCSA sangat sering meminta ukuran PE spesifik (misal `8M` atau `16M`).
* **Menghapus VG yang masih memiliki LV aktif:** Semua LV di dalamnya harus di-unmount dan dihapus dulu dengan `lvremove`.

### D. Create and Delete Logical Volumes

#### Penjelasan

**Logical Volume (LV)** adalah partisi virtual yang dipotong dari kapasitas **VG**. LV inilah yang nantinya diformat dengan filesystem (`xfs`/`ext4`) atau dijadikan `swap`, lalu di-mount ke sistem. Path device LV dapat diakses via `/dev/<nama-vg>/<nama-lv>`.

#### Syntax

```
# 1. Buat Logical Volume berdasarkan ukuran (-L) atau jumlah extent (-l)
lvcreate -n <nama-lv> -L <ukuran> <nama-vg>         # Contoh: -L 500M atau -L 2G
lvcreate -n <nama-lv> -l <jumlah-PE> <nama-vg>      # Contoh: -l 50 (50 extents)
lvcreate -n <nama-lv> -l 100%FREE <nama-vg>         # Pakai semua sisa ruang VG

# 2. Inspeksi Logical Volume
lvs
lvdisplay /dev/<nama-vg>/<nama-lv>

# 3. Hapus Logical Volume (WAJIB umount terlebih dahulu)
lvremove /dev/<nama-vg>/<nama-lv>

```

#### Contoh

Membuat LV `lv_web` sebesar 500 MiB dan LV `lv_logs` sebesar 20 extents di dalam `vg_data`:

```
lvcreate -n lv_web -L 500M vg_data
lvcreate -n lv_logs -l 20 vg_data

# Verifikasi
lvs

```

#### Practice

1. Buat LV bernama `lv_app` sebesar `300M` di dalam `vg_lab`.
2. Buat LV kedua bernama `lv_ext` menggunakan tepat `10` extents (`-l 10`) di `vg_lab`.
3. Cek hasilnya dengan `lvs`, lalu hapus `lv_ext` menggunakan `lvremove`.

#### Common Mistakes

* **Tertukar antara `-L` (kapital) dan `-l` (kecil):** `-L` untuk ukuran kapasitas (`500M`, `2G`), sedangkan `-l` untuk jumlah extents (`50`) atau persentase (`100%FREE`).
* **Menghapus LV yang masih di-mount:** Akan muncul error _Logical volume contains a filesystem in use_. Jalankan `umount` terlebih dahulu.

### E. Configure Systems to Mount File Systems at Boot by UUID or Label

#### Penjelasan

Agar partisi atau LV bisa menyimpan file, ia harus diformat dengan filesystem (`mkfs.xfs` atau `mkfs.ext4`). Agar otomatis ter-mount setiap kali sistem reboot, entri harus didaftarkan di `/etc/fstab`.

Menggunakan **UUID** atau **LABEL** jauh lebih aman daripada nama device (`/dev/sdb1`) karena urutan nama device bisa berubah saat reboot, sedangkan UUID/LABEL selalu tetap.

#### Syntax

```
# 1. Format filesystem (opsional: tambah label dengan -L)
mkfs.xfs -L <label> /dev/<device>
mkfs.ext4 -L <label> /dev/<device>

# 2. Cek UUID dan LABEL
blkid /dev/<device>

# 3. Format baris di /etc/fstab:
# <UUID=... atau LABEL=...>  <mount-point>  <fs-type>  <options>  <dump>  <fsck>
UUID=<uuid-device>           /mnt/data      xfs        defaults   0       0

# 4. Terapkan dan verifikasi /etc/fstab (WAJIB!)
mkdir -p <mount-point>
systemctl daemon-reload                 # Wajib di RHEL 9+ setelah edit /etc/fstab
mount -a                                # Mount semua entri di /etc/fstab
findmnt --verify                        # Cek syntax error di /etc/fstab
df -hT                                  # Verifikasi mount & tipe filesystem

```

#### Contoh

Memformat `/dev/vg_data/lv_web` sebagai `xfs` dengan label `WEB_DATA`, lalu me-mount permanen di `/var/www/data` menggunakan UUID:

```
# Format filesystem
mkfs.xfs -L WEB_DATA /dev/vg_data/lv_web

# Ambil UUID
blkid /dev/vg_data/lv_web

# Buat mount point
mkdir -p /var/www/data

# Tambahkan ke /etc/fstab (ganti UUID sesuai output blkid)
echo "UUID=a1b2c3d4-e5f6-7890-abcd-ef1234567890  /var/www/data  xfs  defaults  0 0" >> /etc/fstab

# Reload systemd & uji mount
systemctl daemon-reload
mount -a
df -hT /var/www/data

```

#### Practice

1. Format `/dev/vg_lab/lv_app` dengan filesystem `ext4` dan beri label `APP_DISK`.
2. Buat direktori `/mnt/app`.
3. Daftarkan di `/etc/fstab` menggunakan `UUID=...` (atau `LABEL=APP_DISK`).
4. Jalankan `systemctl daemon-reload`, `mount -a`, dan `findmnt --verify`, lalu pastikan termount di `df -hT`.

#### Common Mistakes

* **Typo di `/etc/fstab` tanpa dites `mount -a`:** Jika langsung reboot dengan `/etc/fstab` yang salah, sistem akan gagal boot dan masuk ke _Emergency Mode_.
* **Lupa membuat direktori mount point (`mkdir -p`):** `mount -a` akan gagal jika folder tujuan belum ada.
* **Lupa `systemctl daemon-reload`:** Di RHEL 9+, systemd men-generate unit mount dari `/etc/fstab`. Setelah mengedit `/etc/fstab`, selalu jalankan `systemctl daemon-reload`.

### F. Add New Partitions, Logical Volumes, and Swap Non-Destructively

#### Penjelasan

Di lingkungan produksi (dan ujian RHCSA), kamu sering diminta **memperbesar kapasitas** LV yang sudah berisi data tanpa menghapus datanya (_non-destructive_), serta **menambahkan ruang Swap** baru.

* **Extend LV + Filesystem:** Gunakan flag `-r` (`--resizefs`) pada `lvextend` agar LVM sekaligus memperbesar filesystem (`xfs` maupun `ext4`) secara otomatis dan aman saat sedang _online_ (mounted).
* **Menambah Swap:** Bisa menggunakan partisi baru atau LV baru. Swap tidak punya mount point direktori (di `/etc/fstab` ditulis `none` atau `swap`).

#### Syntax

```
# 1. Perbesar LV & Filesystem sekaligus secara online (Non-Destructive)
lvextend -r -L +<tambahan> /dev/<vg>/<lv>       # Tambah ukuran (misal +500M)
lvextend -r -L <ukuran-akhir> /dev/<vg>/<lv>    # Set ke ukuran total tertentu (misal 2G)
lvextend -r -l +100%FREE /dev/<vg>/<lv>         # Ambil semua sisa ruang di VG

# 2. Membuat dan mengaktifkan Swap baru (Non-Destructive)
mkswap /dev/<partisi-atau-lv>                   # Format sebagai swap
swapon /dev/<partisi-atau-lv>                   # Aktifkan langsung (runtime)
swapon --show                                   # Verifikasi swap aktif
free -h                                         # Cek total RAM & Swap

# 3. Entri Swap permanen di /etc/fstab:
UUID=<uuid-swap>   none   swap   defaults   0 0

```

#### Contoh

Memperbesar `/dev/vg_data/lv_web` sebesar `300 MiB` tanpa menghapus data, lalu menambahkan LV swap baru sebesar `512 MiB` secara permanen:

```
# 1. Extend LV + Filesystem secara online
lvextend -r -L +300M /dev/vg_data/lv_web
df -hT /var/www/data

# 2. Buat & aktifkan Swap baru dari VG
lvcreate -n lv_swap -L 512M vg_data
mkswap /dev/vg_data/lv_swap
blkid /dev/vg_data/lv_swap

# Daftarkan ke /etc/fstab (sesuaikan UUID)
echo "UUID=99887766-5544-3322-1100-aabbccddeeff  none  swap  defaults  0 0" >> /etc/fstab

# Reload systemd & aktifkan semua swap di fstab
systemctl daemon-reload
swapon -a
swapon --show

```

#### Practice

1. Buat satu file dummy di dalam `/mnt/app` (`touch /mnt/app/data_penting.txt`).
2. Perbesar `/dev/vg_lab/lv_app` sebesar `+200M` menggunakan `lvextend -r -L +200M /dev/vg_lab/lv_app`.
3. Cek `df -hT /mnt/app` untuk memastikan kapasitas bertambah dan file `data_penting.txt` masih utuh.
4. Buat LV swap sebesar `256M`, format dengan `mkswap`, daftarkan di `/etc/fstab` pakai UUID, jalankan `swapon -a`, dan verifikasi dengan `swapon --show`.

#### Common Mistakes

* **Lupa flag `-r` pada `lvextend`:** Ukuran LV di `lvs` memang bertambah, tetapi ukuran filesystem di `df -h` tetap sama. Jika terlanjur lupa `-r`, jalankan `xfs_growfs <mountpoint>` (untuk XFS) atau `resize2fs /dev/<vg>/<lv>` (untuk ext4).
* **Mencoba mengecilkan (shrink) filesystem XFS:** XFS **tidak mendukung** pengecilan ukuran (_shrink_). Hanya `ext4` yang bisa dikecilkan (dan harus di-unmount serta `e2fsck` dulu).
* **Tertukar `+500M` vs `500M` di `lvextend`:** `-L +500M` artinya _menambah_ 500M dari ukuran sekarang, sedangkan `-L 500M` artinya _mengubah total_ menjadi 500M.
* **Lupa `swapon -a` setelah edit `/etc/fstab`:** Swap baru tidak akan aktif sampai `swapon -a` dijalankan atau sistem di-reboot.
