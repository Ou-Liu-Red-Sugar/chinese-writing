# 中文写作 · Chinese Writing

**2.15.0-dev** 区分了写词条和改摘录。写[逆映射词条](references/reference-reading.md#概念词条)时，怎样让读者看出为什么既要单射又要满射？单独改[一则图注](references/reference-reading.md#解释与署名)，怎样让读者看懂矩阵的迹为什么画成圆圈？

| 手头的任务 | 从哪里开始 |
|---|---|
| 写教材、学习笔记或技术说明 | [开篇](references/openings.md)与[篇章编排](references/composition.md)安排材料、草图、解释次序和详略 |
| 修改句子和前后文 | [句子组成](references/sentence-construction.md)核承接、搭配与标点，借[校准材料](assets/sentence-calibration.md)对照实际修改 |
| 精简研究报告 | [限定与防御性措辞](references/qualification.md)区分必要条件和重复提醒 |
| 新写或改写 Wiki 词条 | [概念词条](references/reference-reading.md#概念词条)与[写作流程](references/workflow.md)安排引言、定义、例子和图。检查[定义和命名](references/sentence-construction.md#定义和命名)的中文写法 |
| 只校订图注、查询记录或给 Agent 的摘录 | [词条与摘录](references/reference-reading.md)核项目用语、单独引用和来源 |
| 校准行文与标点 | [五篇真实样文](references/punctuation-profiles.md)保留取样范围、测量和句群细读 |

## 开始使用

安装好 Node.js（当前 `skills` CLI 要求 22.20.0 或更高版本，含 npm / npx）和 Git 后，在终端运行：

```sh
npx skills add Ou-Liu-Red-Sugar/chinese-writing
```

按提示选择写作助手和安装范围。仓库根目录的 [SKILL.md](SKILL.md) 就是安装入口，参考方法、模板和示例会随 skill 一起安装，无需逐个下载。命令与选项见 [skills CLI 文档](https://github.com/vercel-labs/skills#install-a-skill)。

要直接安装到 Codex 的全局 skills 目录，运行：

```sh
npx skills add Ou-Liu-Red-Sugar/chinese-writing --skill chinese-writing --agent codex --global
```

去掉 `--global` 即安装到当前项目。只查看可安装的 skill 而不安装，可运行：

```sh
npx skills add Ou-Liu-Red-Sugar/chinese-writing --list
```

也可以用 Git 手动安装到 Codex 的 skills 目录：

macOS / Linux：

```sh
skills_dir="${CODEX_HOME:-$HOME/.codex}/skills"
mkdir -p "$skills_dir"
git clone https://github.com/Ou-Liu-Red-Sugar/chinese-writing.git "$skills_dir/chinese-writing"
```

Windows PowerShell：

```powershell
$skillsDirectory = if ($env:CODEX_HOME) {
    Join-Path $env:CODEX_HOME 'skills'
} else {
    Join-Path $env:USERPROFILE '.codex/skills'
}
New-Item -ItemType Directory -Path $skillsDirectory -Force | Out-Null
git clone https://github.com/Ou-Liu-Red-Sugar/chinese-writing.git (Join-Path $skillsDirectory 'chinese-writing')
```

目标目录已经存在时，先保存原有修改，再按自己的安装方式更新。`git clone` 不会覆盖现有目录。其他写作助手也可以直接读取 [SKILL.md](SKILL.md) 和所需参考文件；本仓库不包含模型服务或 Chat 连接程序。

安装后，在 Codex 中调用：

```text
使用 $chinese-writing，写一篇面向已有基本概率知识读者的中文词条。
先保存第0版思想安排，再形成第1版段落与句群骨架；
按专项反馈修订后生成正文，并保留实际草图、审读和修改入口。
```

如果只改一段速查资料，可以直接说明读者拿到的是什么。

```text
使用 $chinese-writing 修订这条图注。读者会从搜索结果直接打开图。
沿用这份讲义的记号，把图上两端为什么能接起来讲清楚，保留出处。
```

## 写作流程

| 阶段 | 实际产物 | 本阶段的工作 |
|---|---|---|
| 第0版 | 思想图、表格或文字安排 | 说明要建立哪些认识，以及用什么材料、实例或推导体现 |
| 第1版 | 段落与句群骨架 | 使用章节、详略和句子组成方法，写定承接对象、必要解释、实际衔接与标点；中间内容暂留明确占位 |
| 后续草图 | 实际修订及两类原始反馈 | 文字角色先核语言组织；具体内容具备后，专业角色核实际主张与输入，未填内容不提前核算 |
| 最终骨架 | 文字定稿、验收与局部填充范围 | 专业意见处理后由文字角色决定最后措辞、详略和表达精度，Lead核结果，填充者不再作组织决定 |
| 成稿 | 正文与可查过程 | 补入局部文字并完成必要核对，由文字角色最后通读，交付实际草图和修订入口 |

修改次数由问题决定。多篇请求逐篇完成，同一篇内部可分工查资料或审读，前篇定稿后再启动下一篇草图；用户监督的单篇实验按指定阶段交回。完整文本复制成几个文件不能充当草图过程，算术正确、文件一致和高评分也不能替代中文审读。详细执行与阶段边界见 [workflow](references/workflow.md)。

## 方法与模板

| 需要做的事 | 入口 |
|---|---|
| 组织篇章、章节、材料及详略 | [编排与句法](references/composition.md) |
| 承接标题、选择入口、点题与扣题 | [开篇方法与示例](references/openings.md) |
| 组织主干、语序、复句及实际停顿 | [句子组成](references/sentence-construction.md) |
| 在第1版调用方法，并安排后续专项 | [方法调用与专项检查](references/specialist-checks.md) |
| 删去防御性表态，保留必要条件 | [限定与防御性措辞](references/qualification.md) |
| 写精简研究报告 | [报告模板](assets/concise-report.md) |
| 保存真实草图与修改 | [分阶段草图工作页](assets/article-sketch.md) |
| 让 Chat 或其他 Agent 协助 | [协作方式](references/chat-collaboration.md)、[交接模板](assets/chat-handoff.md) |
| 查看默认表达偏好 | [写作原则](docs/style-guide.md) |
| 核查方法的文献来源 | [文献与采用范围](references/literature.md) |

文体按任务选择：教材展开定义、实例和推导；研究报告把结果、依据与影响采用的条件直接相接；参考记录服务查询。用户和所在项目的明确要求优先。

## 示例

[独立性与不相关](examples/independence-correlation/article.md)展示一次实际写作过程，包括思想安排、段落骨架、专项原始反馈、修订和最终填充。阅读入口及文件对应见[示例说明](examples/independence-correlation/README.md)。该数学教学示例引用并改编了外部课程材料，目录内单独标明授权。

[句子组织校准材料](assets/sentence-calibration.md)保留创作者的组句示范，以及 Blog 中漏写转折、解释跳步、过度前置对象和连接词后习惯停顿的失败片段，以及对过度省略连接词的纠偏。原话、历史改法和当前采用分析分别标明，便于对照。

## Benchmarks

[公开题库](assets/benchmark-cases.json)有 **22 道题、66 道理解题**，涵盖句序、主干与承担者、标点辖域、详略、数学推导、报告精简、证据身份、必要限定和参考结构。`CW-19` 与 `CW-20` 检查单独查阅的效果。`CW-21` 用商集上的映射检验条件的来由与交换图的位置，`CW-22` 用平均成交单价检验从算例到一般公式的过渡。

每题分为 `writer_packet` 与 `reviewer_key`：作者取得题目材料；文字首判取得稿件、读者先修与任务，不接收作者意图或答案；专业审查在内容具备后取得判别依据；独立读者只取得成稿、先修与问题。流程遵守、文本质量、读者任务表现和用户认可分别记录。已公开或已见的材料不称为未见测试；仓库没有发布跨模型排名或经过统计验证的通过阈值。使用方式见[校准方法](references/benchmarks.md)和[结果模板](assets/benchmark-report.md)。

## 验证与贡献

只需 Python 3.10 或更高版本，无第三方依赖：

```sh
python tools/validate.py
```

检查覆盖 skill 元数据、本地链接、题库结构和可能误带的本机路径/凭证形态；它不判断文章是否写得好。GitHub Actions 在推送和 pull request 时运行同一检查，并用 `skills` CLI 将当前仓库安装到临时项目，再检查安装后的文件与引用。修改方法或增加案例时，保留可重建的具体依据和真实测试身份，见 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 授权

原创 skill、方法、模板、题库与工具采用 [MIT License](LICENSE)。外部文献链接及第三方内容保留其原有权利；`examples/independence-correlation/` 的课程改编示例按 CC BY-NC-SA 4.0 单独标注，详见 [第三方与示例说明](THIRD_PARTY_NOTICES.md)。仓库不附带第三方书籍、论文全文或模型服务。
