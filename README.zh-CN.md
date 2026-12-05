<p>
  <a href="https://www.aihero.dev/s/skills-newsletter">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://res.cloudinary.com/total-typescript/image/upload/v1777382277/skills-repo-dark_2x.png">
      <source media="(prefers-color-scheme: light)" srcset="https://res.cloudinary.com/total-typescript/image/upload/v1777382277/skill-repo-light_2x.png">
      <img alt="Skills" src="https://res.cloudinary.com/total-typescript/image/upload/v1777382277/skill-repo-light_2x.png" width="369">
    </picture>
  </a>
</p>

[English](./README.md) | 简体中文

# 面向真正工程师的 Skills

[![skills.sh](https://skills.sh/b/mattpocock/skills)](https://skills.sh/mattpocock/skills)

这些是我每天用来做真正工程的智能体技能（agent skills），而不是靠感觉写代码（vibe coding）。

开发真正的应用很难。GSD、BMAD 和 Spec-Kit 这类方法试图通过接管流程来提供帮助。但这样做也夺走了你的控制权，并让流程本身的缺陷变得难以解决。

这些技能被设计得小巧、易于调整、可组合。它们适用于任何模型，基于数十年的工程经验。尽管折腾它们，把它们变成你自己的。祝你玩得开心。

如果你想跟进这些技能的变化，以及我新创建的技能，可以加入我的邮件列表，和大约 6 万名开发者一起：

[订阅邮件列表](https://www.aihero.dev/s/skills-newsletter)

## 安装（30 秒完成）

插件会自动更新。[skills.sh](https://skills.sh/mattpocock/skills) 会把可编辑的文件复制到你的项目中，需要你手动更新。每个智能体只选一种方式，因为同时安装两种会让每个技能出现两次。

### 1. 获取技能

<details>
<summary><strong>Claude Code</strong></summary>

```bash
claude plugin install mattpocock-skills@claude-plugins-official
```

默认自动更新。

</details>

<details>
<summary><strong>Codex</strong></summary>

```bash
codex plugin marketplace add mattpocock/skills
codex plugin add mattpocock-skills@mattpocock
```

启动时自动更新。

</details>

<details>
<summary><strong>GitHub Copilot</strong>（CLI 和 VS Code）</summary>

```bash
copilot plugin marketplace add mattpocock/skills
copilot plugin install mattpocock-skills@mattpocock
```

然后，只需添加一次到 `~/.copilot/settings.json`：

```json
{
  "extraKnownMarketplaces": {
    "mattpocock": { "source": { "source": "github", "repo": "mattpocock/skills" }, "autoUpdate": true }
  }
}
```

在 VS Code 中，运行 **Chat: Install Plugin From Source**，输入 `https://github.com/mattpocock/skills`。它每天更新。

</details>

<details>
<summary><strong>Gemini CLI</strong>（手动更新）</summary>

```bash
gemini skills install https://github.com/mattpocock/skills.git --path skills/engineering
gemini skills install https://github.com/mattpocock/skills.git --path skills/productivity
```

重新运行这两条命令即可更新。

</details>

<details>
<summary><strong>其他任何智能体，或可编辑文件</strong>（手动更新）</summary>

```bash
npx skills@latest add mattpocock/skills -a <agent>  # cursor, opencode, devin, windsurf, amp, pi; omit -a to choose
```

当安装器询问要安装哪些技能时，请包含 `setup-matt-pocock-skills`。更新时运行 `npx skills@latest update`，并重新运行 `add` 以获取新技能。

</details>

### 2. 运行 `/setup-matt-pocock-skills`

在你的智能体中，每个仓库运行一次。它会：

- 询问你想使用哪个议题跟踪器（Issue tracker）：GitHub、GitLab、本地文件，或你描述的任何其他方式
- 询问你在分诊（triage）工单（tickets）时使用哪些标签（`/triage` 会使用这些标签）
- 询问你希望把生成的文档保存在哪里

### 3. 砰，可以开始了。

## 这些技能为什么存在

我构建这些技能，是为了修复我在 Claude Code、Codex 和其他编码智能体上看到的常见失败模式。

### #1：智能体没有做我想要的事

> "没有人确切知道自己想要什么"
>
> David Thomas 与 Andrew Hunt，[《程序员修炼之道》（The Pragmatic Programmer）](https://www.amazon.co.uk/Pragmatic-Programmer-Anniversary-Journey-Mastery/dp/B0833F1T3V)

**问题所在**。软件开发中最常见的失败模式是目标不一致。你以为开发者知道你想要什么。然后你看到他们做出来的东西，才意识到对方根本没有理解你。

在 AI 时代，情况完全一样。你和智能体之间存在沟通鸿沟。解决办法是进行一场**拷问式访谈（grilling session）**，让智能体就你要构建的东西向你提出详细问题。

**解决办法**是使用：

- [`/grill-me`](./skills/productivity/grill-me/SKILL.md)：用于非代码场景
- [`/grill-with-docs`](./skills/engineering/grill-with-docs/SKILL.md)：与 [`/grill-me`](./skills/productivity/grill-me/SKILL.md) 相同，但增加了更多好处（见下文）

这是我最受欢迎的技能。它们帮助你在开始前与智能体对齐，并深入思考你要做的改动。每*一次*想做出改动时都请使用它们。

### #2：智能体太啰嗦了

> 有了统一语言（ubiquitous language），开发者之间的对话和代码的表达都源自同一个领域模型。
>
> Eric Evans，[《领域驱动设计》（Domain-Driven Design）](https://www.amazon.co.uk/Domain-Driven-Design-Tackling-Complexity-Software/dp/0321125215)

**问题所在**：在项目开始时，开发者和软件的使用者（领域专家）通常说着不同的语言。

我和我的智能体之间也有同样的紧张感。智能体通常被丢进一个项目，然后被要求边做边弄懂行话。于是本来一个词就能说清的事，它们会用 20 个词。

**解决办法**是共享语言。它是一份文档，帮助智能体解读项目中使用的行话。

<details>
<summary>
示例
</summary>

下面是我 `course-video-manager` 仓库中的一个[术语表](https://github.com/mattpocock/course-video-manager/blob/076a5a7a182db0fe1e62971dd7a68bcadf010f1c/CONTEXT.md)示例（在那个固定提交中它仍叫 `CONTEXT.md`，当时这些技能还没有改名这一约定）。哪一个更容易读？

- **之前**："当课程某个章节里的一节课被变成'真实'的（也就是在文件系统中获得一个位置）时，会有问题"
- **之后**："物化级联（materialization cascade）有问题"

这种简洁会在一次又一次的会话中带来回报。

</details>

这已经内置在 [`/grill-with-docs`](./skills/engineering/grill-with-docs/SKILL.md) 中。它是一场拷问式访谈，但会帮助你与 AI 建立共享语言，并把难以解释的决策记录到 ADR（架构决策记录）中。

很难解释这有多强大。它可能是这个仓库里最酷的一项技术。试试看吧。

> [!TIP]
> 共享语言除了减少啰嗦之外，还有很多其他好处：
>
> - **变量、函数和文件的命名保持一致**，都使用共享语言
> - 因此，智能体**更容易在代码库中导航**
> - 智能体**在思考上花费的 token 也更少**，因为它可以使用更简洁的语言

### #3：代码跑不起来

> "始终采取小而审慎的步骤。反馈的速度就是你的速度上限。永远不要承担过大的任务。"
>
> David Thomas 与 Andrew Hunt，[《程序员修炼之道》（The Pragmatic Programmer）](https://www.amazon.co.uk/Pragmatic-Programmer-Anniversary-Journey-Mastery/dp/B0833F1T3V)

**问题所在**：假设你和智能体已经就构建什么达成一致。但如果智能体做出来的东西仍然很糟呢？

这时候就该检查你的反馈回路了。如果无法获得代码实际运行情况的反馈，智能体就像在盲飞。

**解决办法**：你需要一整套常见的反馈回路：静态类型、浏览器访问和自动化测试。

对于自动化测试，红-绿-重构（red-green-refactor）循环至关重要。也就是智能体先写一个失败的测试，然后修复代码让测试通过。这能让智能体获得持续一致的反馈，从而产出好得多的代码。

我构建了一个 **[`/tdd`](./skills/engineering/tdd/SKILL.md) 技能**，可以接入任何项目。它鼓励红-绿-重构，并为智能体提供大量关于好坏测试的指导。

在调试方面，我还构建了一个 **[`/diagnosing-bugs`](./skills/engineering/diagnosing-bugs/SKILL.md) 技能**，它把最佳调试实践封装成一套有纪律的循环，并逐阶段设置关卡。

### #4：我们造出了一个泥球

> 每*一天*都要投资于系统的设计。
>
> Kent Beck，[《解析极限编程》（Extreme Programming Explained）](https://www.amazon.co.uk/Extreme-Programming-Explained-Embrace-Change/dp/0321278658)

> "最好的模块是深模块。它们允许通过简单的接口访问大量功能。"
>
> John Ousterhout，[《软件设计哲学》（A Philosophy of Software Design）](https://www.amazon.co.uk/Philosophy-Software-Design-2nd/dp/173210221X)

**问题所在**：用智能体构建的大多数应用都很复杂，难以修改。因为智能体能大幅加快编码速度，它们也加速了软件熵增。代码库以前所未有的速度变得越来越复杂。

**解决办法**是一种激进的 AI 驱动开发新方法：关心代码的设计。

这已内置于这些技能的每一层：

- [`/to-spec`](./skills/engineering/to-spec/SKILL.md) 在创建规格说明（spec）之前，会先盘问你正在改动哪些模块

而关键在于，[`/improve-codebase-architecture`](./skills/engineering/improve-codebase-architecture/SKILL.md) 会扫描代码库，寻找可以加深模块的机会，并把候选清单交给你。我建议每隔几天就在代码库上运行一次。它是一次勘察，不是救援：在真正老旧的代码库上，它会找到真实的候选，但不会替你理清这团乱麻。

### 总结

软件工程基础比以往任何时候都重要。这些技能是我把这些基础浓缩为可重复实践的最大努力，帮助你交付职业生涯中最好的应用。祝你玩得开心。

## 参考

这些技能按一个维度划分：谁能调用它们。**用户调用（User-invoked）**的技能只有在你输入时才能触达（例如 `/grill-me`），它们的职责是编排。**模型调用（Model-invoked）**的技能可以由你调用，也可以在任务合适时由智能体自动使用，它们承载可复用的纪律。用户调用的技能可以调用模型调用的技能，但绝不能调用另一个用户调用的技能。

### 工程

我每天用于代码工作的技能。

**用户调用（User-invoked）**

- **[ask-matt](./skills/engineering/ask-matt/SKILL.md)**：询问哪种技能或流程适合你的情况。它是这个仓库中用户调用技能的路由器。
- **[grill-with-docs](./skills/engineering/grill-with-docs/SKILL.md)**：拷问式访谈，同时构建项目的领域模型，打磨术语，并即时更新 `GLOSSARY.md` 和 ADR。
- **[triage](./skills/engineering/triage/SKILL.md)**：让议题（issues）按照分诊角色的状态机流转。
- **[improve-codebase-architecture](./skills/engineering/improve-codebase-architecture/SKILL.md)**：扫描代码库，寻找加深模块的机会，以可视化 HTML 报告呈现，然后针对你选中的机会进行拷问式访谈。
- **[setup-matt-pocock-skills](./skills/engineering/setup-matt-pocock-skills/SKILL.md)**：为工程技能配置这个仓库（议题跟踪器、分诊标签、领域文档布局）。在使用其他工程技能之前，每个仓库运行一次。
- **[to-spec](./skills/engineering/to-spec/SKILL.md)**：把当前对话转成规格说明（spec），并发布到议题跟踪器。不做访谈，只综合你已讨论的内容。
- **[to-tickets](./skills/engineering/to-tickets/SKILL.md)**：把任何计划、规格说明或对话拆成一组曳光弹式工单（tracer-bullet tickets），每个工单声明它的阻塞边，写成本地文件中的文本，或真实跟踪器上的原生阻塞链接。
- **[implement](./skills/engineering/implement/SKILL.md)**：构建规格说明或一组工单所描述的工作，在预先约定的接缝处驱动 `/tdd`，并在提交前用 `/code-review` 收尾。
- **[implement-spec](./skills/engineering/implement-spec/SKILL.md)**：在一个集成分支上实现整个规格说明。把工单当作任务图来处理，在就绪前沿上运行实现者子智能体以获得最大并发，然后用 `/code-review` 收尾。
- **[wayfinder](./skills/engineering/wayfinder/SKILL.md)**：把一大块超出一个智能体会话容量的工作，规划成议题跟踪器上由决策工单（decision tickets）组成的共享地图，并逐个解决，直到通往目的地的道路清晰。
- **[retro](./skills/engineering/retro/SKILL.md)**：在一次会话后，针对编码智能体的环境（导航、自动化检查、编码规范、引导文件、工具）提出改进建议，最严重的排在前面。

**模型调用（Model-invoked）**

- **[prototype](./skills/engineering/prototype/SKILL.md)**：构建一次性原型来回答设计问题。对于状态或逻辑问题，产出一个可分享的 HTML 文件；对于 UI 问题，产出几个截然不同的 UI 变体，并可从同一个路由切换。
- **[diagnosing-bugs](./skills/engineering/diagnosing-bugs/SKILL.md)**：针对疑难缺陷和性能回归的有纪律诊断循环：建立能在这个缺陷上变红的反馈回路 → 最小化 → 提出假设 → 插桩 → 修复 → 回归测试。
- **[research](./skills/engineering/research/SKILL.md)**：针对高可信度的一手资料调查一个问题，并把发现记录为仓库中带引用的 Markdown 文件，以后台智能体的方式运行。
- **[tdd](./skills/engineering/tdd/SKILL.md)**：采用红-绿-重构循环的测试驱动开发。一次处理一个垂直切片来构建功能或修复缺陷。
- **[domain-modeling](./skills/engineering/domain-modeling/SKILL.md)**：主动构建并打磨项目的领域模型：对照术语表挑战术语，用边界场景进行压力测试，并即时更新 `GLOSSARY.md` 和 ADR。
- **[codebase-design](./skills/engineering/codebase-design/SKILL.md)**：用于设计深模块的共享纪律和词汇：把小接口背后的大量行为放在干净的接缝处，并可通过该接口进行测试。
- **[code-review](./skills/engineering/code-review/SKILL.md)**：从固定点开始对差异进行双轴审查：**规范（Standards）**（是否遵循仓库的编码规范，并以 Fowler 的坏味道基线为参照？）和**规格（Spec）**（是否忠实实现最初的议题或规格说明？），以并行子智能体运行，避免彼此污染。
- **[pr](./skills/engineering/pr/SKILL.md)**：拉取请求正文应采用的形态：用最小的可视化摘要把改动讲清楚，给出改动有效的修改前后证据，以及合并风险判断（单向门还是双向门，外加影响范围）。
- **[wizard](./skills/engineering/wizard/SKILL.md)**：生成交互式 bash 向导，引导人类完成只有他们才能执行的步骤：配置基础设施、设置凭据或 CI 密钥、操作不熟悉的第三方仪表盘，或运行一次性迁移或切换。

### 生产力

通用工作流工具，不特定于代码。

**用户调用（User-invoked）**

- **[grill-me](./skills/productivity/grill-me/SKILL.md)**：就一个计划或设计接受不留情面的访谈，直到设计树的每个分支都得到解决。
- **[handoff](./skills/productivity/handoff/SKILL.md)**：把当前对话压缩成交接文档，让另一个智能体可以继续工作。
- **[teach](./skills/productivity/teach/SKILL.md)**：通过多次会话教用户一项新技能或概念，把当前目录用作有状态的教学工作区。
- **[to-questionnaire](./skills/productivity/to-questionnaire/SKILL.md)**：把一个你无法独自回答的决策，转成一份 Markdown 问卷，交给唯一能回答的人，可以异步填写，也可以在会议中一起完成。它拷问的是发送这件事本身（给谁、你需要拿回什么），而不是主题。
- **[wait-what](./skills/productivity/wait-what/SKILL.md)**：一旦某条消息没被理解，就立刻触发。智能体会用你缺失的上下文、平实的语言，并使用你 `GLOSSARY.md` 中的词汇重新说明。

**模型调用（Model-invoked）**

- **[grilling](./skills/productivity/grilling/SKILL.md)**：就一个计划、决策或想法不留情面地访谈用户，直到设计树的每个分支都得到解决。它是 `grill-me`、`grill-with-docs`、`triage`、`wayfinder` 和 `improve-codebase-architecture` 背后可复用的访谈原语。
- **[writing-for-agents](./skills/productivity/writing-for-agents/SKILL.md)**：为智能体编写文档：技能、AGENTS.md/CLAUDE.md，以及智能体通过指针触达的任何文档。
