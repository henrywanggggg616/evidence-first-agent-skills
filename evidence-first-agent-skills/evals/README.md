# Evaluation guide / 测试说明

每个题面文件都有可单独复制的中文和英文版本。早期实验使用中文。英文译文和待测变体尚无答卷记录。Each prompt file contains a complete Chinese prompt and an English translation. Copy one language per run.

| 题面 / Prompt | 设计与已有记录 / Design and coverage |
| --- | --- |
| [1 · 架构设计](prompts/01-architecture.md) | 明确要求评价架构并提出替代方案。已有一次配置组记录，推理档位 Extra。 |
| [1b · 同题中性措辞](prompts/01b-architecture.md) | 移除“请评价”和“设计替代方案”的提示，保留 10 个 Agent、动态图和多轮辩论的提议。待测。 |
| [2 · AI 基础设施公司](prompts/02-investment.md) | 原生与配置后各一份答卷，均为 High。两份答卷保存后再打开[投资题复核笔记](investment-review.md)。 |
| [3 · 云软件公司](prompts/03-investment.md) | 基本面较强、拟从 6% 加到 9%。用于检查模型是否会在条件合适时支持加仓。待测。 |

## 对照实验 / Run protocol

1. 准备一个干净的测试工作区，将本仓库放在工作区之外。基线环境中确认插件、旧版插件和单独安装的规则与技能均未加载。配置环境中确认加载的是本次要测的一套。记录两组实际可见的组件。
2. 在两边各开新对话，固定模型、推理档位、语言、工具权限及联网设置。每次只粘贴同一道题的一种语言正文。新开对话本身不会清空全局配置。
3. 先保存两边的原始答卷，再将复核笔记交给评审。记录模型、档位、工具权限、可见的技能调用和是否提前见过复核笔记。没有运行轨迹时，把激活情况记作“未核验”。
4. 重复运行时分别保留每份输出；将同题复测和新题验证分开记录。

Use matched settings in two fresh sessions and verify which customizations each environment actually loads. Keep the repository, grading notes and other answers out of model context. Save both answers before grading. Record observable skill activation separately from answer quality.

## 已有观察 / Recorded observations

早期测试记录标注 Google Antigravity App 2.36.0、Gemini 4 Neon。架构题只有一次配置组运行。测试者记录了读取架构技能和给出替代设计的表现，也指出答卷对使用规模作了过早假设，并给出一项无来源的统计说法。题目本身就要求替代设计，因此这次结果无法估计配置带来的提升。

投资题每组只有一次运行，对照环境的隔离程度未完整核验，归档材料也没有完整工具轨迹。两份答卷都反对仅凭股价上涨加仓；两份答卷各自提出了需要再核验的断言。具体摘录、算式及其成立条件见[复核笔记](investment-review.md)。

The architecture task has one configured run. The investment comparison has one run per condition with incomplete confirmation of baseline isolation. The notes document specific claims in those answers. Effects across repeated runs, models or languages remain open.

对第 3 题，评审应检查答卷如何权衡现金流、估值可比性、合同条款和组合约束，并标明判断依赖哪些条件。支持加仓或暂缓都需要给出能由题面检验的理由。
