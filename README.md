# Positive Tool · PURNA-BORNO — 设备端 sh 版 / On-device sh port

> 原工具为 [seci20/Positive-Tool-Dost-version-V1.2-PURNA-BORNO](https://github.com/seci20/Positive-Tool-Dost-version-V1.2-PURNA-BORNO)（PC + Python / EXE）。
> 本仓库是其**完全在 Android 设备内运行**的 sh 移植版：只需 Shizuku 提供的 adb(shell) 权限，**无需 PC、无需 Python**。

---

## 🚨 法律声明 / LEGAL DISCLAIMER（使用前必读 / READ BEFORE USE）

> [!CAUTION]
> 本工具涉及**内核级漏洞利用**，仅适用于**你自己拥有并且已获授权的设备**，且**仅限教育目的与安全研究**。
> 本项目不支持、不鼓励任何未经授权的访问行为。**一旦运行即视为你已阅读并同意本声明全部条款。**

### 中文

1. **仅限本人设备**：只允许在你**自己所有且有权修改**的设备上使用。出于任何目的对他人设备使用均属禁止。
2. **用途限制**：仅限安全研究、漏洞分析、逆向工程教育等合法用途。
3. **禁止事项**：不得用于绕过安全机制 / DRM、规避付费或服务条款、未授权访问、任何违反法律或厂商条款的行为。
4. **风险自负**：临时 root 依赖内核漏洞，可能导致：**失去保修、OTA/系统更新失败、或锁定失效、数据丢失、系统不稳定甚至变砖**。使用产生的任何后果由使用者独立承担。
5. **无担保**：本软件按 MIT 许可 **“AS IS”** 提供，作者不对任何直接或间接损失承担责任。
6. **与厂商无关**：本项目与 Xiaomi / MIUI / HyperOS / Google 及其旗下品牌**无任何关联、授权或认可**。
7. **遵守当地法律**：不同国家/地区对设备解锁、root、分区与固件修改的法律规定不同，**使用者有义务确保自身符合所在地法律**。
8. **临时性**：本工具提供的 root 为**临时 root，重启即失效**，不代表永久越狱或解锁。
9. **不含有 preload.so**：本仓库出于法律与许可考虑**不包含** `preload.so`，请按下文指引到原仓库自行下载并核对来源。

### English

1. **Own device only**: Use solely on devices **you legally own and are authorized to modify**. Use on anyone else's device — for any reason — is prohibited.
2. **Purpose limitation**: For legitimate security research, vulnerability analysis, and reverse-engineering education only.
3. **Prohibited use**: Bypassing security mechanisms / DRM, evading paid features or Terms of Service, unauthorized access, or any activity that violates applicable law or vendor terms.
4. **Use at your own risk**: Temporary root depends on a kernel exploit and may result in **loss of warranty, failed OTA/system updates, disabled ROM lock, data loss, system instability, or even a bricked device**. You alone bear all consequences.
5. **No warranty**: This software is provided **“AS IS”** under the MIT license, with no liability for direct or indirect damages.
6. **Vendor-independent**: This project has **no affiliation with or endorsement by** Xiaomi, MIUI, HyperOS, Google, or their brands.
7. **Follow local law**: Laws regarding device unlock, rooting, partitions, and firmware modification differ by jurisdiction. **You are responsible for compliance**.
8. **Temporary nature**: The root obtained is **temporary and lost on reboot** — it is not a permanent jailbreak or unlock.
9. **No `preload.so` included**: This repository intentionally does **not** ship `preload.so`; download it from the original repository as instructed below and verify its source.

---

## ⚠️ 重要：获取 preload.so（本仓库不包含）/ IMPORTANT: preload.so is NOT included

出于法律与许可考虑，本仓库**不包含** `preload.so`。请前往**原作者的官方仓库**下载：

🔗 **<https://github.com/seci20/Positive-Tool-Dost-version-V1.2-PURNA-BORNO>**

> 下载后，将 `preload.so` 放到与 `PositiveTool.sh` **同一个目录**。
> 脚本运行时会自动把它复制到 `/data/local/tmp/preload.so` 并执行 `chmod 755`。
> 目录结构示例：
>
> ```
> /sdcard/TempRoot/
> ├── PositiveTool.sh
> └── preload.so          ← 从原仓库下载
> ```

---

## 项目简介 / Introduction

**中文**

`PositiveTool.sh` 是 PURNA-BORNO v1.2 的**设备端移植版**。原版通过 PC 的 `adb` 与 Python 运行；本移植版完全在 Android 设备内独立完成：
读取设备 challenge（PURNA）→ 计算应答（BORNO token）→ 触发临时 root → 激活 Kernelsu（ksud）→ 修复 SELinux 网络策略。

**English**

`PositiveTool.sh` is an **on-device port** of v1.2 (PURNA-BORNO). The original runs from a PC via `adb` + Python; this port runs entirely on the Android device:
read the device challenge (PURNA) → compute the response (BORNO token) → trigger temporary root → activate Kernelsu (ksud) → fix SELinux network policy.

---

## 工作原理 / How it works

1. 将 `preload.so` 复制到 `/data/local/tmp/`（`chmod 755`）
2. 运行 `linker64 preload.so --purna` 获取 16 位十六进制 challenge
3. 在设备本地（`awk` 引擎）计算 BORNO token（64 位哈希，16 位分块实现）
4. 运行 `linker64 preload.so --borno <TOKEN>` 触发临时 root（SU daemon）
5. `su` 可用后：激活 Kernelsu（`ksud late-load`）并执行 `load_policy` 修复网络

Root 为**临时 root**，设备重启后即失效，需重新运行脚本。

---

## 前置条件 / Prerequisites

| 项目 | 要求 |
|---|---|
| 设备 | kernel `5.10.236-android12-9` 的 Xiaomi/HyperOS/MIUI 设备（如 Redmi Note 13 Pro 4G “garnet”） |
| 权限 | Shizuku 已启动并授权（adb / 无线调试方式激活） |
| 应用 | （可选）Kernelsu App —— 用于激活 `me.weishu.kernelsu` |
| 工具 | `awk`（Android toybox 自带） |
| 文件 | `preload.so`（从原仓库下载，见上文） |

---

## 快速开始 / Quick start

```sh
# 1) 将两个文件放到同一目录（见上方目录结构）

# 2) 先用自检测试 token 引擎（推荐）
sh /sdcard/TempRoot/PositiveTool.sh --selftest
# 期望输出: [+] selftest PASS

# 3) 一键执行完整流程
sh /sdcard/TempRoot/PositiveTool.sh
```

成功特征输出：

```
[+] Temp Root Success
[*] su kontrol: DOSTVER1.5
[*] root test : uid=0(root) ...
```

之后打开 Kernelsu App 应显示已激活。

---

## 使用要点 / Real-world tips

> 来自实际使用反馈（may not apply to every device）：

**中文**

1. **运行方式**：只需通过 Shizuku 获取 adb(shell) 权限，执行 `sh PositiveTool.sh` 即可一步完成：临时 root → 激活 Kernelsu → 修复网络问题。
2. **网络修复补充**：执行脚本内的 `load_policy` 后，如果还是无法正常上网，建议**关闭所有网络并开关一次飞行模式**，网络才完全恢复。
3. **重启后再激活**：设备重启导致 root 失效后，重新运行脚本；然后需在 **Kernelsu 管理器里软重启一次**，才能激活此前已添加的所有模块（如 LSPosed）。

**English**

1. Only a Shizuku adb(shell) session is needed — `sh PositiveTool.sh` performs temp root → Kernelsu activation → network fix in one step.
2. After `load_policy`, **disable all networks and toggle airplane mode once** to fully restore networking.
3. After a reboot (root gone), re-run the script, then **soft-reboot once from the Kernelsu manager** to re-activate previously added modules (e.g., LSPosed).

---

## 命令参数 / Commands

| 命令 | 说明 |
|---|---|
| `sh PositiveTool.sh` | 完整流程：temp root → ksud 激活 → load_policy |
| `sh PositiveTool.sh --selftest` | 校验 token 引擎（设备 64 位算术正常性） |
| `sh PositiveTool.sh --token <16hex>` | 仅计算 BORNO token |
| `sh PositiveTool.sh --debug <16hex>` | 逐步输出 token 计算过程 |

---

## 已知限制 / Limitations

- **临时 root**：重启后失效，需重新运行脚本
- **令牌时效**：BORNO token 约 301 秒内有效（脚本自动处理）
- **机型/内核单一**：仅支持 `5.10.236-android12-9`
- **设备差异**：该设备 toybox `sh` 的 `$(( ))` 64 位算术存在缺陷，因此 token 计算交由 `awk` 完成（16 位分块、精确到 2^53）；`--selftest` 用于确认引擎正常

---

## 故障排查 / Troubleshooting

| 现象 | 处理 |
|---|---|
| `--selftest` 输出 `[+] selftest PASS` 但完整流程失败 | 优先检查 `preload.so` 是否==原仓库最新版==、是否已放到脚本同目录 |
| `--selftest` 输出 `[!] selftest FAIL` | 设备的 `awk` 异常/缺失，请将 `--debug <purna>` 输出连同报错反馈 |
| 提示 `preload.so ... bulunamadi` | 按上文指引从原仓库下载并放到脚本同目录 |
| ksud 未激活 | 在已获得临时 root 后手动执行 `ksud late-load`（见 `README` 附录或 issue） |

---

## 致谢 / Credits

- 原项目与 `preload.so`：**[seci20/Positive-Tool-Dost-version-V1.2-PURNA-BORNO](https://github.com/seci20/Positive-Tool-Dost-version-V1.2-PURNA-BORNO)**（MIT，© 2026 seci20）
- PURNA-BORNO challenge/response 机制设计 & 内核利用思路：原仓库作者

---

## 许可 / License

[MIT](LICENSE)。本仓库的 `PositiveTool.sh` 是对上游 MIT 开源作品在架构与算法上的移植实现；
上游文件（`preload.so`、`PositiveTool.py`、`PositiveTool.exe` 等）版权归原作者 seci20 所有，
原 MIT 版权声明与许可文本必须随任何再分发一并保留。
