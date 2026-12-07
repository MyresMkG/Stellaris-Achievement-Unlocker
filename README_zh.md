# Stellaris Achievement Unlocker（成就解锁与铁人控制台）

[English](README.md) | 简体中文

[![Platform](https://img.shields.io/badge/platform-Windows%20x64-blue)](#兼容性)
[![Build](https://img.shields.io/badge/build-r9.2-green)](#兼容性)

适用于 **Windows x64 版《群星》（Stellaris）**的运行时内存补丁插件。安装 Mod、使用控制台或加载曾标记作弊的存档时仍可获得成就，支持在铁人模式下打开并使用控制台，并可自动修复因成就被禁用而丢失活跃成就清单的旧存档。所有改动仅在进程内存中生效，**不修改任何游戏原始文件**。

## 功能特性

- **解除成就限制**：忽略游戏文件校验和不符导致的成就禁用，阻止控制台命令与读档流程写入或同步作弊禁用标志。
- **铁人模式控制台**：允许在铁人档中正常按 `~` 打开控制台并执行命令；脚本中的 `is_ironman` 触发器不受影响，仍返回真实值。
- **旧存档成就修复**：在 `CAchievementsManager::Update` 调用点挂载极简 4 字节钩子，读档时若发现活跃成就清单为空，自动通过游戏原生 `OnGameStart` 路径重建。重建后保存一次存档即可永久恢复为正常档。
- **隐藏校验和修改提示（可选）**：同时隐藏主菜单版本号中的校验和黄色高亮及悬停提示中的“校验码被修改”文案，可通过开关文件随时关闭。
- **管理器双重交叉校验**：通过调用点与签名两条独立路径交叉确认 `CAchievementsManager::AccessInstance()` 后才启动每 200 ms 的标志守护循环，校验不符则拒绝写入。

## 安装

### 前置依赖

请先安装并启用 `stellaris_mod_injector`（代理 DLL 或外部 EXE 注入器）。

### 安装步骤

1. 将 `achievement_unlocker.dll` 放入游戏目录下 `injected_mods/` 的一层子目录：

```text
Stellaris/
├── stellaris.exe
├── dxgi.dll                                      # 来自 stellaris_mod_injector 的代理 DLL
└── injected_mods/
    └── achievement_unlocker/
        └── achievement_unlocker.dll
```

2. 正常启动游戏即可。

### 停用与卸载

- **临时停用**：退出游戏后，在 DLL 同目录新建空文件 `achievement_unlocker.dllnoinject`；删掉该文件并重启即可恢复。
- **彻底卸载**：退出游戏后直接删除 `injected_mods/achievement_unlocker/` 目录即可。

## 使用与开关文件

本插件无需 INI 配置文件。在 `achievement_unlocker.dll` 同目录放置以下空文件即可控制行为，下次启动生效：

| 开关文件（放在 DLL 同目录） | 作用 |
| --- | --- |
| `achievement_unlocker_probe_only.txt` | **仅探测模式**：只定位全部补丁点、管理器槽位与旧档修复钩子并写日志，不修改任何字节。 |
| `achievement_unlocker_keep_checksum_warning.txt` | **保留原版校验和提示**：跳过两处纯显示层的校验和高亮/悬浮提示补丁，其余成就、控制台与旧档修复功能照常生效。 |

可使用同目录附带的 [`check_save.py`](check_save.py) 检查既有 `.sav` 存档是否包含活跃成就清单（`python check_save.py <存档路径>`）。

### 重要行为说明

- **旧档修复后可能立即批量解锁成就**：旧档重建成就清单后，当前局面已满足条件的成就将在同一帧触发解锁。Steam 成就解锁后不可撤销，测试请谨慎使用或用测试账号验证。
- **`debug_achievements` 控制台命令无效**：该命令依赖将管理器 `+0x84` 置 1 进入仅模拟模式，而插件的标志监视循环每 200 ms 会将其清回 0。
- **多人联机控制台**：铁人控制台补丁修改的是铁人与联机共用的全局禁用派生位，但单个联机受限命令与联机界面仍保留其各自校验。

## 兼容性

| 游戏版本（Windows x64） | 验证状态 | 说明 |
| --- | --- | --- |
| `4.5.4` | 离线二进制校验 + r9 主菜单探针 | r9 曾注入 4.5.4 抵达主菜单确认挂钩正常（未读档）；当前 r9.2 为离线校验。 |
| `4.2.4`、`4.4.1`–`4.4.6`、`4.5.1`–`4.5.3` | 离线二进制校验 | 8 处字节补丁、管理器双重校验、4 组漂移测试与旧档修复定位全过。 |
| `3.14.*` | 不支持（按设计排除） | 签名校验阶段安全拒绝，不写入任何字节。 |

- **游戏原始文件**：不修改任何磁盘文件。
- **校验和 / 成就**：不修改校验和计算本身，仅在内存中放行成就与显示层判定。
- **存档兼容性**：卸载后普通存档可继续正常游玩；修复后的旧档在保存一次后将永久写回活跃成就清单。
- **多人联机**：尚未在真实多人联机中验证。

## 日志与排障

每次启动都会覆盖写入 DLL 同目录下的 `achievement_unlocker.log`：

| 日志关键内容 | 含义与处理 |
| --- | --- |
| `patched` / `already patched` | 补丁点唯一命中并应用成功（或已应用）。 |
| `old-save repair hook: hooked (...)` | 旧档成就清单修复钩子安装成功。 |
| `rebuilt the active achievement list this save carried none of: N entries` | 游戏内已成功为旧档重建活跃成就清单。 |
| `skipped (cosmetic off)` | 已通过 `achievement_unlocker_keep_checksum_warning.txt` 跳过显示层补丁。 |
| `probe-only mode: resolving and reporting, nothing will be written` | 当前处于仅探测模式。 |
| `not found (...)` | 当前游戏构建未命中该点或交叉校验未通过，该点被安全跳过。 |

- **反馈问题**：提交 Issue 时请附上游戏完整版本号与校验和、Windows 版本及完整的 `achievement_unlocker.log`。

## 已知限制

- 仅支持 Windows x64，不支持 `3.14.*` 版本。
- `r9.2` 尚未在真机中端到端重测 Steam 成就实际跳出，也尚未在 `4.6.x` 上实机验证。
- 增删开关文件后需重启游戏生效。

## 从源码构建

### 构建环境

- Windows x64
- MinGW-w64（将 `g++` 加入 `PATH`，或设置 `MINGW_BIN`）

### 构建与离线校验

```bat
build.bat
cd tools
build_test.bat
build_test\scan_test.exe "X:\Games\Stellaris\stellaris.exe"
```

构建产物输出至 `build/achievement_unlocker.dll`。

## 致谢、许可证与免责声明

- 仅依赖 Windows 系统库，不含第三方运行库依赖。
- **免责声明**：本项目为独立社区开源工具，与 Paradox Interactive 无任何官方关联。
