# 雅思高频词闪卡 · IELTS flash cards

一个纯静态的雅思词汇闪卡页面：约 5,500 个词，由几份开源词表交叉审核后选出，按重要程度分成 A、B、C 三级。

- 先看英文单词，点卡片翻面，再选“不知道”“模糊”或“认识”。
- 每次选择都会按 FSRS 间隔复习公式排下次复习时间。学新词和复习是分开的两个入口，到期的词可以先攒着，不会挡住新词。
- 收录规则、每个词的得分，以及被筛掉的 3,000 多个词和筛掉的理由，都可以在页面里查到。
- 学习进度只存在浏览器的 localStorage 里，不上传到任何地方。

A static IELTS vocabulary flash card page. About 5,500 words were chosen by cross-checking several open word lists. Tap the card to turn it over, then mark it 不知道 / 模糊 / 认识; each answer is scheduled with the open FSRS spaced-repetition formulas. Progress stays in your browser's localStorage.

这不是官方雅思词表，与雅思主办方无关。Not an official IELTS list and not affiliated with the IELTS partners.

## 文件 Files

| 文件 | 内容 |
| --- | --- |
| `index.html` | 页面本身，样式和脚本都在里面 |
| `words.json` | 通过审核的词，包括释义、例句、音标、搭配、等级和得分 |
| `rejected.json` | 被筛掉的词和筛掉的原因 |
| `stats.json` | 审核统计 |
| `fonts/` | Gentium Book Plus 字体（woff2） |
| `licenses/` | 各数据来源的许可文本 |

## 来源与许可 Sources and licenses

本仓库里的词库数据是对下面几份开源数据做过筛选、打分和格式转换之后的结果。

- **词光 Word Atlas** — 释义、例句、音标、CEFR 等级、话题和搭配。数据集 © Word Atlas contributors（词光），[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。原项目：https://github.com/designfuchen/word-atlas 。原项目说明这些内容由 AI 生成、经过自动校验，没有逐条人工审校。本仓库做过的改动：筛选词条、合并其他来源、打分分级、改成紧凑的 JSON 格式。许可原文见 `licenses/word-atlas-CC-BY-4.0.md`。
- **ECDICT** — 雅思标签、语料库（COCA、BNC）词频排名、中考和四级标签，以及部分词的音标和释义。© 2025 Linwei，MIT License。原项目：https://github.com/skywind3000/ECDICT 。许可原文见 `licenses/ECDICT-MIT.txt`。
- **雅思词汇通 ielts-vocab-cloudflare** — 只用了剑桥雅思真题和机经语料里每个词的出现次数，没有用真题原文。© 2026 雅思词汇通，MIT License。原项目：https://github.com/chunsi-w/ielts-vocab-cloudflare 。许可原文见 `licenses/ielts-vocab-cloudflare-MIT.txt`。
- **Academic Word List** — Averil Coxhead (2000), *A New Academic Word List*, TESOL Quarterly 34(2)。这里只用了词头、子表编号和词族。
- **Gentium Book Plus 字体** — © SIL International，[SIL Open Font License 1.1](https://openfontlicense.org)。

FSRS 间隔复习算法是按 open-spaced-repetition 项目公开的 FSRS-5 公式和默认参数在页面里自己实现的，没有复制它的代码。

## 本地运行 Run locally

页面要用 `fetch` 读取 JSON，所以需要通过一个本地服务器打开，比如：

```
python3 -m http.server 8000
```

然后打开 http://localhost:8000 。
