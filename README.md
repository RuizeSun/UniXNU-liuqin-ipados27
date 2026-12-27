# UniXNU-liuqin (Xiaomi Pad 6 Pro / 小米平板 6 Pro)

[English](#english) | [简体中文](#简体中文) | [新手从零开始教程 / Step-by-Step Guide (`GUIDE.md`)](GUIDE.md)

---

## English

**UniXNU Format 2** device repository for **Xiaomi Pad 6 Pro** (`liuqin`, Qualcomm SM8475 / Snapdragon 8+ Gen 1, **8GB + 256GB** default SKU, adaptable to **12GB** RAM and **128GB / 512GB** storage) running **standalone iPadOS 27.0.1 (`24A446`, `arm64e`, `xnu-12377.121.6`)**.

For a full step-by-step installation guide (including hard rules for AI assistants), see [GUIDE.md](GUIDE.md). For full hardware inputs and technical records, see [porting.toml](porting.toml) and [reports/build73-daily-driver.md](reports/build73-daily-driver.md).

### Hardware Status (`ipados-27.0.1-24A446`)

| Subsystem | Status | Notes |
| --- | --- | --- |
| **UEFI & Standalone Boot** | Verified | `uefi-sheng` (`WaipioPkg`) + `SimpleFbDxe`, Android v4 `boot.img` (161 MiB, fits 192 MiB `boot_a`), boots on HyperOS without vendor DXE blobs |
| **CPU & Deep Sleep** | Verified | 8-core SMP, `armcpu-edge=1` + `armcpu-self-ipi=1` + `platform-sleep=1` enabled by default; kernel also supports opt-in Phase 3A–3D power-saving boot-args (`armcpu-psci-idle=1`, `disp-standby=3`, `gpu-ifpc=1`, `wifi-aspm=1`; keep total `boot-args < 1020` bytes), verified on hardware for **2h45m uninterrupted deep sleep with 0 false wakeups (standby drain reduced from `8.58%/h` to `~4.7%/h`)** |
| **Storage (UFS 3.1) & Files** | Verified | `ShengUfs` LUN 0, verified OS/SystemOS/App Cryptex + persistent APFS Data (`data-persist=2`; default 256 GB SKU `last_lba = 61731834`); **Files.app & DocumentPicker crash fixed (#4)** |
| **Display & Backlight** | Verified | 1800×2880 flicker-free GPU presentation (`dpu-scanout=0`, `fb-gpu=1`) + KTZ8866 brightness slider & automatic wake backlight restore across repeated lock/wake cycles (#1) |
| **GPU (Adreno 730)** | Verified | GMU 730.1 + ZAP + Turnip/Metal + 13-level GPU DCVS (`gpu-dcvs=1`) + `gpu-ifpc=1` + `gpu-prime=0` (fixes `backboardd` Jetsam/respring, #5) + **`ir3-debug=noaliastex` fixing screen mosaic/artifacts** |
| **Touch, Stylus & Buttons** | Verified | Novatek NT36532 dual-cascade multi-touch (`touch-fw=1` Tianma / `touch-fw=0` CSOT) + post-wake TDDI reload + **touch-first composite HID descriptor eliminating intermittent touch freeze (#14)** + PMIC power/volume buttons & screenshot; **WGP / Lenovo Xiaoxin stylus verified** (positioning/rotation, pressure, tilt, hover preview, palm rejection, dual side buttons; Xiaomi 2nd Gen pen testing open in #11) |
| **Wi-Fi (QCA6490 / WCN6855)** | Verified | PCIe0 + MHI + `ath11k`, **WMM/A-MPDU 64-frame RX BA + REO hash (~50.9 Mbps)**, Control Center toggle fixed (#6), **screen-off 30s STA Keepalive + HW Data Filter (`0x3`) + ARP Offload + PCIe ASPM L1** (0 disconnects across deep sleep) |
| **Bluetooth (QCA6490)** | Verified | QCA6490 UART20 (`QcaBluetooth`), BLE & Classic pairing and audio playback verified (auto audio-route switch on connect is WIP, #13) |
| **Audio & Media Playback** | Verified | 4×CS35L41 quad speakers + WCD938x mic (`audio=5`) + `ShengAudio.driver` HAL + **`LiuqinAudioSession.dylib`** (clamps WebKit `preferredIOBufferDuration <= 1024/48000s` on 19.2 MHz timer); **Photos App, Voice Memos & Safari web video+audio verified smooth** |
| **Thermal, Battery & USB** | Verified | SM8475 TSENS thermal pressure + ADSP PMIC GLINK battery telemetry + DWC3 USB OTG (`usbmux` / `pymobiledevice3` live sideload & syslog) |
| **Known Limitations (WIP)** | In Progress | OpenGL ES (`CAEAGLLayer`) apps (e.g. VLC, Bilibili mobile) black video (#3); high-load UI smoothness / 8GB tuning (#12); Bluetooth auto audio-route switch (#13); fast charging above ~8W (#7); cameras (#8); 4:3 viewport in some 3rd-party apps (#10); no VPU2 HW video decode or ADSP gyro yet (use AssistiveTouch Rotate) |

### Panel Vendor Note (`touch-fw`)

Xiaomi Pad 6 Pro ships with two NT36532 dual-chip cascade LCD panels:
- **Tianma (`pid=0x5974`)**: `touch-fw=1` (default in `board.toml`)
- **CSOT (`pid=0x5973`)**: `touch-fw=0`

Using the wrong vendor firmware causes left/right half-screen touch inversion; switch `touch-fw=0` or `touch-fw=1` in `board.toml` to match your panel.

### RAM / Storage SKU Adaptation & Troubleshooting (12GB / 128GB / 512GB)

- **12GB + 256GB units**: You can boot this repo's default **8GB + 256GB `boot.img`** directly in RAM first (it will simply use the 8GB memory map initially) to confirm your device boots cleanly. To enable the full **12GB** memory map, run `git revert 88c8612` so all three coupled files (`board.toml`, `dts/liuqin.dts`, and `MemoryMapLib.c`) revert together — **do not manually edit only one of them**, or XNU will reboot right after the DarwinBoot green bar. If `board.toml` reports a merge conflict during revert, simply change `owned_memory_size` from `"0x100000000"` back to `"0x180000000"` and keep all other newer lines unchanged.
- **128GB / 512GB storage**: Dynamically look up `/dev/block/by-name/userdata` (see [GUIDE.md](GUIDE.md)) and adjust `[userdata]` (`last_lba`) and `data_gib` in `board.toml` to match your partition geometry. Keep `kernel_args` under the 1020-byte UEFI limit and keep `ir3-debug=noaliastex` and `gpu-prime=0`.
- **Merging split `userdata` artifacts (`aa` + `ab`)**: Download both `liuqin-userdata-aa` and `liuqin-userdata-ab` (artifacts expire in 3 days) and unzip both into the **same empty folder**. Verify all `chunk-*` files against `SHA256SUMS.txt`, then concatenate **only `chunk-*` in numerical order** (do **not** include `userdata-root.json` or `SHA256SUMS.txt`):
  - Windows CMD: check `dir /b chunk-*`, then run `copy /b chunk-00+chunk-01+... userdata.img` (include all chunks in order; do not run `copy /b` directly in PowerShell)
  - macOS / Linux: `cat chunk-* > userdata.img`
  - Confirm `userdata.img` byte size equals the sum of all `chunk-*` sizes, then flash using the latest **64-bit** Android Platform-Tools: `fastboot flash userdata userdata.img`.

### Building & Safe Testing

1. **Always test non-destructively in RAM first** (does not overwrite `boot_a`; if a test build drops into Recovery, do **not** tap Wipe Data — hold Power + VolDown to return to Fastboot):
   ```bash
   fastboot --set-active=a
   fastboot boot boot.img
   ```
2. **Persistent APFS Data (`data-persist=2`)**: Default CI builds already include a pre-initialized 200 GiB Data seed bound to `CONFIG_XNU_OWNER_DATA_VOLUME_UUID`, so **fresh installs do NOT need `data-reset=1`**. Only build a one-time RAM-only `data-reset=1` image if you explicitly want to wipe and re-initialize an existing Data volume (never flash it to `boot_a`). Keep `boot.img` and `userdata` from the same commit on first install.
3. **Do not boot stock HyperOS after flashing iPadOS `userdata`**: Until `boot_a` is flashed with iPadOS `boot.img`, **any crash reboot, manual reboot, or dead-battery auto-boot will boot HyperOS from `boot_a`**, overwriting the `userdata` header (`SHNGROOT`) and corrupting the iPadOS Data volume. Always hold VolDown on every reboot to catch Fastboot, or RAM-boot a recovery image (e.g. OrangeFox) for temporary charging/diagnostics.
4. **Standalone installation (recommended once Step 1 passes)**: Record your exact HyperOS version, back up stock `boot_a` and verify its SHA-256, then flash `fastboot flash boot_a boot.img` so normal reboots never fall back into HyperOS.

### Developer Debugging Options (Opt-in)

- **Apple DeveloperDiskImage & Remote Control**: Mounting the official `DeveloperDiskImage` (`pymobiledevice3 mounter auto-mount`), remote screenshots (`dvt screenshot`), app launch (`dvt launch`), and native HID touch input (`core-device hid tap`) work out of the box, with a stable Wi-Fi MAC / UDID across reboots (no repeated "Trust This Computer" prompts).
- **Auto-Reboot to Fastboot (`reboot-fastboot=1`, off by default)**: Disabled in `board.toml` so daily-driver builds reboot normally. For unattended local testing, append `reboot-fastboot=1` to `boot-args` (for example in your local test image's `unixnu.toml`): this pre-arms the PMIC SDAM `0x48` bootloader flag so `pymobiledevice3 diagnostics restart` (or a kernel panic) automatically lands back in Fastboot without pressing volume buttons.

---

## 简体中文

**小米平板 6 Pro**（`liuqin`，骁龙 8+ Gen 1 / SM8475，本仓库默认适配 **8GB + 256GB**，可按需适配 **12GB** 内存及 **128GB / 512GB** 存储）的 **UniXNU Format 2** 设备仓库，运行独立 **iPadOS 27.0.1 (`24A446`, `arm64e`, `xnu-12377.121.6`)**。

> 📖 **完整从零开始刷机教程与 AI 助手防翻车规则，请先阅读：[GUIDE.md](GUIDE.md)**。

### 硬件与功能状态（真机实测）

| 子系统 | 状态 | 说明 |
| --- | --- | --- |
| **UEFI 与独立启动** | 已验证 | `uefi-sheng` + Android v4 `boot.img`（161 MiB，可写入 192 MiB `boot_a`），HyperOS 底层直接启动 |
| **CPU 与深度休眠** | 已验证 | 8 核 SMP，默认启用 `platform-sleep=1`；内核同时支持按需追加 Phase 3A–3D 省电参数（`armcpu-psci-idle=1`、`disp-standby=3`、`gpu-ifpc=1`、`wifi-aspm=1`，注意 `boot-args` 总长 `< 1020` 字节），**实测连续深睡 2h45m 零误唤醒，待机掉电从 `8.58%/h` 降至 `~4.7%/h`** |
| **UFS 3.1 存储与文件** | 已验证 | `ShengUfs` + APFS 持久化数据卷（`data-persist=2`，默认配置为 256 GB 分区 `last_lba = 61731834`）；**「文件」App 及 DocumentPicker 闪退已修复（#4）** |
| **屏幕与背光** | 已验证 | 1800×2880 GPU 合成显示 + KTZ8866 亮度调节（多次锁屏唤醒后调节正常，#1）+ 唤醒自动恢复背光 |
| **GPU（Adreno 730）** | 已验证 | Turnip / Metal + 13 档 GPU DCVS + `gpu-ifpc=1` + `gpu-prime=0`（修复 `backboardd` Jetsam 注销，#5）+ **`ir3-debug=noaliastex` 修复画面花屏/马赛克** |
| **触控、手写笔与按键** | 已验证 | NT36532 双级联触控（天马屏 `touch-fw=1` / 华星屏 `touch-fw=0`）+ 唤醒自动重载 + **触控优先复合 HID 描述符根治偶发触控假死（#14）** + 电源/音量实体键与截屏；**联想小新 / WGP 协议触控笔已验证**（定位/旋转对齐、压感、悬停预览、倾斜、防误触、双侧键映射；小米原装二代笔共测见 #11） |
| **Wi-Fi（WCN6855）** | 已验证 | `ath11k` + **WMM/A-MPDU 64 帧 RX BA + REO 路由修复（~50.9 Mbps）**，控制中心连接异常已修（#6），**息屏 30 秒 STA Keepalive + 硬件杂波过滤（`0x3`）+ ARP 卸载 + PCIe ASPM L1**（深睡唤醒零断连） |
| **蓝牙（QCA6490）** | 已验证 | UART20 `QcaBluetooth`，BLE 与经典蓝牙配对及耳机播放正常（连接后自动切换音频输出待修复，#13） |
| **音频与视频播放** | 已验证 | 四扬声器 + 板载麦克风（`audio=5`）+ `ShengAudio.driver` + **`LiuqinAudioSession.dylib`**（将 WebKit `preferredIOBufferDuration` 钳制在 `<= 1024/48000 s`，解决 19.2 MHz 定时器下 RT 超限卡死）；**照片 App、语音备忘录与 Safari 网页视频（如抖音）均已验证音画同步流畅播放** |
| **温控、电池与 USB** | 已验证 | SM8475 温控 + PMIC 电量读取 + USB OTG（支持 `usbmux` / `pymobiledevice3` 侧载 IPA 与实时抓日志） |
| **已知待修复问题** | 进行中 | VLC / 哔哩哔哩客户端等 OpenGL ES (`CAEAGLLayer`) 视频黑屏（#3）；高负载流畅度与 8GB 优化（#12）；蓝牙耳机连接不自动切音频（#13）；67W 快充握手限流（#7）；前后摄像头（#8）；部分第三方 App 4:3 上下黑条（#10）；暂未实现 VPU2 硬解与陀螺仪（可用辅助触控旋转屏幕） |

### 屏幕厂商说明（`touch-fw`）

小米平板 6 Pro 存在两种屏幕固件：
- **天马屏（Tianma，`pid=0x5974`）**：`touch-fw=1`（当前默认）
- **华星屏（CSOT，`pid=0x5973`）**：`touch-fw=0`

如果左右半屏触控反转，修改 `board.toml` 中的 `touch-fw` 即可。

### 12GB / 其他内存与容量适配及防踩坑

- **12+256 机型**：可以直接先用本仓库默认的 **8+256 版 `boot.img`** 纯内存开机验证（只是先按 8GB 内存表运行），确认能正常进桌面再调内存。如需开启完整 **12GB 内存**，请直接执行 `git revert 88c8612`，让 `board.toml`、`dts/liuqin.dts`、`MemoryMapLib.c` 三件套同步还原为 12GB 内存表——**切勿手动只改其中一两个文件**，否则会在 DarwinBoot 顶部绿条刚出现时直接重启进 Recovery。若 revert 过程中 `board.toml` 提示冲突，只需把 `owned_memory_size` 从 `"0x100000000"` 改回 `"0x180000000"`，其余保留最新内容即可。
- **128GB / 512GB 存储**：通过 `/dev/block/by-name/userdata` 动态查出实际分区几何信息（详见 [GUIDE.md](GUIDE.md)），修改 `board.toml` 中的 `[userdata]`（`last_lba`）和 `data_gib`。注意保持 `kernel_args` 总长 `< 1020` 字节，并保留 `ir3-debug=noaliastex` 与 `gpu-prime=0`。
- **合并 `userdata` 分卷（`aa` + `ab`）**：下载 `liuqin-userdata-aa` 和 `liuqin-userdata-ab`（产物仅保留 3 天），全部解压到**同一个空文件夹**，先用 `SHA256SUMS.txt` 校验所有 `chunk-*`，再**只按数字顺序**二进制合并 `chunk-*`（切勿混入 `userdata-root.json` 或 `SHA256SUMS.txt`）：
  - Windows CMD：先 `dir /b chunk-*` 查看全部分块，再执行 `copy /b chunk-00+chunk-01+... userdata.img`（不要在 PowerShell 中直接跑 `copy /b`）
  - macOS / Linux：`cat chunk-* > userdata.img`
  - 核对 `userdata.img` 总字节数等于全部 `chunk-*` 之和后，用最新版 **64 位** `fastboot` 执行：`fastboot flash userdata userdata.img`

### 安全测试与安装

1. **强烈建议先纯内存启动测试**（不改写 `boot_a` 分区；若测试镜像异常掉进 Recovery，**千万不要点「清除数据」**，长按 `电源键 + 音量下` 回 Fastboot 重试即可）：
   ```bash
   fastboot --set-active=a
   fastboot boot boot.img
   ```
2. **APFS 数据卷（`data-persist=2`）**：本仓库默认 CI 已内置 200 GiB 预初始化 Data 种子并绑定 UUID，**全新安装无需也不应加 `data-reset=1`**；仅在明确要清空重来时才用一次性 `data-reset=1` 镜像纯内存跑一次并立刻删除。首次安装请使用同一 commit 的 `boot.img` 与 `userdata`。
3. **刷入 iPadOS `userdata` 后切勿再启动原厂 HyperOS**：在把 iPadOS `boot.img` 刷入 `boot_a` 之前，`boot_a` 仍是原厂 HyperOS，**任何一次崩溃重启、手动重启或没电插电自动开机都会进安卓并覆盖 `SHNGROOT` 写坏 iPadOS 数据盘**。请每次重启立刻长按音量下拦进 Fastboot；如需临时排障或充电，请纯内存启动第三方 Recovery（如 OrangeFox）。
4. **测试稳定后建议刷入 `boot_a` 实现脱离电脑独立启动**：先记录当前 HyperOS 完整版本号并备份原厂 `boot_a`（留存 SHA-256），再执行 `fastboot flash boot_a boot.img`，彻底避免误重启回原厂安卓；日后如需回退原厂，刷回 `stock_boot_a.img` 并用 MiFlash 选 **「全部删除（clean all）」** 线刷原厂包即可（会清空 iPadOS 全部数据）。

### 开发者调试选项（默认关闭，按需开启）

- **官方开发者镜像与远程调试**：开箱支持通过 `pymobiledevice3` 自动挂载官方 `DeveloperDiskImage`（`mounter auto-mount`），进行远程截屏（`dvt screenshot`）、启动应用（`dvt launch`）和原生点击控制（`core-device hid tap`）；同时已固定 Wi-Fi 网卡 MAC 地址，重启后设备 UDID 不再变化，无需重复点击「信任此电脑」。
- **重启自动进 Fastboot（`reboot-fastboot=1`，默认关闭）**：`board.toml` 中默认**不开启**，不影响日常正常重启。如果你在做自动化调试、希望免按音量键自动回到 Fastboot，可在本地测试镜像的启动参数（如 `unixnu.toml` 的 `boot-args`）中手动追加 `reboot-fastboot=1`——开启后会在开机阶段预写高通 PMIC SDAM `0x48` 引导标记，之后执行 `pymobiledevice3 diagnostics restart`（或内核异常重启）都会自动落回 Fastboot 模式。

## References / 参考链接

- [从零开始刷机教程与 AI 防翻车规则 (`GUIDE.md`)](GUIDE.md)
- [UniXNU Documentation](https://unixnu.com/)
- [Device Porting Record (`porting.toml`)](porting.toml)
- [Build 73 Verification Report](reports/build73-daily-driver.md)
