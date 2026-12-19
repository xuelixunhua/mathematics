# 数学知识库

数学资料统一维护在这里。新增书籍或笔记时更新 README.md 中相应入口，使用相对链接。

- 书籍/ 保存第一层原始资料。原书、译本、全文 Markdown、插图、配套代码和数据保持相对位置。保留来源和使用许可，默认不上传原书和配套资料。
- 读书笔记/ 按书名组织，数学史读物、课程和讲义笔记也放在这里。单篇直接用书名，分章时另建同名目录。笔记与全文分开维护。
- 数学.md 是跨书的主笔记。先完成单书笔记，明确要求综合时再按概念融入主笔记。数学学习路线.md 负责学习次序，已有专题继续在原文件维护。书籍按书名归档，中英文版本同放，新增版本更新书籍/README.md。正文插图统一放在 image/ 下的同名目录。

## 单书笔记

数学教材写作和复核先使用 book-research-notes 的 references/math-reading-notes.md。用原书章节核查覆盖，用概念依赖安排正文。检查读者能否独立重建推理、复算例题、在条件变化时调整方法。

用概念之间的关系安排标题，先说明本节解决的问题及它在全章的位置。关键定义单列，加粗中文名并附英文术语，逐项说清必要条件和适用范围。公式前交代动机和符号，从具体问题推到简写，再解释如何使用和检查结果。例题写出条件、步骤、理由和结论。读者只看笔记也能理解，避免孤立的例号和 page=N 链接。Typora 行内公式用 $...$，独立公式用 $$...$$。

## 笔记导出

- 读书笔记按来源保留例题、原有摘录和代码。根目录的统计学、机器学习、数据分析与挖掘、时间序列预测分别解决推断、泛化、数据处理与预测验证。数学定义和推导优先链接数学.md 的对应章节，避免复制整套基础知识。
- 复用 book-research-notes 的数学教材笔记方法与导出规则。当前导出数学主笔记、线性优化导论、时间序列预测和读书笔记/预测——方法与实践.md。第三版分章稿供对照原书，不单独导出。
- 在同步盘的 book 目录运行 python tools/export_math_notes.py "../知识类/数学" "tmp/pdfs/math-notes-check"。使用 python_file/css/themes/founder-editorial.css 与本地 KaTeX。首屏放可跳转目录并标明页码，检查公式、书签、标题、表格与跨页效果，抽看输出后再发布至书籍/笔记导出。新增导出须同步更新脚本清单和书架。
- 同书重排版须核验内容等价、原始引用与独有信息，按 book/skills/book-reader-markdown 的原件取舍规则执行。可读 OCR 版不能直接替代原件。

## 鸢尾花书的代码与数学笔记

七册配套项目位于书籍/鸢尾花书/ 下的 Book1 至 Book7 目录。

各书的章节代码独立，数据通常与脚本同目录。按目标书/章节定位 `BookX_ChYY_Python_Codes/`；脚本通常为 `BkX_ChYY_ZZ.py`，Book 2 的交互示例可使用 Streamlit。执行前核对当前文件与依赖，不把某个示例当作完整构建入口。

数学主题笔记维护采用下面的内容合同；普通代码运行无需先阅读其他书的材料。

## Mathematical topic notes

- Start from one concrete discipline, topic, or real problem. Do not turn a topic note into a model-generated general philosophy or a catalogue of unrelated mathematical knowledge.
- Before drafting, audit the existing local notes, chapter notes, extracted sources, formulas, and user-provided judgments. Build the topic from that evidence. If the available sources do not support an expansion, keep the boundary explicit instead of filling it from general model knowledge.
- Use three lenses while reasoning about a mathematical topic:
  1. **思想与本质**：这个专题怎样抽象现实，核心对象和关系是什么，哪些结构可解释或可预测，边界在哪里。
  2. **概念与工具**：核心概念、指标、公式和方法分别描述什么，它们怎样联动，如何诊断误用。
  3. **场景与使用**：什么可观察事实提示调用这些工具，怎样验证，如何形成可复用模板。
- The three lenses are an internal reasoning guide, not mandatory top-level headings and not an independent body of generic mathematical content. Final structure must follow the topic's own mechanism and reading path.
- Distinguish local-source content, user-supplied synthesis, and any additional research. New terminology should preserve the exact source name where it improves discoverability, such as `acf1`, `spikiness`, `stl_e_acf1`, and `spectral entropy`.
- When a long-lived discipline note is intended to absorb multiple books and act as a lookup dictionary, organize it into two reader layers: first establish the discipline's essence, decision logic, normal workflow, and concepts required by that workflow; then group methods by the real problem or system function they address. Use concise, professional headings that name the concept or functional module. Put the concept's essence and explanatory judgment in the body, and keep industry-specific examples below a general category rather than using them as category names. Do not create top-level chapters merely to preserve an earlier writing framework.
- In the dictionary layer, give each substantial concept one durable home regardless of source. Front-load a compact qualitative summary covering essence, problem, operating basis, current use, and limitations; then explain formulas, parameters, mechanics, and submodels. The empirical fact a model exploits and the assumption that it will persist are conceptually distinct, but may be combined as “operating basis” when this makes a reader-facing entry more compact. Do not postpone first-use judgment and failure boundaries to the end of the entry.
- Treat a baseline as a role relative to one forecasting task and comparison, not as a fixed family of simple models. In a forecasting note, baseline is a system-wide functional layer parallel to observation, processing, modeling, and validation rather than a child of one model family. A simple rule, ETS, ARIMA, Prophet, or another method may be a baseline when it represents the relevant capability threshold; compare all candidates under the same data cutoff, horizon, and loss definition.
- Do not add an exhaustive quick-query table merely to make a note look like a dictionary. Add navigation only when its scope and maintenance rule are explicit; otherwise let reader-facing problem categories and stable concept homes provide the lookup path.
- Keep source-specific book notes as the detailed evidence and derivation layer. The cross-source discipline note should be sufficient for identification and first judgment, then route readers to the relevant source note for full examples, proofs, model variants, and implementation detail.
