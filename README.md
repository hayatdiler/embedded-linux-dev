# Mini Embedded Linux Development with ChatGPT

**Marmara University — Embedded Systems Course**  
**Student:** Hayat Diler — 170423011  
**Instructor:** Dr. Sebahattin Babur  
**Term:** 2025 – 2026

---

## About

This project covers the development of a working Embedded Linux system using a ChatGPT-assisted engineering workflow. ChatGPT was used not only for code generation, but also for concept explanation, debugging, and technical decision-making throughout the process.

---

## Development Environment

| Component | Details |
|---|---|
| OS | Ubuntu 24.04.1 LTS |
| Kernel | Linux 6.17.0-29-generic |
| Architecture | x86_64 (host) → ARM (target) |
| Virtualization | VirtualBox — Ubuntu 24.04 VM (8 GB RAM, 40 GB Disk, 4 vCPU) |
| Target Board | ARM VersatilePB (QEMU) |

---

## Project Stages

### Stage 1 — Cross Compilation: MiniShell ARM
ARM mimarisine yönelik çalışan bir C uygulaması geliştirilmiştir. `help`, `about`, `greet`, `credits` gibi özel komutlar içeren bir MiniShell örneğidir.

```bash
arm-linux-gnueabihf-gcc src/minishell.c -o build/minishell_arm
qemu-arm -L /usr/arm-linux-gnueabihf/ build/minishell_arm
```

### Stage 2 — BusyBox Tabanlı RootFS Oluşturma
BusyBox 1.36.1 ile minimal bir RootFS hazırlanmıştır. Statik binary olarak derlenmiş, `tc` modülü kernel header uyumsuzluğu nedeniyle devre dışı bırakılmıştır.

```bash
make menuconfig   # Build static binary seçeneği aktif edildi
make -j$(nproc)
make install CONFIG_PREFIX=../../rootfs
```

### Stage 3 — QEMU Boot Sistemi
ARM Linux kernel, Device Tree Blob ve RootFS bir araya getirilerek QEMU üzerinde başarıyla boot edilmiştir.

```bash
qemu-system-arm \
  -M versatilepb \
  -kernel zImage \
  -dtb versatile-pb.dtb \
  -initrd rootfs.cpio.gz \
  -append "console=ttyAMA0 rdinit=/init" \
  -nographic
```

### Stage 4 — IPC Sistemi Geliştirme
`fork()` + `pipe()` ön çalışması yapıldıktan sonra System V Message Queue ile parent-child haberleşme uygulaması geliştirilmiştir.

```bash
arm-linux-gnueabi-gcc -static ipc_msgqueue.c -o ipc_msgqueue
```

### Stage 5 — Device Tree Düzenleme
Mevcut `versatile-pb.dtb` üzerine sahte bir sıcaklık sensörü node'u eklenmiş ve `/proc/device-tree` üzerinden doğrulanmıştır.

```bash
dtc -I dtb -O dts -o versatile-pb-with-sensor.dts versatile-pb.dtb
# DTS düzenlendi
dtc -I dts -O dtb -o fake_sensor.dtb versatile-pb-with-sensor.dts
```

### Stage 6 — Linux Character Driver Analizi
`file_operations` yapısı, `open/read/write/release` fonksiyonları ve kernel module yaşam döngüsü incelenmiştir.

```bash
make
sudo insmod simple_char_driver.ko
sudo mknod /dev/simple_char_driver c 239 0
echo "Merhaba driver" > /dev/simple_char_driver
cat /dev/simple_char_driver
sudo rmmod simple_char_driver
```

---

## Folder Structure

```
170423011_hayatdiler/
├── report.pdf          # Technical report
├── prompts.txt         # All prompts used
├── screenshots/        # Screenshots
├── source_code/
│   ├── minishell/      # Aşama 1 - MiniShell C kodu
│   ├── ipc_msgqueue/   # Aşama 4 - IPC uygulaması
│   └── driver/         # Aşama 6 - Character driver
├── rootfs/             # BusyBox tabanlı RootFS
├── dts/                # Device Tree dosyaları
├── qemu/               # QEMU boot scripti ve kernel
└── README.md
```

---

## Technologies Used

| Araç | Versiyon | Kullanım |
|---|---|---|
| BusyBox | 1.36.1 | Minimal RootFS |
| QEMU | qemu-system-arm | ARM sistem emülasyonu |
| GCC (ARM) | arm-linux-gnueabihf-gcc | Cross compiler |
| DTC | device-tree-compiler | DTS/DTB derleme |
| Linux Kernel | 6.6.30 | ARM zImage |

---

## Key Errors & Solutions

| Hata | Çözüm |
|---|---|
| `Kernel panic - No working init found` | `chmod +x rootfs/init` + initramfs yeniden paketlendi |
| `/bin/sh: can't access tty` | `exec setsid /bin/sh </dev/console >/dev/console 2>&1` |
| `TCA_CBQ_MAX undeclared` | BusyBox menuconfig'den `tc` modülü kapatıldı |
| `/bin/ipc_msgqueue: not found` | `-static` flag ile yeniden derlendi |
| `FDT_ERR_NOTFOUND` | Sıfırdan DTS yerine mevcut `versatile-pb.dtb` kullanıldı |
