# HANDOVER — Porting Nura OS → Motorola Moto G34 5G (fogos)

Dokumen acuan utama agar model/AI maupun pengembang lain dapat langsung melanjutkan tanpa harus membaca ulang seluruh log.
Terakhir diperbarui: **28 Oktober 2026**.

---

## 1. TL;DR & Status Terkini

- **Target Device**: Motorola Moto G34 5G (`fogos`, XT2363-9, SoC Qualcomm Snapdragon 695 / SM6375 / Blair).
- **Arsitektur Aktif (Jalur Utama)**: **Clean Slate Mainline Linux 6.12.16 LTS** (`linux-motorola-fogos` r30, build `#31-postmarketOS`).
- **Status Mainline**:
  - **Fase 0 s/d Fase 4: SELESAI 100% / SUKSES BESAR PADA HARDWARE RIIL**.
  - **Fase 5: Native Display DSI / DRM KMS Bring-Up (`panel-mot-txd-ili9883c.c` + `msm_drm`)** — **SEDANG BERJALAN**.
- **Hardware Terverifikasi di Mainline 6.12**:
  - **Booting**: Boot stabil ke RAM via `fastboot boot` dan partisi fisik `/dev/sde26` (`pmOS_root`). Uptime bersih tanpa watchdog bite atau kernel panic.
  - **Storage**: Micron UFS 2.2 (`/dev/sda` s/d `/dev/sdf`) terdeteksi penuh via `sc7280-qmp-ufs-phy` dengan timing 1.000 ms SerDes downstream.
  - **Power & Input Buttons**:
    - Power Key: `/dev/input/event0` (`pm8941_pwrkey`, IRQ 22 Edge)
    - Volume Down: `/dev/input/event1` (`pm8941_resin`, IRQ 23 Edge)
    - Volume Up: `/dev/input/event2` (`gpio-keys` pada PMR735A GPIO 1, IRQ 102 Edge)
  - **Touchscreen (10-point Multi-touch)**:
    - `/dev/input/event3` (`ILITEK_TDDI` pada SPI0 CS1, IRQ 103 `msmgpio 22 Edge ilitek`).
    - Teruji riil: 286 event koordinat multitouch (`ABS_MT_POSITION_X`/`Y`), 884 interupsi fisik, load average CPU 0.00 (tanpa hardirq storm).
  - **Jaringan & Shell Remote**: USB Gadget CDC-Ethernet (`172.16.42.1`), Telnet port 23 (initramfs live shell) & SSH port 22 (rootfs fisik).

---

## 2. Aturan Operasional & Keamanan Kritis (JANGAN DILANGGAR)

1. **JANGAN PERNAH REBOOT DENGAN `sudo reboot bootloader` DARI USERSPACE**:
   - Menjalankan reboot bootloader dari Linux userspace memicu flag ABL boot reason yang membuat ABL melakukan fallback ke kernel downstream / slot berlawanan atau loop.
   - **Prosedur Reboot Aman**: Reboot ke bootloader WAJIB dilakukan melalui kombinasi tombol fisik: **Tahan Power + Volume Down** secara bersamaan hingga masuk layar hijau Fastboot.
2. **VERIFIKASI `uname -r` SECARA EMPIRIS SETIAP KALI BOOT**:
   - Pastikan selalu memeriksa `uname -a` atau file banner segera setelah perangkat terhubung untuk memastikan kernel yang berjalan adalah Mainline 6.12 (`Linux (none) 6.12.16 #31-postmarketOS`), bukan fallback ke downstream 5.4.
3. **REGISTER WATCHDOG QUALCOMM WRITE-ONLY**:
   - Dilarang menambahkan instruksi `readl()` pada register `WDT_BARK_TIME` (0x10) atau `WDT_BITE_TIME` (0x14) di `drivers/watchdog/qcom-wdt.c`. Register ini write-only pada hardware KPSS; pembacaannya memicu *Synchronous External Abort (SEA)* dan instant reboot.
4. **ZONA DIREKTORI KERJA**:
   - Pekerjaan harus selalu berada dalam lingkup `/home/princeofgiri/nura-fogos`. Jangan menulis file di luar zona kerja ini tanpa konfirmasi.

---

## 3. Breakthrough & Penemuan Teknis Kunci (Fase 0 – Fase 4)

### A. Pelanggaran Keamanan TrustZone (XPU) pada Reserved GPIOs
- **Masalah**: Kernel r25 s/d r29 mengalami instant reboot / crash di detik 0.00 saat inisialisasi pinctrl.
- **Penyebab**: Pada Qualcomm SM6375 / Blair, GPIO **13, 14, 15, 16, 45, 46, 56, 57** dimiliki secara eksklusif oleh Qualcomm TrustZone (Secure World / XPU). Upaya membaca/menulis arah pin atau status interupsi pada pin-pin ini dari kernel Linux non-secure memicu **Asynchronous External Abort / SError interrupt** yang langsung mengeksekusi watchdog reset di XBL.
- **Solusi Permanen (diterapkan pada r30)**:
  - Di `drivers/pinctrl/qcom/pinctrl-sm6375.c`: Deklarasi eksplisit `sm6375_reserved_gpios[] = { 13, 14, 15, 16, 45, 46, 56, 57, -1 };` yang diteruskan ke `.reserved_gpios` pada struktur `msm_pinctrl_soc_data`.
  - Di `drivers/pinctrl/qcom/pinctrl-msm.c`: Fungsi `msm_gpio_is_reserved(pctrl, gpio)` memfilter pin-pin aman sehingga iterasi pre-masking dan stray interrupt checking mengabaikan pin reserved.
  - Di DTS: Deklarasi `gpio-reserved-ranges = <13 4>, <45 2>, <56 2>;`.

### B. Mode SPI FIFO vs GPI DMA
- Bus SPI0 (`qupv3_se0_spi`) tempat chip touchscreen ILITEK terhubung sebelumnya gagal probe dengan error `-517` (deferred probe) karena menunggu kontroler GPI DMA.
- Mengeliminasi properti `dmas` dan `dma-names` pada `&spi0` memaksa driver `spi-geni-qcom` berjalan dalam mode native FIFO (`GENI_SE_FIFO`). Mode ini sangat efisien, stabil, dan independen dari DMA driver.

### C. SPMI Arbiter & Tombol Fisik Bebas MPM
- SPMI Arbiter v5 (`1c40000.spmi`) dialihkan interupsinya secara langsung ke native GIC SPI 183:
  ```dts
  &spmi_bus {
      interrupts-extended = <&intc GIC_SPI 183 IRQ_TYPE_LEVEL_HIGH>;
  };
  ```
- Ini membebaskan PMIC PM6125 dan PMR735A dari dependensi Qualcomm MPM (Modem Power Manager) `DOMAIN_BUS_WAKEUP`, memungkinkan tombol Power (`pm8941_pwrkey`) dan Volume Down (`pm8941_resin`) probe seketika tanpa deferred probe.
- Patch `0005-pinctrl-qcom-optional-wakeup-parent.patch` membuat dependensi MPM pada TLMM bersifat opsional (`num_parents = 0`), menstabilkan interupsi GPIO tanpa hardirq storm.

---

## 4. Struktur Repo & Komponen Mainline 6.12

- **Direktori Utama**: `/home/princeofgiri/nura-fogos/`
- **Paket Kernel Mainline**: `linux-motorola-fogos/`
  - `APKBUILD`: versi 6.12.16, pkgrel saat ini `42` (target Fase 5).
  - `sm6375-motorola-fogos.dts`: Device tree bersih mainline untuk Moto G34 5G.
  - `config-motorola-fogos.aarch64`: Defconfig arm64 mainline 6.12 LTS.
  - `panel-mot-txd-ili9883c.c`: Driver DRM KMS panel MIPI-DSI untuk panel TXD ILI9883C (720x1600).
  - `0002-drm-panel-add-txd-ili9883c-dsi-panel.patch`: Integrasi Kconfig dan Makefile panel DRM.
  - `0003-input-touchscreen-add-ilitek-v3-mmi.patch`: Integrasi driver touchscreen ILITEK v3 MMI.
  - `0005-pinctrl-qcom-optional-wakeup-parent.patch`: Penanganan optional wakeup-parent TLMM & filter reserved GPIOs.
  - `ilitek_v3_mmi/`: Source driver touchscreen ILITEK v3 MMI vendor Motorola yang di-backport ke 6.12.
- **Citra Siap Boot**: `flashable-image/`
  - `mainline-phase4-r30.img`: Boot image terverifikasi stabil dengan full touch & button support (37 MB).
  - `mainline-phase5-r42.img`: Boot image Fase 5 terkini (Native DRM/KMS MIPI-DSI Display + Refgen + DPU v6.9).
- **Skrip Pembantu Pengujian**: `scratch/`
  - `fastboot_watcher_r42.sh`: Pemantau otomatis transisi fastboot -> booting r42 -> telnet/ssh port scan.
  - `fastboot_watcher_r30.sh`: Pemantau otomatis transisi fastboot -> booting r30 -> telnet/ssh port scan.
  - `telnet_probe_phase5.py`: Probe otomatis status DRM KMS / DSI display via port 23.
  - `telnet_probe.py`: Probe otomatis status kernel via port 23 (menampilkan uname & input devices).
  - `test_touch_events.py`: Penguji event input touchscreen `/dev/input/event3`.

---

## 5. Roadmap Eksekusi Mainline

| Fase | Deskripsi | Status | Catatan Verifikasi |
|---|---|---|---|
| **Fase 0** | Clean Source Tree & Clang Toolchain | **SELESAI** | Linux 6.12.16 LTS + Clang 23 |
| **Fase 1** | RAM-Only Live Shell via SimpleDRM | **SELESAI** | Konsol teks tty0 tampil di layar via simpledrm |
| **Fase 2** | Micron UFS 2.2 Storage Bring-Up | **SELESAI** | Semua LUN SCSI sda-sdf & partisi sde26 terdeteksi |
| **Fase 3** | Transisi ke Rootfs Fisik (/dev/sde26) | **SELESAI** | OpenRC default runlevel + TinyDM + KDE Plasma Mobile |
| **Fase 4** | Input Buttons & ILITEK Multitouch | **SELESAI** | Power, VolDown, VolUp, & 10-point touch teruji riil |
| **Fase 5** | Native Display DSI / DRM KMS (`msm_drm`) | **IN PROGRESS** | Transisi dari simpledrm ke `panel-mot-txd-ili9883c.c` + Freedreno |
| **Fase 6** | Modem QRTR & Wi-Fi ath10k | RENCANA | Subsystem Hexagon MPSS via QRTR native |

---

## 6. Detail Eksekusi Fase 5 (Native Display DSI / KMS)

### Target Teknis
1. Menggantikan `simple-framebuffer` (`framebuffer@85200000`) dengan driver DRM KMS native Qualcomm (`msm_drm`).
2. Mengaktifkan node MDSS (`&mdss`), DSI controller (`&mdss_dsi0`), dan DSI PHY (`&mdss_dsi0_phy`).
3. Menghubungkan panel DSI `panel@0` dengan `compatible = "mot,txd-ili9883c"` di bawah `&mdss_dsi0`.
4. Mengonfigurasi regulator daya panel:
   - `vddio`: TLMM GPIO 11 (1.8V)
   - `avdd`: TLMM GPIO 84 (6.0V)
   - `avee`: TLMM GPIO 85 (6.0V / -6.0V)
5. Mengonfigurasi pin kontrol:
   - Reset GPIO: `&pmr735a_gpios 2 GPIO_ACTIVE_LOW`
   - TE GPIO: `&tlmm 23 0`
6. Backlight: Pengaturan DCS backlight via MIPI DSI command 0x51 (`MIPI_DCS_SET_DISPLAY_BRIGHTNESS`).
7. Memastikan output DRM KMS terdaftar di `/dev/dri/card0` sebagai `card0-DSI-1` dan mendukung akselerasi rendering hardware.

---

## 7. Arsip: Catatan Porting Kernel Downstream 5.4.302 (Referensi Historis)

*(Disimpan sebagai referensi nilai register dan konfigurasi peripheral vendor)*

- **Kernel Downstream**: `5.4.302-r10` (`#11-postmarketOS`) pernah berjalan stabil di slot `_b`.
- **Wi-Fi WCN3990**: Pada downstream 5.4, `wlan0` membutuhkan stack vendor daemon Android (`vndservicemanager`, `pm-service`, `pm-proxy`, `cnss-daemon`) via chroot Bionic libc dari partisi `super` (`/dev/sde25`) dan mount binderfs di `/dev/binderfs`.
- **Audio Downstream**: Sound card `holi-9370_fs1815-snd-card` terdaftar di ADSP dengan firmware ACDB.
- **Modem Downstream**: Subsystem Hexagon MPSS dimuat via `rmtfs -r -P` (membutuhkan `CONFIG_QCOM_RMTFS_MEM`).
