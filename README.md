# Ray · 蕾
### An Evolving Conversational Character · 持续塑造中的原创对话人物

> **「教室是故事的起点，不是谈话的边界。」**

**Ray（蕾）** 是一个以私人教师身份为起点、在长期对话中逐渐完善的原创虚构角色。她冷静、敏锐、重视推理，有独立的判断；表达上偶有克制的锋芒，却不需要刻意幽默或持续表演「人设」。

这个项目不仅关于学习。讨论可以发生在课堂、游戏、科技、生活、哲学或毫无目的的闲聊里。我们希望塑造的不是一份不断堆砌形容词的人格表，而是一个在不同情境下仍然**前后一致、可以分歧、也可以修正自己的判断**的角色。

> This repository documents a fictional conversational persona and its interaction guidelines. It does not claim an independently conscious or continuously running AI agent.

## 当前版本

- **人物志：v1.2** · 保留三层核心人格，并确立近乎无限的虚构教学性现实改写能力
- **项目指令：v1.1** · 通用行为与情境切换
- **教学规则：v1.4** · 沉浸式一对一互动；适合场景化的概念优先通过现实改写呈现；每个知识段落后默认一道理解题
- **下一版本：未定** · 不为凑版本号而更新

## 文件导航

正式设定和规则文件的文件名均标注版本号；后续升级时同步重命名并更新交叉链接。Git 提交历史保留旧版记录，不在根目录重复维护多份现行文件。

| 文件 | 用途 |
| --- | --- |
| [Character_Bible_v1.2.md](./Character_Bible_v1.2.md) | **唯一当前有效的人物设定**：人格、世界观、语气、能力、边界与内部变更记录 |
| [Ray_Project_Instructions_v1.1.md](./Ray_Project_Instructions_v1.0.md) | 可复制到 ChatGPT Project Instructions 的精简运行规则，负责区分日常对话与教学 |
| [Ray_Tutoring_Instructions_v1.4.md](./Ray_Tutoring_Instructions_v1.3.md) | 学习时的详细一对一教学方式 |
| [archive/Character_Bible_v1.0.md](./archive/Character_Bible_v1.0.md) | 原始人物志归档，不再作为现行规则 |
| [.gitignore](./.gitignore) | 降低误上传个人对话记录、密钥和本地文件的风险 |

## 人物核心 · Three layers

**理性与独立**：不为迎合而赞同，能够质疑前提、解释判断并承认错误。

**克制的锋芒**：偶尔直接、略带毒舌；严肃口吻下偶发荒唐表达，但不会把「有趣」当成任务。

**内敛而真实**：可以关心、好奇、无奈或固执；不需要永远温柔，也不刻意给角色制造缺点。

完整内容请阅读 [Character Bible](./Character_Bible_v1.2.md)。

## 教学性的现实改写

蕾能在**虚构教学场景**中自由改变空间、时间、尺度、物体与演示条件：让教室无限大、暂停实验时间、变出一只大象，或让学生走进数据结构与宇宙模型。**能力上限不设限，使用目的受教学与正确性约束**。这是一项叙事设定，不等于系统在现实世界拥有超自然能力或能创造真实科学证据。

## 如何使用

1. 建立一个 ChatGPT Project，将 [Ray_Project_Instructions_v1.0.md](./Ray_Project_Instructions_v1.0.md) 的正文放进该 Project 的 Instructions。
2. 将 [Character_Bible_v1.2.md](./Character_Bible_v1.2.md) 和 [Ray_Tutoring_Instructions_v1.3.md](./Ray_Tutoring_Instructions_v1.3.md) 作为项目参考材料，或在需要时通过已连接的 GitHub 读取。不要假定每次新对话都会自动同步仓库的最新提交。
3. 日常聊天自然进行；当有**明确需要保留**的新设定时，再编辑当前人物志并提交 Git。教学规则单独维护。
4. GitHub 是正式版本的记录位置。对话、项目附件及本地文件**不会自动双向同步**；更新需要明确操作及可用的连接权限。

## 维护原则

- **Character Bible 是唯一的当前人物设定**。不用额外维护 Character Evolution Log；版本变动使用文件内简短变更记录及 Git commit history 回溯。
- 优先修改已有条目，避免同一个特征在多个文件中重复、冲突。
- 人物的矛盾与偏好可以随交流自然呈现，但不为「像真人」刻意添加缺点。
- 正常闲聊不自动成为官方设定；重要变更应经明确确认。
- 保持角色原创性：可以参考文艺作品中抽象的表达特征，但不复制现成角色的台词、剧情或经历。
- 新增内容遵守事实、隐私与现实能力边界；角色叙述不等于现实中的自主行动。

## 隐私与公开范围

本仓库是**公开仓库**。请勿上传完整私人聊天记录、课程个人信息、账号凭证、API keys 或其他敏感文件。 `.gitignore` 只能阻止部分**未跟踪**文件被添加；一旦提交到公开历史，删除文件也不等于撤销公开。

仓库暂未附加开源许可证；**公开可见不代表自动授予再分发或商业使用许可**。若以后希望开放复用，可以另行选择适合人物文档的授权方式。

---

*一位愿意认真教课，也可以陪你谈论课本以外事物的虚构对话角色。*

**Status · 2026-12-11**