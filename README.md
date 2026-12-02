[README.md](https://github.com/user-attachments/files/35714543/README.md)
# Evidence-first Agent Skills

When an agent challenges a user's assumption, does it check its own claims with the same care?

当一个 Agent 质疑用户的判断时，它会同样认真地检查自己的结论吗？这套独立的 Google Antigravity 配置用一条常驻规则和四个按需技能探索这个问题。一个简单的问答可以直接结束。遇到影响决策的结论，读者应当能看出哪些说法来自资料、哪些来自计算、哪些仍待验证。

**1.0.0-beta.1 · 实验版。** 早期答卷使用 Gemini 4 Neon。合并包已做静态检查。本包的 CLI 安装（GitHub 和本地目录）及 App 插件安装均未实测。The earlier answer comparison used Gemini 4 Neon. End-to-end plugin installation remains untested.

## 组件 / Components

| 文件 / File | 何时有用 / Use |
| --- | --- |
| [常驻规则 · Core rule](rules/neon-agent-core.md) | 按任务难度决定投入多少工作，交付时说明实际核验了什么。Scale effort and report what was checked. |
| [证据研究 · Evidence research](skills/neon-evidence-research/SKILL.md) | 把资料中的事实、派生计算、假设和未知项分开。Trace a consequential claim back to its inputs. |
| [独立复核 · Independent review](skills/neon-independent-review/SKILL.md) | 按验收标准复核交付物，说明是否有独立审阅者。Check a deliverable and identify who reviewed it. |
| [有界迭代 · Bounded iteration](skills/neon-loop-engineering/SKILL.md) | 检查失败后，用新证据决定是否再试。Decide whether another attempt is justified. |
| [架构设计 · Agent architecture](skills/neon-agent-architecture/SKILL.md) | 从能满足需求的简单方案出发，说明何时值得增加复杂度。Justify the next increment of complexity. |

The rule applies across workspaces that load the personal configuration. The four skills load on demand. Independent execution, permission checks and hard budget limits depend on the runtime.

## 试一道题 / Try the comparison

在两个独立环境中，分别发送[持仓决策题](evals/prompts/02-investment.md)的一种语言正文。保持模型、推理档位、工具权限和语言一致。对照环境应确认未加载本包的规则和技能，包括旧包留下的副本。已安装配置的环境即使新开对话，也可能自动加载。

Use a fresh conversation in each environment. Keep this repository outside the test workspace and give the model only the chosen prompt. Once both answers are saved, open the [review notes / 逐项复核](evals/investment-review.md). The [evaluation guide / 测试说明](evals/README.md) lists all three tasks, the neutral architecture variant and the limits of the original comparison.

## 安装 / Install

三种方式任选一种。已经通过旧版插件 `neon-agent-harness` 或旧版清单装过的用户，可先在 Installed 中检查已有组件。同名的规则和技能只需保留一套。Choose one route per environment.

### A. Antigravity CLI

从 GitHub 安装时，在终端输入 `agy plugin install`，留一个空格，再粘贴仓库主页的 HTTPS 地址并回车。From GitHub, pass the repository's HTTPS URL as the argument to `agy plugin install`.

本地安装时，解压 ZIP，在含有 `plugin.json` 的目录打开终端。From the extracted plugin directory, run these commands in order.

```sh
agy plugin validate --strict .
agy plugin install .
agy plugin list
```

### B. Antigravity App · macOS

解压 ZIP。在 Finder 按 **⌘⇧G**，打开 `~/.gemini/config/plugins/`（必要时创建该目录）。把含有 `plugin.json` 的文件夹复制进去并命名为 `evidence-first-agent-skills`。最终应能直接打开 `~/.gemini/config/plugins/evidence-first-agent-skills/plugin.json`。

Copy the extracted folder containing `plugin.json` to the location above. Open **Customizations → Installed** to check whether the App discovers the plugin.

### C. Antigravity 代装 / Guided installation

在新对话附上[安装清单](install/NEON_AGENT_SETUP.md)并发送下文。此方式只在个人配置的 `rules/` 和 `skills/` 中写入五个文件。Attach the manifest to a new Antigravity conversation and request installation.

> 请按清单安装五个文件。遇到内容不同的同名文件，先报告冲突。安装后，分别报告文件内容是否一致、Antigravity 实际发现了哪些组件，以及哪些项目仍未核验。

## 验证和卸载 / Verify and uninstall

| 安装方式 | 核验 / Verify | 卸载 / Uninstall |
| --- | --- | --- |
| A / B · 插件 | 在 **Customizations → Installed** 打开 **Evidence-first Agent Skills**，查看 **Skills** 中的四个技能和 **Rules** 中的 `neon-agent-core`。有 CLI 时可用 `agy plugin list` 检查启用状态。 | 在插件旁点 **⋮ → Uninstall**，或运行 `agy plugin uninstall evidence-first-agent-skills`。若 B 的手动副本未列出或卸载后仍存在，可在 App 关闭时移走自己复制的那个插件目录，再打开 App 核对。 |
| C · 清单 | 在 **Customizations → Installed → Skills & Rules** 核对五个独立组件。 | 依据安装记录和清单的 **Rollback** 一节，只移除本次新增且内容仍匹配的文件。若安装时替换过文件，按记录恢复备份。 |

在新会话中可以显式调用 `/neon-evidence-research` 检查技能是否可用。要测试它是否**自动**触发，再开一次会话，仅发送测试题并查看可见的调用记录。Manual invocation and automatic activation are separate checks.

## GitHub 上传 / Repository layout

解压后，将 **含有 `plugin.json` 的文件夹里面的内容**上传到仓库根目录。打开仓库首页应当能同时看到 `plugin.json`、`README.md`、`skills/` 和 `rules/`。Upload the contents of the extracted plugin folder to the repository root.

[MIT License](LICENSE) · [Changelog](CHANGELOG.md) · Google Antigravity documentation for [building plugins](https://antigravity.google/docs/build-plugins), [plugin management](https://antigravity.google/docs/plugins) and [customization discovery](https://antigravity.google/docs/customization-discovery/).
