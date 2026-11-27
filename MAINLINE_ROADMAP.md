# Roadmap Mainline Linux 6.12 LTS — Motorola Moto G34 5G (fogos / SM6375)

Dokumen ini adalah acuan bersih (clean slate) implementasi porting kernel Mainline Linux 6.12 LTS untuk Motorola Moto G34 5G (`fogos`, SoC Qualcomm Snapdragon 695 / SM6375).

---

## 1. Prinsip & Anti-Patterns (Aturan yang Tidak Boleh Dilanggar)

Berdasarkan hasil investigasi teknis dan verifikasi hardware:

1. **Watchdog Driver (`drivers/watchdog/qcom-wdt.c`) 100% Vanilla**:
   - DILARANG menambahkan instruksi `readl()` pada register `WDT_BARK_TIME` (0x10) atau `WDT_BITE_TIME` (0x14). Register ini adalah WRITE-ONLY pada hardware Qualcomm KPSS. Pembacaan register ini memicu *Synchronous External Abort (SEA)* dan instant bootloop.
   - DILARANG mengaktifkan `UNMASKED_INT_EN` (`BIT(1)`) tanpa interrupt handler di Device Tree, karena memicu crash TrustZone / XBL.
   - Konfigurasi watchdog dilakukan murni lewat Device Tree (`interrupts = <GIC_SPI 0 IRQ_TYPE_EDGE_RISING>;` sesuai referensi `rhodep`), dengan keepalive userspace standar `/dev/watchdog`.

2. **UFS PHY Timing & Configuration (Micron UFS 2.2)**:
   - Nilai timeout upstream `PHY_INIT_COMPLETE_TIMEOUT` (10 ms) terlalu singkat untuk SerDes SM6375. Wajib diatur ke `1000000` us (1.000 ms / 1 detik) sesuai driver downstream Motorola.
   - Konfigurasi PHY wajib 1-lane (`.lanes = 1`) dan `.no_pcs_sw_reset = true`.
   - Node DTS wajib menyertakan `reset-gpios` dan mode transfer dibatasi ke HS-G3.

3. **Strategi Pengujian Bertingkat (Bisection)**:
   - Setiap perubahan kernel baru WAJIB diuji pertama kali menggunakan **RAM-Only Live BusyBox Initramfs** via `fastboot boot`.
   - Jangan pernah menguji kernel baru langsung ke partisi fisik `/dev/sde26` sebelum RAM boot terbukti 100% stabil.

4. **Subsistem Tampilan Awal**:
   - Gunakan driver `simpledrm` + `fbcon` (framebuffer bootloader ABL) sebelum beralih ke native MIPI-DSI panel driver.

---

## 2. Enam Fase Eksekusi

### Fase 0: Persiapan Clean Source Tree & Toolchain [SELESAI / COMPLETED]
- **Kernel**: Linux 6.12.16 LTS vanilla.
- **Device Tree**: `sm6375-motorola-fogos.dts` bersih berbasis referensi `rhodep`.
- **Defconfig**: Minimalis arm64 dengan SimpleDRM, devtmpfs, USB gadget, dan PMOS requirements.
- **Status**: Terkompilasi bersih via Clang 23.1.4 (Kernel r9).

### Fase 1: Minimal RAM-Only Live Shell (Milestone Pertama) [SELESAI / COMPLETED]
- **Initramfs**: Standalone CPIO BusyBox mandiri di RAM.
- **Konsol**: Teks muncul di layar kaca via SimpleDRM (`/dev/tty0`).
- **Kriteria**: Layar menampilkan teks, konsol Linux stabil, tidak ada watchdog reboot.
- **Hasil Verifikasi Hardware**: **SUKSES 100%**. Logo Motorola berganti menjadi konsol teks Linux, ponsel menyala stabil tanpa reboot.

### Fase 2: Bring-Up Storage Micron UFS 2.2 [SELESAI / COMPLETED]
- **Komponen**: Subsistem Qualcomm SMD RPM (`CONFIG_QCOM_SMD_RPM=y`, `CONFIG_REGULATOR_QCOM_SMD_RPM=y`) & driver PHY USB Femto V2.
- **Konektivitas**: USB Gadget network (`172.16.42.1`) aktif 100%, akses shell remote via Telnet port 23.
- **Kriteria**: Node `/dev/sde` dan `/dev/sde1` s/d `/dev/sde26` muncul otomatis di `lsblk`.
- **Hasil Verifikasi Hardware**: **SUKSES BESAR 100%**. Seluruh LUN SCSI Micron UFS 2.2 (`/dev/sda` s/d `/dev/sdf`) terdeteksi, partisi fisik `/dev/sde26` (`pmOS_root`) berhasil di-mount secara `ext4` tanpa kendala.

### Fase 3: Transisi ke Rootfs Fisik (/dev/sde26) [SELESAI / COMPLETED]
- **Initramfs**: Initramfs resmi Nura OS / postmarketOS (`initramfs-postmarketos`).
- **Kriteria**: Mount rootfs sukses, OpenRC PID 1 aktif, login user `symbiot` via SSH port 22.
- **Hasil Verifikasi Hardware**: **SUKSES BESAR 100%**. Partisi fisik `/dev/sde26` dimount ke root (`/`), OpenRC runlevel default aktif, TinyDM menjalankan sesi KDE Plasma Mobile Wayland (`kwin_wayland`), login SSH `symbiot@172.16.42.1` aktif.

### Fase 4: Input, Tombol Fisik, Touchscreen, & Power Management [SELESAI 100% / COMPLETED]
- **Subsistem Tombol & SPMI Hardware**: **[SELESAI 100% / VERIFIED]**
  - SPMI Arbiter v5 (`1c40000.spmi`) berhasil terhubung langsung ke native GIC SPI 183 (`&spmi_bus { interrupts-extended = <&intc GIC_SPI 183 IRQ_TYPE_LEVEL_HIGH>; };`), membebaskan PMIC dari ketergantungan MPM.
  - Seluruh tombol fisik hardware terdaftar dan aktif di `/dev/input/`:
    - `KEY_POWER`: `/dev/input/event0` (`pm8941_pwrkey`, IRQ 22 Edge)
    - `KEY_VOLUMEDOWN`: `/dev/input/event1` (`pm8941_resin`, IRQ 23 Edge)
    - `KEY_VOLUMEUP`: `/dev/input/event2` (`gpio-keys` pada PMR735A GPIO 1, IRQ 102 Edge)
  - Interupsi aman (Edge triggered), 0% CPU load, bebas dari hardirq storm maupun watchdog bite.
- **Touchscreen (ILITEK TDDI ILI9883 pada SPI Bus)**: **[SELESAI 100% / VERIFIED]**
  - Mengambil referensi presisi dari downstream kernel 5.4 (`scratch/downstream-dts/qcom/fogos-touchscreen.dtsi`):
    - Bus SPI: `&spi0` (`qupv3_se0_spi`), Chip Select 1 (`reg = <1>`), max frequency 8 MHz.
    - Mode Operasi: Native Qualcomm GENI FIFO mode (`/delete-property/ dmas; /delete-property/ dma-names;`) mengeliminasi dependensi DMA dan deferred probe `-517`.
    - Pengontrol TLMM: Patch `0005-pinctrl-qcom-optional-wakeup-parent.patch` mengeliminasi dependensi MPM secara anggun tanpa deferred probe.
    - Proteksi Keamanan TrustZone (XPU): Array `sm6375_reserved_gpios[] = { 13, 14, 15, 16, 45, 46, 56, 57, -1 };` dideklarasikan langsung pada `pinctrl-sm6375.c` dan dipetakan di DTS `gpio-reserved-ranges = <13 4>, <45 2>, <56 2>;`. Ini mengeliminasi 100% pelanggaran keamanan XPU / SError crash.
    - Pin pinctrl: TLMM GPIO 22 (IRQ, pull-up 8mA) & TLMM GPIO 21 (RST, 8mA).
    - Power rail: PM6125 L9 (1.8V) always-on/boot-on.
  - Porting driver vendor `ilitek_v3_mmi` ke kernel modern 6.12 LTS (adaptasi SPI controller, sysfs class, wakeup standard, dan bundling firmware `ILITEK_FW`).
  - Input device multi-touch aktif di `/dev/input/event3` (`ILITEK_TDDI`, IRQ 103 `msmgpio 22 Edge ilitek`).
- **Hasil Verifikasi Hardware Riil**:
  - `Linux (none) 6.12.16 #31-postmarketOS SMP PREEMPT` aktif dan stabil di RAM.
  - Seluruh tombol fisik (`event0`, `event1`, `event2`) dan touchscreen (`event3`) terdaftar dan beroperasi normal dengan CPU load 0%.

### Fase 5: Native Display DSI / DRM KMS Bring-Up & GPU (Freedreno / Mesa Turnip) [SEDANG BERJALAN]
- **Display Controller (KMS)**: Qualcomm DPU / MDSS v6.9 (`drivers/gpu/drm/msm/disp/dpu1/catalog/dpu_6_9_sm6375.h`) pada address `@5e00000` & `@5e01000`.
- **Clock Controller**: Qualcomm Display Clock Controller SM6375 (`CONFIG_SM_DISPCC_6375=y`) pada `@5f00000` dengan parent XO & DSI0 PHY PLL.
- **DSI PHY Controller**: 7nm DSI PHY (`CONFIG_DRM_MSM_DSI_7NM_PHY=y`) pada `@5e94400` (`qcom,sm6375-dsi-phy-7nm`).
- **DSI Controller**: Qualcomm DSI v2.4 (`CONFIG_DRM_MSM_DSI=y`) pada `@5e94000`.
- **Panel Driver**: `panel-mot-txd-ili9883c.c` (`CONFIG_DRM_PANEL_MOT_TXD_ILI9883C=y`):
  - Resolusi native: 720x1600 @ 120Hz (preferred) & 60Hz.
  - Power rails: `vddio` (TLMM GPIO 11, 1.8V), `avdd` (TLMM GPIO 84, 6.0V), `avee` (TLMM GPIO 85, 6.0V).
  - Reset control: PMR735A GPIO 2 (`reset-gpios = <&pmr735a_gpios 2 GPIO_ACTIVE_HIGH>;`).
  - Backlight: Native DCS backlight control via MIPI DCS 0x51 (`MIPI_DCS_SET_DISPLAY_BRIGHTNESS`), default level 1024.
- **KMS Output**: Transisi otomatis dari `simpledrm` ke native DRM KMS `/dev/dri/card0` (`card0-DSI-1`).
- **Akselerasi GPU**: Mesa Turnip native DRM `/dev/dri/renderD128` (Adreno 619).
- **Kriteria**: Layar menampilkan KMS native 120Hz/60Hz, backlight sysfs aktif, konsol Linux `/dev/tty0` berjalan di atas native DRM framebuffer, sesi Wayland terakselerasi hardware.

### Fase 6: Konektivitas Seluler (Modem QRTR) & Wi-Fi (ath10k)
- **Modem**: Subsystem Hexagon MPSS via native QRTR & ModemManager.
- **Wi-Fi**: Upstream `ath10k_snoc` / WCN3990.
- **Kriteria**: Registrasi tower Telkomsel sukses, scan Wi-Fi native tanpa Bionic vendor daemon.
