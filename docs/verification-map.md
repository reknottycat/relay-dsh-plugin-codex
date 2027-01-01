# relay-dsh-plugin-codex 验证地图（Verification map）

本文件记录本仓当前可执行的验证入口、固定正例/负例与尚未验证的边界，供改动前后定位回归范围。
它是文档，不改变既有行为、验收合同或授权；如与源码/测试不一致，以仓库当前实现与独立审查为准。

## 1. 版本绑定

| 项 | 值 |
| --- | --- |
| 仓库 | `reknottycat/relay-dsh-plugin-codex`（github） |
| 默认分支 | `main` |
| 地图绑定 commit | `63e6cde558286854a16d890c06925b009613a5bf` |
| 采集日期（UTC） | 2027-01-01 |

## 2. 核心行为、入口与可观察结果

| 核心行为 / 模块 | 具体入口 | 可观察结果 / 已验证事实 | 错误 / 取消 / 边界 |
| --- | --- | --- | --- |
| 设置兼容层（settings compat） | node --test scripts/settings-compat.test.mjs | 2 pass / 0 fail | 旧/新 settings 形状兼容；未知字段不得破坏宿主设置 |
| 插件入口与宿主协议（未运行） | package.json、lib/**、cordis.patch.yml、dsh-compat.mjs、codex-activity-wire.mjs、presets/** | 通过代码/README 读取确认存在；未在真实 DSH 宿主加载 | 宿主版本 0.1.7-rc.2 兼容性需真机/真宿主验证 |
| 补丁与安装边界 | PATCHES.md、README.md、README.zh.md | 文档记录补丁清单 | 不在本任务对宿主安装/打补丁 |

## 3. 已执行的验证（隔离副本；精确绑定上述 commit）

| 命令（隔离副本） | 退出码 | 结果 | 说明 |
| --- | ---: | --- | --- |
| `node --test scripts/settings-compat.test.mjs` | 0 | node --test scripts/settings-compat.test.mjs：pass 2 / fail 0 | 正例/常规检查 |

环境：macOS arm64，Python 3.13.17 / Node v26.13.1 / Apple Swift 6.4.2（按各检查需要）；所有命令在隔离副本内运行，不写远端。

## 4. 固定负例与边界预期

- 传入旧版/缺字段/未知字段 settings → settings-compat 必须保持兼容或明确拒绝（现测试覆盖 2 项）
- 把 settings-compat 通过当 DSH 宿主端到端通过 → 必须拒绝（未在宿主运行）
- 未授权连接真实模型/宿主写入 → 禁止

## 5. 未验证 / 限制（必须保留，不得当作通过）

- 在真实 DSH 0.1.7-rc.2 宿主加载插件、Codex 会话、模型调用与 UI 行为
- 其他 npm 脚本（package.json 未声明完整测试套件）
- GitHub Actions（仓库无 workflows）
- 非 Fast 档位回执未核
- CI 状态：本文件所在 PR 的 checks 以平台实时读回为准；若仓库没有相应 workflow，则不存在 CI 结果，不能声称满足「必需 CI 绿」。
- 真实外部系统/生产/模型/设备/支付或交易等环境均未因本文件而获得授权或验证。

## 6. 维护

- scripts/settings-compat.test.mjs、dsh-compat.mjs、lib/**、cordis.patch.yml 或 DSH 宿主版本变化时；main head 变化时。
- 维护触发：默认分支 head 变化，或本文件列出的入口/脚本/测试/策略发生变化时，重新运行并更新绑定 commit 与实测记录。
- 维护者：仓库所有者/维护者；请勿把本文件当作生产验收或合并授权。
