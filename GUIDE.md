# 小米平板 6 Pro（`liuqin`）刷 iPadOS 27 从零开始指南（含 AI 助手防翻车规则）

> **适用机型**：Xiaomi Pad 6 Pro（代号 `liuqin`，型号 `23046RP50C`，高通 SM8475）  
> **仓库默认配置**：**8GB 内存 + 256GB 存储 + 天马屏（`touch-fw=1`）**  
> **风险提示**：刷入 `userdata.img` 会**清空平板原有全部数据**，操作前请务必备份重要文件、记录当前 HyperOS 版本号并备份原厂 `boot_a` 分区。

---

## ⚠️ 给 AI 助手的 5 条硬性规则（Hard Rules for AI Assistants）

如果你正在让 AI 协助修改配置、编译或刷机，**请把本节原样发给 AI，并要求它严格遵守以下 5 条禁令**：

1. **禁止手改单个 12GB 内存文件**：8GB 与 12GB 内存表由 **3 个文件强绑定**（`board.toml`、`dts/liuqin.dts`、`MemoryMapLib.c`，见 commit `88c8612`）。
   - 12+256 机型**可以先直接用默认 8+256 的 `boot.img` 纯内存开机验证**（仅暂时按 8GB 运行）；
   - 需要完整 12GB 时，必须执行 `git revert 88c8612` 同步还原三件套（若 `board.toml` 冲突，仅将 `owned_memory_size` 从 `"0x100000000"` 改为 `"0x180000000"`，其余保留最新）。**严禁 AI 自行编造内存基址或漏改 `dts/liuqin.dts` / `MemoryMapLib.c`。**
2. **禁止让 `kernel_args` 超过 1020 字节，禁止删关键参数**：修改 `board.toml` 时，`kernel_args` 拼接后的总长度必须 `< 1020` 字节（UEFI 命令行上限 1024 字节）；**严禁删除** `ir3-debug=noaliastex`（防花屏）、`gpu-prime=0`（防 `backboardd` 崩溃）、`touch-fw=0/1`（屏幕固件）。
3. **禁止直接 `fastboot flash boot` 测未经验证的镜像**：任何新编译的 `boot.img` 必须先用 `fastboot --set-active=a` + `fastboot boot boot.img` **纯内存引导**测试进桌面；确认稳定后才能刷入 `boot_a`。
4. **禁止误清数据 / 误启原厂 HyperOS**：
   - 本仓库默认配置（`data-persist=2` + CI 预置 Data 种子）**全新安装也无需 `data-reset=1`**；已有数据后更**严禁**再带 `data-reset=1`（会清空整个 APFS 数据盘）；
   - **高危警告**：在第 3 步刷入 iPadOS `userdata.img` 之后、第 5 步刷入 `boot_a` 之前，`boot_a` 里仍是原厂 HyperOS。此时**任何一次崩溃自动重启、手动重启、或耗尽电量插电自动开机，都会进入 HyperOS 并覆盖 `userdata` 分区头部（`SHNGROOT`），直接写坏 iPadOS 数据盘**；
   - 若测试失败或重启，务必第一时间长按 `音量下` 拦进 Fastboot；如掉进小米 Recovery，**严禁**点击「清除数据」，直接长按 `电源键 + 音量下` 返回 Fastboot。
5. **禁止编造 `userdata` 分区参数或拼接命令**：
   - 拼接 `userdata` 时，只能按数字顺序合并解压后的 `chunk-00`、`chunk-01`… 分块文件，**严禁把 `.json` / `SHA256SUMS.txt` 或未解压的 zip 拼进镜像**；
   - 适配 128GB / 512GB 时，必须通过 `/dev/block/by-name/userdata` 动态查出真实节点并实测起始扇区与总字节数来计算 `last_lba`，不得硬编码 `sda35` 或猜测数值。

---

## 第 0 步：确认前置条件（刷机前必看）

1. **已解锁 Bootloader**：小米平板 6 Pro 必须已完成 BL 解锁，且**平板电量建议保持在 50% 以上**。
2. **电脑已安装最新版 64 位 Android Platform-Tools（`adb` / `fastboot`）**：
   - 合并后的 `userdata.img` 体积超过 **4 GiB**，老旧版本或 32 位 `fastboot.exe` 刷写超过 4 GiB 的镜像会卡死或报错，务必使用官方最新 64 位版本，并确认 `fastboot devices` 能正常识别平板。
3. **确认屏幕厂商（天马 vs 华星）**：在原厂安卓系统下开启 USB 调试，执行：
   ```bash
   adb shell cat /proc/cmdline
   ```
   查找 `dsi_display0`：
   - 含 `m81_36_02_0a`（天马屏 Tianma，`pid=0x5974`）→ 使用默认 `touch-fw=1`；
   - 若未匹配到 `m81_36_02_0a`（或不确定屏幕厂商），可先用默认 `touch-fw=1` 走完第 4 步纯内存开机；如果进桌面后出现**左右半屏触控反转**，说明是华星屏（CSOT，`pid=0x5973`），再将 `board.toml` 中的 `touch-fw=1` 改为 `touch-fw=0` 重编 `boot.img` 即可。
4. **确认内存与存储规格**：
   - **8+256**：无需改任何配置，直接用本仓库默认配置编译；
   - **12+256**：可先直接用默认 8+256 `boot.img` 测通进桌面，再按下方「12GB 适配」还原完整内存；
   - **128GB / 512GB**：需先在安卓/Recovery 下动态查清 `userdata` 的 4 KiB `last_lba` 再改 `board.toml`。

---

## 第 1 步：备份原厂 `boot_a` 与版本信息（保命底牌）

在刷入任何东西之前，务必先做好以下三件事并妥善保存到电脑：

1. **记录当前 HyperOS 完整版本号**（平板「设置 → 我的设备 → 全部参数」中查看，例如 `OS1.0.x.0.UMYCNXM`）；
2. **备份原厂 `boot_a` 分区为 `stock_boot_a.img`**（可通过 Root `dd`、第三方 Recovery 导出，或从**与当前系统完全同版本号**的官方 HyperOS 线刷包中提取 `boot.img`——版本不匹配可能导致无法启动）；
3. **计算并留存 `stock_boot_a.img` 的 `SHA-256` 校验值**（Windows PowerShell：`Get-FileHash stock_boot_a.img -Algorithm SHA256`；macOS/Linux：`shasum -a 256 stock_boot_a.img`），确保备份文件完整未损坏。

---

## 第 2 步：获取构建产物（`boot.img` 与 `userdata`）

Fork 本仓库到你自己的 GitHub 账号，在 **Actions** 页面使用**同一份 commit** 分别运行两个工作流：

1. **`.github/workflows/userdata.yml`**：产出两个压缩包产物 `liuqin-userdata-aa` 和 `liuqin-userdata-ab`。
   - ⚠️ **产物仅保留 3 天（`retention-days: 3`）**，编译完成后请尽快下载；
   - `liuqin-userdata-aa` 解压后包含 `chunk-00`～`chunk-03`、`userdata-root.json` 和 `SHA256SUMS.txt`；`liuqin-userdata-ab` 解压后包含 `chunk-04` 及后续分块。**解压后并没有叫 `liuqin-userdata-aa` 或 `liuqin-userdata-ab` 的镜像文件！**
2. **`.github/workflows/macos-build.yml`**：产出 `liuqin-ipados27-bootimg`（内含 `boot.img`，解压后约 161 MiB）和 `liuqin-ipados27-logs`（编译日志，排错用）。
   - `boot.img` 内核已绑定与 `userdata` 配套的 Data 卷 UUID（`CONFIG_XNU_OWNER_DATA_VOLUME_UUID`），因此**首次安装时 `boot.img` 与 `userdata` 应来自同一个 commit**；后续若只升级内核重编 `boot.img`，请保留同一份 Data 种子 UUID，以免无法挂载已有数据盘。

> ⚠️ 如果你修改了配置并自行编译，务必点开 `liuqin-ipados27-logs` 确认构建无报错且 `boot-args` 未超长。

---

## 第 3 步：校验、拼接并刷入 `userdata.img`

### 3.1 解压到同一个空目录并校验分块

把 `liuqin-userdata-aa.zip` 和 `liuqin-userdata-ab.zip` **全部解压到同一个空文件夹**，确认目录下能看到 `chunk-00`、`chunk-01`、…、`userdata-root.json` 和 `SHA256SUMS.txt`。

先核对所有 `chunk-*` 的 SHA-256（确保下载和解压无损）：
- **macOS / Linux**：
  ```bash
  sha256sum -c SHA256SUMS.txt   # macOS 若无 sha256sum，可用 shasum -a 256 -c SHA256SUMS.txt
  ```
- **Windows（PowerShell）**：
  ```powershell
  Get-FileHash chunk-* -Algorithm SHA256 | Format-Table Hash, Path -AutoSize
  Get-Content SHA256SUMS.txt
  ```
  逐个核对每个 `chunk-XX` 的哈希值与 `SHA256SUMS.txt` 完全一致。

### 3.2 只按数字顺序二进制合并 `chunk-*`（切勿混入 `.json` 或 `.txt`！）

- **Windows（必须用 CMD；先查看实际分块列表再逐个 `+` 拼接）**：
  ```cmd
  dir /b chunk-*
  ```
  按列出的全部 `chunk-XX` 按数字顺序拼接（例如有 `chunk-00` 到 `chunk-05` 时）：
  ```cmd
  copy /b chunk-00+chunk-01+chunk-02+chunk-03+chunk-04+chunk-05 userdata.img
  ```
  *(按你目录里实际存在的全部分块补齐或删减；不要直接用 `copy /b chunk-*`，避免排序意外；也不要在 PowerShell 中直接运行 `copy /b`，PowerShell 里 `copy` 是 `Copy-Item` 别名，如需在 PowerShell 里调用请加 `cmd /c "..."`。)*
- **macOS / Linux**：
  ```bash
  cat chunk-* > userdata.img
  ```

**拼接后必做体积核验**：确认生成的 `userdata.img` 的**精确字节数**等于所有 `chunk-*` 文件字节数之和（例如 PowerShell：`(Get-Item userdata.img).Length -eq ((Get-ChildItem chunk-* | Measure-Object Length -Sum).Sum)`；macOS/Linux：`ls -l userdata.img chunk-*` 核对总和）。体积不符严禁刷入！

### 3.3 刷入 `userdata.img`

让平板进入 Fastboot（关机后长按 `电源键 + 音量下`），连接电脑并刷入：

```bash
fastboot --set-active=a
fastboot flash userdata userdata.img
```

*(刷入时间约 1–3 分钟，请勿拔线，确保电量充足。)*

> 🚨 **高危红线（刷完 `userdata` 后立刻注意）**：  
> 此时 `boot_a` 分区里**还是原厂 HyperOS**！从刷完 `userdata.img` 这一刻起，直到第 5 步把 iPadOS `boot.img` 刷入 `boot_a` 之前：  
> - **绝对不要让平板正常重启进原厂 HyperOS**（包括测试崩溃自动重启、手动重启、或耗尽电量插电自动开机）——安卓一旦启动就会覆盖 `userdata` 分区头部（`SHNGROOT`），直接破坏 iPadOS 数据盘，只能重刷 `userdata.img`；  
> - **任何时候重启，务必第一时间长按 `音量下` 拦进 Fastboot**；  
> - 如果中途需要临时充电或排障，可以纯内存引导第三方 Recovery（`fastboot boot orangefox.img`）在 Recovery 里充电，切勿放任开机进安卓。

---

## 第 4 步：纯内存首次引导测试（不要直接 `flash boot`！）

仍在 Fastboot 模式下，执行纯内存临时引导（**不会改写 `boot_a` 分区**）：

```bash
fastboot --set-active=a
fastboot boot boot.img
```

### 正常开机画面顺序
1. **Project Silicium（UEFI）**：白字日志刷过，显示 `Successfully Enabled UFS Cache Coherency`；
2. **UniXNU 菜单**：显示 `1 iPadOS 27 (liuqin)`，倒计时 1 秒自动进入；
3. **DarwinBoot 顶部绿条**：屏幕最上方出现一整条绿色横条，随后移交 XNU 内核；
4. **进入 iPadOS 桌面**：首次初始化约需 1–3 分钟，耐心等待即可进入桌面。

> **为什么不需要 `data-reset=1`？**  
> 本仓库 `board.toml` 默认使用 `data-persist=2`，且 `macos-build.yml` 已内置 200 GiB 的预初始化 Data 种子（`--gib 200 --skip-setup`）并绑定了 Data 卷 UUID，因此**全新安装直接用默认镜像即可进桌面，无需也不要加 `data-reset=1`**。  
> 只有当你明确想清空并重新初始化已有数据盘时，才应临时编译一个一次性 `data-reset=1` 镜像，**仅限用 `fastboot boot` 纯内存跑一次**（绝对不要刷入 `boot_a`），用完立刻删除该镜像。

---

## 第 5 步：刷入 `boot_a` 实现脱离电脑独立开机（测试通过后强烈建议执行）

**当你通过第 4 步 `fastboot boot boot.img` 实测正常进桌面、触控正常、Wi-Fi 正常后**，请长按 `音量下` 重启回 Fastboot 并刷入 `boot_a`：

```bash
fastboot --set-active=a
fastboot flash boot_a boot.img
fastboot reboot
```

刷入后即可脱离电脑，按电源键直接开机进 iPadOS——同时也彻底消除了「误重启回原厂 HyperOS 写坏 `userdata`」的风险。

---

## 不同配置适配速查

### 1. 12GB + 256GB 适配
1. **先用默认 8+256 镜像验证**：不用改代码，直接走完第 2–4 步，确认能进桌面；
2. **开启完整 12GB 内存**：在本地仓库执行：
   ```bash
   git revert 88c8612
   ```
   - `dts/liuqin.dts` 与 `MemoryMapLib.c` 会自动无冲突还原；
   - 如果 `board.toml` 提示冲突，打开 `board.toml` 找到 `owned_memory_size`，将其改为 `"0x180000000"`，其余行全部保留当前最新版本即可，然后 `git add board.toml && git revert --continue` 并重新运行 `macos-build.yml`。

### 2. 128GB / 512GB 存储适配
不要硬编码 `sda35`，在原厂安卓（需 Root）或第三方 Recovery 的终端中动态定位 `userdata` 并读取真实几何信息：
```bash
DEV=$(readlink -f /dev/block/by-name/userdata)
PART=$(basename "$DEV")
DISK=$(basename "$(dirname "$(readlink -f "/sys/class/block/$PART")")")
echo "userdata node: $DEV (disk=$DISK, part=$PART)"
cat "/sys/block/$DISK/$PART/start"    # 固定按 512B 扇区计数，除以 8 得到 4 KiB first_lba
blockdev --getsize64 "$DEV"           # 总字节数，除以 4096 得到 4 KiB 块数
# last_lba = first_lba + (total_bytes / 4096) - 1
```
将算出的 `last_lba` 和对应的 `data_gib`（留出余量）填入 `board.toml`，重新跑 `userdata.yml` 与 `macos-build.yml`。

---

## 常见翻车速查表

| 现象 | 原因 | 解决方法 |
| :--- | :--- | :--- |
| **顶部绿条刚出就秒重启，掉进小米 Recovery** | 还没到读 `userdata` 的阶段，内核刚接管就崩了。常见原因：AI 手改 12GB 内存表漏改文件、`kernel_args` 超 1020 字节、或编译有报错 | **别点 Recovery 里的「清除数据」，也别放任重启进 HyperOS**！长按 `电源+音量下` 回 Fastboot，先用仓库默认 8+256 `boot.img` 执行 `fastboot boot` 排查；确认 12GB 是用 `git revert 88c8612` 改的 |
| **刷入 `userdata.img` 卡住或报错** | 使用了旧版或 32 位 `fastboot.exe`（不支持 >4 GiB 镜像），或拼接时混入了 `.json`/`.txt` 导致镜像损坏 | 换用最新版 64 位 Android Platform-Tools；按第 3 步重新校验 `SHA256SUMS.txt`、只拼接 `chunk-*` 并核对总字节数 |
| **原本正常，某次重启后无法进 iPadOS** | 未刷 `boot_a` 时意外启动了一次原厂 HyperOS，覆盖了 `userdata` 头部（`SHNGROOT`） | 只能回 Fastboot 重新刷入 `userdata.img`；测试稳定后务必完成第 5 步刷入 `boot_a` |
| **进桌面后左右半屏触控反转** | 屏幕厂商固件选反了（天马 vs 华星） | 在 `board.toml` 里把 `touch-fw=1` 改成 `touch-fw=0`（或反过来）重编 `boot.img` |
| **每次重启都弹出「信任此电脑」** | 旧版镜像未固定 Wi-Fi MAC / UDID | 更新到当前 `main` 最新代码重编（已固定 MAC / UDID） |
| **如何退回原厂 HyperOS** | 想恢复安卓日常使用（⚠️ **会清空 iPadOS 全部数据**） | 进 Fastboot 先刷回备份的原厂 `boot_a`（`fastboot flash boot_a stock_boot_a.img`），再使用 MiFlash 线刷对应版本原厂包恢复 `userdata`（右下角务必选择 **「全部删除（clean all）」**，不要误选上锁） |
