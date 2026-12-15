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

【干啥的】不知道用哪个技能时先问它，它帮你指路，告诉你走哪条流程。

【啥时候喊】手里有个活儿，但不知道该先盘问、先拆票还是直接干的时候。

【这么喊】`/ask-julian 我想给老项目加个新功能，先干啥？`

</details>

<details>
<summary><code>/grill-with-docs</code> · 你手动喊它</summary>

【干啥的】动手前先盘问你一轮，边问边把项目黑话记进词典、关键决定记成文档。

【啥时候喊】要做新功能或重构，怕需求没想清、术语又对不齐的时候。

【这么喊】`/grill-with-docs 我想重构支付模块，你先问清楚再说`

</details>

<details>
<summary><code>/triage</code> · 你手动喊它</summary>

【干啥的】把 issue 和外部 PR 按状态一步步推进：分类、核实、该盘问的盘问，最后写成能直接开干的简报。

【啥时候喊】积了一堆新 issue，不知道哪些是真问题、哪些能直接派活的时候。

【这么喊】`/triage 把这批新 issue 过一遍`

</details>

<details>
<summary><code>/improve-codebase-architecture</code> · 你手动喊它</summary>

【干啥的】扫一遍代码，找哪里模块太浅、越写越烂，出个可视化报告，你挑一个它陪你聊透。

【啥时候喊】隔段时间想收拾代码，又不知道先动哪块的时候。

【这么喊】`/improve-codebase-architecture 扫一下这个仓库`

</details>

<details>
<summary><code>/setup-skills</code> · 你手动喊它</summary>

【干啥的】给仓库做一次配置：任务单放哪、标签怎么打、文档存哪，配好后面不用反复交代。

【啥时候喊】每个新仓库第一次用这套技能之前，跑一次就够。

【这么喊】`/setup-skills`

</details>

<details>
<summary><code>/to-spec</code> · 你手动喊它</summary>

【干啥的】把聊过的内容直接整理成规格发到任务单里，不再追问你。

【啥时候喊】想法已经聊透了，只差落成一份能干活的文档的时候。

【这么喊】`/to-spec 把刚才聊的整理成规格`

</details>

<details>
<summary><code>/to-tickets</code> · 你手动喊它</summary>

【干啥的】把计划拆成一张张能独立干完的小票，谁等谁都标清楚。

【啥时候喊】规格有了，准备派活或自己一张张干的时候。

【这么喊】`/to-tickets 把这份规格拆成票`

</details>

<details>
<summary><code>/implement</code> · 你手动喊它</summary>

【干啥的】拿着规格或小票直接开干，能用 TDD 的地方先写测试，干完自己审一遍。

【啥时候喊】票已经拆好，轮到真正写代码的时候。

【这么喊】`/implement 干这张票`

</details>

<details>
<summary><code>/implement-spec</code> · 你手动喊它</summary>

【干啥的】整份规格一次干完：所有小票推进到同一条集成分支上收尾。

【啥时候喊】规格和小票都齐了，想一口气全做完的时候。

【这么喊】`/implement-spec 按这份规格全做完`

</details>

<details>
<summary><code>/wayfinder</code> · 你手动喊它</summary>

【干啥的】活儿大到看不到头时，先画张地图，把要拍板的点列成票，一个个解决。

【啥时候喊】一个会话装不下的大项目，路还看不清的时候。

【这么喊】`/wayfinder 这个大项目先帮我摸清路`

</details>

<details>
<summary><code>/retro</code> · 你手动喊它</summary>

【干啥的】复盘一次开发会话，看看环境哪里别扭、规矩哪里该改，免得下次再踩。

【啥时候喊】干完一轮活，觉得 AI 老在同一个地方犯错的时候。

【这么喊】`/retro 复盘一下这周的开发`

</details>

<details>
<summary><code>/prototype</code> · 你或 AI 都能触发</summary>

【干啥的】做个一次性小样回答设计问题：要么验证逻辑顺不顺，要么几个界面版本来回比。

【啥时候喊】拿不准状态怎么设计、界面长啥样，空想没用的时候。

【这么喊】`先做个原型看看这个交互行不行`

</details>

<details>
<summary><code>/diagnosing-bugs</code> · 你或 AI 都能触发</summary>

【干啥的】查硬 bug 和性能退化有固定流程：先复现、再缩小、提假设、验证，不靠猜。

【啥时候喊】东西坏了、报错了、变慢了，而且一眼看不出原因的时候。

【这么喊】`这个 bug 老复现，帮我系统查一下`

</details>

<details>
<summary><code>/research</code> · 你或 AI 都能触发</summary>

【干啥的】派个后台助手去翻一手来源（官方文档、源码），整理成带出处的笔记，你不用盯着。

【啥时候喊】要查 API 事实或调研方案，手头还有别的活的时候。

【这么喊】`帮我调研一下这个方案，写成带出处的笔记`

</details>

<details>
<summary><code>/tdd</code> · 你或 AI 都能触发</summary>

【干啥的】先写个会失败的测试，再写代码让它过，然后收拾干净，一小步一小步来。

【啥时候喊】做新功能或修 bug，想先有测试兜底的时候。

【这么喊】`用 TDD 做这个功能`

</details>

<details>
<summary><code>/domain-modeling</code> · 你或 AI 都能触发</summary>

【干啥的】把项目概念和叫法捋顺，同一个东西别有三个名字，顺手维护词典和决策记录。

【啥时候喊】聊术语聊得鸡同鸭讲，或要改词典、记重要决定的时候。

【这么喊】`帮我把这几个概念的定义对齐`

</details>

<details>
<summary><code>/codebase-design</code> · 你或 AI 都能触发</summary>

【干啥的】教它把模块做深：外面接口简单，里面把复杂事包住，还好测。

【啥时候喊】设计新模块、纠结接口怎么定、接缝放哪的时候。

【这么喊】`这个模块该怎么拆才不烂`

</details>

<details>
<summary><code>/code-review</code> · 你或 AI 都能触发</summary>

【干啥的】审改动分两路并行：一条看合不合仓库规范，一条看做的是不是你要的。

【啥时候喊】分支或 PR 写完了，想认真审一遍再合的时候。

【这么喊】`审一下这次改动`

</details>

<details>
<summary><code>/pr</code> · 你或 AI 都能触发</summary>

【干啥的】按模板写 PR 说明：改了啥、前后对比、合并风险，让人一眼看懂。

【啥时候喊】要提 PR，说明不知道怎么写才清楚的时候。

【这么喊】`帮我写这个 PR 的说明`

</details>

<details>
<summary><code>/wizard</code> · 你或 AI 都能触发</summary>

【干啥的】生成个交互向导，一步步带你做只能人来做的事：开账号、填密钥、点后台。

【啥时候喊】配 CI 密钥、开通第三方服务这种 AI 代替不了的步骤。

【这么喊】`给我个向导，带我把 CI 密钥配好`

</details>

</details>

<details>
<summary><b>日常效率 productivity</b>（不写代码也用得上，7 个）</summary>

<details>
<summary><code>/grill-me</code> · 你手动喊它</summary>

【干啥的】不写代码也能用：有个计划或想法，先被盘问到每个角落都想清楚。

【啥时候喊】做决定前想把自己问透，怕有盲区的时候。

【这么喊】`/grill-me 我想做个新产品，你盘问我`

</details>

<details>
<summary><code>/handoff</code> · 你手动喊它</summary>

【干啥的】把当前对话压成交接文档，存到临时目录，下一个会话接着干不丢事。

【啥时候喊】聊到一半要换会话或换人接手的时候。

【这么喊】`/handoff 整理一份交接`

</details>

<details>
<summary><code>/teach</code> · 你手动喊它</summary>

【干啥的】分多次慢慢教你一个新东西，当前文件夹就是练习本，进度都记着。

【啥时候喊】想系统学个概念或技能，不是一次问完的时候。

【这么喊】`/teach 教我 Rust 基础`

</details>

<details>
<summary><code>/to-questionnaire</code> · 你手动喊它</summary>

【干啥的】你拍不了的决定做成问卷，交给能拍板的人慢慢填。

【啥时候喊】关键信息在别人手里，对方又没空开会的时候。

【这么喊】`/to-questionnaire 把这个决定做成问卷`

</details>

<details>
<summary><code>/wait-what</code> · 你手动喊它</summary>

【干啥的】它说的话你没听懂，敲这个，它用大白话和你熟悉的叫法重新讲。

【啥时候喊】上一条回复看懵了的时候。

【这么喊】`/wait-what`

</details>

<details>
<summary><code>/grilling</code> · 你或 AI 都能触发</summary>

【干啥的】盘问的底层本事：按决策树一轮轮问，直到真想清楚。好几个技能都靠它。

【啥时候喊】想直接让它把需求或计划问透的时候。

【这么喊】`先盘问我，把需求问透`

</details>

<details>
<summary><code>/writing-for-agents</code> · 你或 AI 都能触发</summary>

【干啥的】给 AI 写文档的门道：技能说明、项目规则怎么写，它才真看得懂、照着做。

【啥时候喊】写或改技能说明、AGENTS.md 这类给 AI 看的文件时。

【这么喊】`帮我把这份技能说明改得让 AI 看得懂`

</details>

</details>

<details>
<summary><b>杂项 misc</b>（顺手的小工具，3 个，不在推荐名单里）</summary>

<details>
<summary><code>/git-guardrails-claude-code</code> · 看情况</summary>

【干啥的】不在推荐名单。给 Claude Code 加钩子，push、reset --hard 这类危险 git 操作先拦下。

【啥时候喊】怕 AI 手滑把仓库搞坏，想加道护栏的时候。

【这么喊】`给这个项目加上 git 护栏`

</details>

<details>
<summary><code>/migrate-to-shoehorn</code> · 看情况</summary>

【干啥的】不在推荐名单。把测试里的 as 类型硬转换成 shoehorn，部分测试数据也类型安全。

【啥时候喊】测试里 as 断言太多，想清理的时候。

【这么喊】`把测试里的 as 断言迁到 shoehorn`

</details>

<details>
<summary><code>/scaffold-exercises</code> · 看情况</summary>

【干啥的】不在推荐名单。搭练习题目录：章节、题目、答案、讲解，结构能过检查。

【啥时候喊】要做一套课程练习题的时候。

【这么喊】`帮我搭一套练习题结构`

</details>

</details>

<details>
<summary><b>还没做完 in-progress</b>（实验中的 9 个，先看看，别当正式的用）</summary>

<details>
<summary><code>/chief-of-staff</code> · 看情况</summary>

【干啥的】还没做完。想当参谋长：活儿派给子助手干，学到的东西记进带日期的笔记，下个会话接着用。

【啥时候喊】先看看思路，别当正式的用。

【这么喊】`（未完成，先别用）`

</details>

<details>
<summary><code>/claude-handoff</code> · 看情况</summary>

【干啥的】还没做完。写交接摘要，直接拉起一个后台新会话接着干。

【啥时候喊】先看看思路，别当正式的用。

【这么喊】`（未完成，先别用）`

</details>

<details>
<summary><code>/loop-me</code> · 看情况</summary>

【干啥的】还没做完。盘问你想建的工作流，产出循环任务的规格。

【啥时候喊】先看看思路，别当正式的用。

【这么喊】`（未完成，先别用）`

</details>

<details>
<summary><code>/perfect-docs</code> · 看情况</summary>

【干啥的】还没做完。拿一套标准量文档站：快速上手、教程、指南、参考各就各位，例子都对过源码。

【啥时候喊】先看看思路，别当正式的用。

【这么喊】`（未完成，先别用）`

</details>

<details>
<summary><code>/setup-ts-deep-modules</code> · 看情况</summary>

【干啥的】还没做完。给 TypeScript 仓库装依赖检查，让每个包只从入口文件进出，内部藏好。

【啥时候喊】先看看思路，别当正式的用。

【这么喊】`（未完成，先别用）`

</details>

<details>
<summary><code>/software-factory</code> · 看情况</summary>

【干啥的】还没做完。设计软件工厂的共同语言：哪些任务、哪些服务、怎么把票变成合并的代码。

【啥时候喊】先看看思路，别当正式的用。

【这么喊】`（未完成，先别用）`

</details>

<details>
<summary><code>/writing-beats</code> · 看情况</summary>

【干啥的】还没做完。素材已经有了，把它排成一串节奏点，拼成一篇文章。

【啥时候喊】先看看思路，别当正式的用。

【这么喊】`（未完成，先别用）`

</details>

<details>
<summary><code>/writing-fragments</code> · 看情况</summary>

【干啥的】还没做完。先不管结构，盘问你挖出一堆零碎素材。

【啥时候喊】先看看思路，别当正式的用。

【这么喊】`（未完成，先别用）`

</details>

<details>
<summary><code>/writing-shape</code> · 看情况</summary>

【干啥的】还没做完。素材通读一遍，先定文章形状，再一段段填。

【啥时候喊】先看看思路，别当正式的用。

【这么喊】`（未完成，先别用）`

</details>

</details>

## 这个仓库里都有啥（点开看）

<details>
<summary><code>skills/engineering/</code></summary>

【里面是啥】写代码用的 20 个技能，每个一个文件夹，里面是 SKILL.md 说明。

【要不要动】想改某个技能的规矩就改对应文件；其余别乱动。

</details>

<details>
<summary><code>skills/productivity/</code></summary>

【里面是啥】不写代码也用得上的 7 个技能，盘问、交接、教学这些。

【要不要动】同上，改规矩改文件就行。

</details>

<details>
<summary><code>skills/misc/</code></summary>

【里面是啥】顺手小工具 3 个，不在推荐名单，插件里也不带。

【要不要动】用得上就单独拷，不用管它。

</details>

<details>
<summary><code>skills/in-progress/</code></summary>

【里面是啥】还没做完的 9 个实验技能，公开是想听反馈，插件里不带。

【要不要动】看看就行，别当正式的用。

</details>

<details>
<summary><code>docs/</code></summary>

【里面是啥】给人看的技能说明页，还有动效页 index.html 就在这里面。

【要不要动】想改动效页改 index.html；说明页跟着技能走。

</details>

<details>
<summary><code>assets/</code></summary>

【里面是啥】README 上的动画和徽章图片：横幅、打字机、分类条、分隔线。

【要不要动】不用动，删了门面就没动画了。

</details>

<details>
<summary><code>.claude-plugin/</code></summary>

【里面是啥】插件清单，告诉 Claude Code 哪些技能打包进插件、叫什么名。

【要不要动】加减推荐技能时才需要改这里。

</details>

<details>
<summary><code>scripts/</code></summary>

【里面是啥】维护脚本：查技能格式、把技能链接到本机、同步版本号。

【要不要动】平时不用跑，改完技能结构再说。

</details>

<details>
<summary><code>.agents/</code></summary>

【里面是啥】仓库自己的规矩和记录：安装说明、调用方式、几个重要决定。

【要不要动】不用动，是给维护这个仓库的 AI 看的。

</details>

<details>
<summary><code>.github/</code></summary>

【里面是啥】GitHub 的 issue 模板，别人提问题时套格式用。

【要不要动】不用动。

</details>

<details>
<summary><code>README.md</code></summary>

【里面是啥】就是你现在看的这一页，仓库门面。

【要不要动】想改介绍和批注就改它。

</details>

<details>
<summary><code>LICENSE</code></summary>

【里面是啥】MIT 许可证，说明这套东西能随便用、改、发。

【要不要动】别删，留着它别人用着才踏实。

</details>

<details>
<summary><code>AGENTS.md</code></summary>

【里面是啥】给 AI 看的仓库规矩：技能怎么分组、改东西要注意啥。

【要不要动】不用动，除非规矩变了。

</details>

<details>
<summary><code>GLOSSARY.md</code></summary>

【里面是啥】项目词典，统一叫法，省得 AI 和你鸡同鸭讲。

【要不要动】有新概念就往里加。

</details>

<details>
<summary><code>package.json</code></summary>

【里面是啥】版本号和维护命令，插件版本跟它对齐。

【要不要动】发新版时改版本号，平时不用动。

</details>


<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## 说句实在的

- engineering 和 productivity 是正经能用的；misc 是顺手小工具；in-progress 还没做完，看看就行，别指望它。
- 这套东西默认你有地方放任务单、愿意把项目叫法记下来。不想搞这么全，就挑几个顺手的单独用，grill-me、handoff、tdd、code-review 先试这四个。
