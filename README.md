<p align="center"><img src="assets/banner.svg" alt="Julian-高效AI-skill" width="100%"></p>

<p align="center"><img src="assets/typing.svg" alt="这么喊它：/grill-me 先盘问我一轮，/tdd 先写测试再写代码，/code-review 帮我审一遍，/ask-julian 我该用哪个？" width="100%"></p>

<p align="center"><img src="assets/badge-skills.svg" alt="julian-efficient-ai-skill 39"> <img src="assets/badge-engineering.svg" alt="engineering 20"> <img src="assets/badge-productivity.svg" alt="productivity 7"> <img src="assets/badge-misc.svg" alt="misc 3"> <img src="assets/badge-in-progress.svg" alt="in-progress 9"></p>

> ### 👉 [点这里看动效版：能搜、能筛、点开有动画](https://julianzhu3730.github.io/julian-efficient-ai-skill/)

# Julian-高效AI-skill

`julian-efficient-ai-skill` · 让 AI 先问清、再动手，写出能跑、不烂尾的代码。

这是一套给 AI 编程助手用的小技能，一共 39 个。每个都不大，干一件事，互相能配合，换哪个模型都能用，不喜欢哪条规矩自己改就行。

为什么要这玩意儿？用 AI 写代码最常见的翻车就四种：

1. **它没做对你要的。** 你自己其实也没完全想清楚。解法是动手前先被盘问一轮，把含糊的地方问出来。
2. **它话太多。** 你俩说的不是一种话。解法是把项目里的叫法统一记下来，它以后用词就准了，废话也少了。
3. **代码跑不通。** 解法是小步走：先写测试、再写代码、查 bug 按流程来，别靠猜。
4. **代码越写越烂。** 解法是天天收拾一点：模块做深、定期扫一遍哪里该整。

调用分两种，记住就行：**你手动喊的**（敲 `/技能名`，负责带节奏）和**你或 AI 都能触发的**（装着干活的本事）。前者可以喊后者，反过来不行。

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## 怎么装

两种装法，**选一种就行，两个都装每个技能会出现两遍**：

- **插件装法**（省心，会自己更新）：Claude Code、Codex、Copilot 各自在插件市场里装这个仓库的插件。
- **拷贝装法**（文件在你手里，随便改，更新要手动）：Gemini CLI 或其他助手，用技能安装工具把 `skills/engineering` 和 `skills/productivity` 两个目录拷进项目。

装完在每个仓库里跑一次 `/setup-skills`，告诉它任务单放哪、标签怎么打、文档存哪。就这一次，之后开干。

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## 都有啥（点开看）

<p align="center"><img src="assets/bars.svg" alt="39 个技能的分类：工程开发 20，日常效率 7，杂项 3，还没做完 9" width="100%"></p>

<details>
<summary><b>工程开发 engineering</b>（真写代码时用的那套，20 个）</summary>

<details>
<summary><code>/ask-julian</code> · 你手动喊它</summary>

不知道该用哪个技能、走哪条路？先问它，它帮你指路。

这么喊它：`/ask-julian 我想给老项目加个新功能，先干啥？`

</details>

<details>
<summary><code>/grill-with-docs</code> · 你手动喊它</summary>

动手前先被它盘问一轮，顺手把项目里的黑话和关键决定都记下来，省得以后猜。

这么喊它：`/grill-with-docs 我想重构支付模块，你先问清楚再说`

</details>

<details>
<summary><code>/triage</code> · 你手动喊它</summary>

一堆 issue 乱糟糟的？它帮你挨个分好类、标好状态，该谁处理一目了然。

这么喊它：`/triage 把这批新 issue 过一遍`

</details>

<details>
<summary><code>/improve-codebase-architecture</code> · 你手动喊它</summary>

隔几天让它扫一遍代码，哪里越写越烂、哪里值得深挖，它出个图给你看，你挑一个它陪你聊透。

这么喊它：`/improve-codebase-architecture 扫一下这个仓库`

</details>

<details>
<summary><code>/setup-skills</code> · 你手动喊它</summary>

每个新仓库先跑一次：告诉它你的任务单放哪、标签怎么打、文档存哪，后面就不用反复交代了。

这么喊它：`/setup-skills`

</details>

<details>
<summary><code>/to-spec</code> · 你手动喊它</summary>

聊了半天想法？它直接把对话整理成一份能干活的规格，不再追问你。

这么喊它：`/to-spec 把刚才聊的整理成规格`

</details>

<details>
<summary><code>/to-tickets</code> · 你手动喊它</summary>

把大活儿拆成一张张小票，谁等谁、谁先谁后都标清楚，照着干就行。

这么喊它：`/to-tickets 把这份规格拆成票`

</details>

<details>
<summary><code>/implement</code> · 你手动喊它</summary>

拿着规格或小票直接开干：先写测试再写代码，最后自己审一遍才提交。

这么喊它：`/implement 干这张票`

</details>

<details>
<summary><code>/implement-spec</code> · 你手动喊它</summary>

整份规格一次干完：拆成任务图，多路并行推进，最后合并收尾。

这么喊它：`/implement-spec 按这份规格全做完`

</details>

<details>
<summary><code>/wayfinder</code> · 你手动喊它</summary>

活儿大到一眼看不到头？它先画张地图，把要拍板的点一个个列出来，逐个解决。

这么喊它：`/wayfinder 这个大项目先帮我摸清路`

</details>

<details>
<summary><code>/retro</code> · 你手动喊它</summary>

干完一轮复盘一下：哪里别扭、哪里能改，按严重程度排好给你。

这么喊它：`/retro 复盘一下这周的开发`

</details>

<details>
<summary><code>/prototype</code> · 你或 AI 都能触发</summary>

拿不准的设计先做个一次性小样看看：要么单页验证逻辑，要么几个界面版本来回切换比。

这么喊它：`先做个原型看看这个交互行不行`

</details>

<details>
<summary><code>/diagnosing-bugs</code> · 你或 AI 都能触发</summary>

查 bug 不靠猜：先复现、再缩小范围、提假设、验证，一步步来。

这么喊它：`这个 bug 老复现，帮我系统查一下`

</details>

<details>
<summary><code>/research</code> · 你或 AI 都能触发</summary>

要查资料时它去翻靠谱的一手来源，整理成带出处的笔记，你不用盯着。

这么喊它：`帮我调研一下这个方案，写成带出处的笔记`

</details>

<details>
<summary><code>/tdd</code> · 你或 AI 都能触发</summary>

先写个会失败的测试，再写代码让它过，然后收拾干净。一小步一小步来，不贪多。

这么喊它：`用 TDD 做这个功能`

</details>

<details>
<summary><code>/domain-modeling</code> · 你或 AI 都能触发</summary>

把项目里的概念和叫法捋顺：同一个东西别有三个名字，边界情况提前想清楚。

这么喊它：`帮我把这几个概念的定义对齐`

</details>

<details>
<summary><code>/codebase-design</code> · 你或 AI 都能触发</summary>

教它怎么把模块做「深」：外面接口简单，里面把复杂事都包住，以后好改。

这么喊它：`这个模块该怎么拆才不烂`

</details>

<details>
<summary><code>/code-review</code> · 你或 AI 都能触发</summary>

审代码分两路并行：一条看写得规不规范，一条看做的是不是你要的，互不干扰。

这么喊它：`审一下这次改动`

</details>

<details>
<summary><code>/pr</code> · 你或 AI 都能触发</summary>

PR 说明怎么写才让人一眼看懂：改了啥、前后对比、合并有多危险，都说清。

这么喊它：`帮我写这个 PR 的说明`

</details>

<details>
<summary><code>/wizard</code> · 你或 AI 都能触发</summary>

有些步骤只能人来做（开账号、填密钥、点后台），它生成个向导一步步带你走。

这么喊它：`给我个向导，带我把 CI 密钥配好`

</details>

</details>

<details>
<summary><b>日常效率 productivity</b>（不写代码也用得上，7 个）</summary>

<details>
<summary><code>/grill-me</code> · 你手动喊它</summary>

不写代码也能用：有个计划或想法，先被它盘问到每个角落都想清楚。

这么喊它：`/grill-me 我想做个新产品，你盘问我`

</details>

<details>
<summary><code>/handoff</code> · 你手动喊它</summary>

聊到一半要换人或换会话？它把上下文压成交接文档，下一个接着干不丢事。

这么喊它：`/handoff 整理一份交接`

</details>

<details>
<summary><code>/teach</code> · 你手动喊它</summary>

想学个新东西，它分多次慢慢教，当前文件夹就是你的练习本，进度都记着。

这么喊它：`/teach 教我 Rust 基础`

</details>

<details>
<summary><code>/to-questionnaire</code> · 你手动喊它</summary>

有个决定你自己拍不了？它做成一份问卷发给能拍板的人，对方有空慢慢填。

这么喊它：`/to-questionnaire 把这个决定做成问卷`

</details>

<details>
<summary><code>/wait-what</code> · 你手动喊它</summary>

它说的话你没听懂？敲这个，它换成大白话、按你熟悉的叫法重新讲。

这么喊它：`/wait-what`

</details>

<details>
<summary><code>/grilling</code> · 你或 AI 都能触发</summary>

盘问的底层本事：好几个技能都靠它把问题问透，你也可以直接让它用。

这么喊它：`先盘问我，把需求问透`

</details>

<details>
<summary><code>/writing-for-agents</code> · 你或 AI 都能触发</summary>

给 AI 写文档有讲究：技能说明、项目规则怎么写它才真看得懂，这里有门道。

这么喊它：`帮我把这份技能说明改得让 AI 看得懂`

</details>

</details>

<details>
<summary><b>杂项 misc</b>（顺手的小工具，3 个，不在推荐名单里）</summary>

<details>
<summary><code>/git-guardrails-claude-code</code> · 看情况</summary>

给 Claude Code 加道护栏，危险的 git 操作先拦一下，防手滑。

这么喊它：`给这个项目加上 git 护栏`

</details>

<details>
<summary><code>/migrate-to-shoehorn</code> · 看情况</summary>

把测试里的类型硬转写法换成 shoehorn，测试代码干净点。

这么喊它：`把测试里的 as 断言迁到 shoehorn`

</details>

<details>
<summary><code>/scaffold-exercises</code> · 看情况</summary>

搭练习题的架子：题目、答案、说明的目录结构一次生成。

这么喊它：`帮我搭一套练习题结构`

</details>

</details>

<details>
<summary><b>还没做完 in-progress</b>（实验中的 9 个，先看看，别当正式的用）</summary>

<details>
<summary><code>/chief-of-staff</code> · 看情况</summary>

还没做完的：想当你的参谋长，帮你盯着一堆事、排优先级。

这么喊它：`（未完成，先别用）`

</details>

<details>
<summary><code>/claude-handoff</code> · 看情况</summary>

还没做完的：Claude 会话之间的交接，思路和 handoff 接近。

这么喊它：`（未完成，先别用）`

</details>

<details>
<summary><code>/loop-me</code> · 看情况</summary>

还没做完的：让它循环盯着某件事、反复推进的实验。

这么喊它：`（未完成，先别用）`

</details>

<details>
<summary><code>/perfect-docs</code> · 看情况</summary>

还没做完的：把文档打磨到挑不出毛病的实验。

这么喊它：`（未完成，先别用）`

</details>

<details>
<summary><code>/setup-ts-deep-modules</code> · 看情况</summary>

还没做完的：给 TypeScript 项目搭深模块结构的配置。

这么喊它：`（未完成，先别用）`

</details>

<details>
<summary><code>/software-factory</code> · 看情况</summary>

还没做完的：把开发流程做成流水线工厂的实验。

这么喊它：`（未完成，先别用）`

</details>

<details>
<summary><code>/writing-beats</code> · 看情况</summary>

还没做完的：写作时把节奏和拍子排好的实验。

这么喊它：`（未完成，先别用）`

</details>

<details>
<summary><code>/writing-fragments</code> · 看情况</summary>

还没做完的：把零碎想法拼成文章的实验。

这么喊它：`（未完成，先别用）`

</details>

<details>
<summary><code>/writing-shape</code> · 看情况</summary>

还没做完的：先定文章的形状结构再填内容的实验。

这么喊它：`（未完成，先别用）`

</details>

</details>

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## 说句实在的

- engineering 和 productivity 是正经能用的；misc 是顺手小工具；in-progress 还没做完，看看就行，别指望它。
- 这套东西默认你有地方放任务单、愿意把项目叫法记下来。不想搞这么全，就挑几个顺手的单独用，grill-me、handoff、tdd、code-review 先试这四个。
