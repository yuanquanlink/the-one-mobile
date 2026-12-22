# The One Mobile（鸿蒙端）

**基于 HarmonyOS / ArkTS 的移动端应用原型**，保留完整工程结构、桥接层、测试脚本以及真机部署与 UI 验收文档。

> **Status: Archived (2026-10-08)** — 暂停开发，已做公开归档整理（不含私有凭据与签名证书）。

## 工程结构

| 路径 | 说明 |
| --- | --- |
| `AppScope/` | HarmonyOS 应用级配置与资源 |
| `entry/` | 主模块源码与界面 |
| `bridge/` | 桥接层实现 |
| `hvigor/` / `hvigorfile.ts` | 构建配置 |
| `oh-package.json5` / `code-linter.json5` | 依赖与代码规范配置 |
| `tests/` / `tools/` | 测试与辅助工具脚本 |

## 阶段文档与报告

- **交接与状态**：[HANDOFF.md](HANDOFF.md) · [STATUS.md](STATUS.md) · [CHANGELOG.md](CHANGELOG.md) · [START_HERE_TOMORROW.md](START_HERE_TOMORROW.md)
- **构建与真机报告**：[BUILD_ARTIFACTS.md](BUILD_ARTIFACTS.md) · [BUILD_ERRORS.md](BUILD_ERRORS.md) · [DEVICE_DEPLOYMENT_REPORT.md](DEVICE_DEPLOYMENT_REPORT.md) · [TRUE_DEVICE_UI_REPORT.md](TRUE_DEVICE_UI_REPORT.md)
- **验收与发布**：[THE_ONE_FINAL_ACCEPTANCE.md](THE_ONE_FINAL_ACCEPTANCE.md) · [THE_ONE_V1_RELEASE_REPORT.md](THE_ONE_V1_RELEASE_REPORT.md) · [THE_ONE_OVERNIGHT_FINAL_REPORT.md](THE_ONE_OVERNIGHT_FINAL_REPORT.md)
- **原始说明**：[README.original.md](README.original.md)

## 恢复开发

1. 使用 **DevEco Studio** 打开仓库根目录。
2. 同步 `oh-package.json5` 依赖并配置本地签名信息。
3. 连接鸿蒙真机或模拟器后运行构建与部署。

> 文件校验清单见 `ARCHIVE-MANIFEST.json`。
