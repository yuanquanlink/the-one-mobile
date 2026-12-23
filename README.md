> **The One 系列**：本仓库为 The One 体系成员，相关仓库：[the-one-life](https://github.com/yuanquanlink/the-one-life) · [the-one-dsh-plugins](https://github.com/yuanquanlink/the-one-dsh-plugins) · [genesis-os](https://github.com/yuanquanlink/genesis-os) · [agent-hub](https://github.com/yuanquanlink/agent-hub)。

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

## 开发历程

The One Mobile 从 2026-09-01 的 HarmonyOS 工程骨架起步，09-02 加入本地桥接服务和本地优先工作流，09-03 打通 API 26 构建、完成签名安装，并在真机上修复了首页不显示的问题。

仓库里已经保存了 CHANGELOG、交接说明和各轮结果、验收报告。下面这些文档补充仓库里没有的内容：09-01 的 v0.1 结果记录，以及原始 22 次提交的时间线。

- [开发历程](docs/development-history.md)
- [v0.1 本轮结果摘要（09-01）](docs/verification/v0.1-result-2026-09-01.md)
- 小部分：[本地伴随桥接服务](docs/parts/companion-bridge.md) · [API 26 应用 Skill 验证](docs/parts/api26-skill-poc.md) · [空 Navigation 节点问题](docs/parts/empty-navigation-root.md)

> 新增文档放在仓库根目录新建的 `docs/` 下，不改动根目录和 `entry/`、`bridge/` 中已有的文件，因此不会影响 `ARCHIVE-MANIFEST.json` 中记录的文件校验值。

本地没有找到真机截图，所以暂时没有配图。
