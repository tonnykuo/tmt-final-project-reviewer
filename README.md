# 《管理與科技專題》期末專題審稿教練

這是國立清華大學科技管理學院學士班《管理與科技專題》的期末專題審稿工具。裝進你常用的 AI 之後，它會依課程的 Checklist 與評分規準表，檢查你們小組的論文草稿與海報。

適用學期：115 學年度第 1 學期　｜　版本：v1.0（2026-12-17）

## 可以幫你們做什麼

| 你這樣說 | AI 會做的事 |
|---|---|
| 「幫我們對 Checklist」 | 逐項檢查 A–G 共 75 項，每個「通過」都附草稿原句，最後整理成檢核結果彙整表 |
| 「用規準表幫我們評分」 | 七個面向各給等級與分數區間，引用草稿原句當依據，說明距離上一級還差什麼 |
| 「幫我們看海報」「模擬評審提問」 | 依海報規準審研究設計與版面；扮演不同領域的評審，一次問一題，練習回應提問 |
| 「這則評語是什麼意思」 | 對應到問題診斷表，告訴你問題出在哪裡、要回頭看哪一份學習單、修訂從哪一步開始 |

量化、質性、混合方法、法學研究四種路線都適用。

## 不會幫你們做的事

- **不代寫。** 研究問題、研究缺口、假設推論、理論貢獻、結論、文獻清單，它都不會替你們寫。規準表面向七要求這些由小組自己提出，海報展的評審也會當場問。
- **不保證文獻是真的。** AI 沒有打開原文就無法確認一筆文獻存在。它會挑出要優先查核的引註，但查核還是得由你們自己打開 PDF 逐筆確認。
- **不是正式成績。** AI 審稿意見是練習用的，可能誤判。正式成績以授課教師與評審的評分為準。課程的做法是：拿到 AI 的意見後，小組逐條判斷哪些成立、哪些是誤判。

## 使用前請先做兩件事

1. **去識別化。** 訪談錄音、逐字稿、受訪者與企業的個資不要上傳到 AI。課程規定，個資外流的作業得重新評分或不予計分。
2. **記錄使用情形。** 用這個工具也算使用 AI，要寫進論文附錄的「AI使用聲明」：用了什麼工具、用在哪個階段、怎麼查核它的意見。

## 下載

| 語言 | 檔案 | 給誰用 |
|---|---|---|
| 中文 | [`dist/tmt-final-project-reviewer.zip`](https://github.com/tonnykuo/tmt-final-project-reviewer/raw/main/dist/tmt-final-project-reviewer.zip) | 支援 Skills 的 AI（Claude、ChatGPT 的 Skills 功能、Codex、Gemini CLI 等） |
| 中文 | [`prompt/tmt-final-project-reviewer-prompt.md`](https://github.com/tonnykuo/tmt-final-project-reviewer/raw/main/prompt/tmt-final-project-reviewer-prompt.md) | 其他所有 AI（單一檔案，上傳或貼上即可） |
| English | [`dist/tmt-final-project-reviewer-en.zip`](https://github.com/tonnykuo/tmt-final-project-reviewer/raw/main/dist/tmt-final-project-reviewer-en.zip) | 同上，英文版 skill |
| English | [`prompt/tmt-final-project-reviewer-prompt-en.md`](https://github.com/tonnykuo/tmt-final-project-reviewer/raw/main/prompt/tmt-final-project-reviewer-prompt-en.md) | 同上，英文單檔版 |

不確定自己的 AI 支不支援 Skills，就用單檔版，兩個版本的內容相同。

論文用英文寫，或你習慣用英文和 AI 討論，就下載英文版。英文版的 Checklist 與規準表是翻譯，和中文版有出入時以課堂發下的中文版為準。下面的安裝步驟兩種語言都一樣，只是檔名多了 `-en`。

## 安裝

各家 AI 的選單位置常常改版，下面的步驟若和你看到的畫面不同，以官方說明為準。

### Claude（網頁版、桌面版）

1. 到設定確認已開啟程式碼執行與檔案建立功能。
2. 進入 Customize → Skills，按「+」→ Create skill → Upload a skill。
3. 上傳 `tmt-final-project-reviewer.zip`（不要解壓縮）。
4. 開新對話，貼上草稿並說「請用管理與科技專題的規準表幫我們審稿」。

官方說明：<https://support.claude.com/en/articles/12512180-use-skills-in-claude>

### ChatGPT

ChatGPT 不是每個方案都有 Skills 功能。側邊欄有 Plugins → Skills 的話，選 Add → Upload from your computer，上傳同一個 zip。找不到這個選項就改用下面的單檔版。

官方說明：<https://help.openai.com/en/articles/20001066-skills-in-chatgpt>

### Claude Code、Codex CLI、Gemini CLI 等指令列工具

這個 skill 採用 Agent Skills 開放格式（<https://agentskills.io>）。把 `skills/tmt-final-project-reviewer/` 整個資料夾放進工具的 skills 目錄，例如 Claude Code 是 `~/.claude/skills/`。其他工具放哪裡，請查各自的文件。

### 其他 AI（Gemini、Copilot、沒有 Skills 功能的 ChatGPT 等）：單檔版

1. 下載 `tmt-final-project-reviewer-prompt.md`。
2. 開一個新對話，上傳這個檔案，並輸入：「請依這份檔案擔任我們的審稿教練。」
3. 接著上傳或貼上你們的草稿。

常用的話，可以把這個檔案放進 Gemini 的 Gem、ChatGPT 的 Project 或自訂 GPT 的知識檔案，就不用每次重新上傳。

## 怎麼問

```
這是我們第 3 組的論文草稿（量化研究）。請用 Checklist 逐項檢查，整理出檢核結果彙整表。
```

```
請當審稿人，用評分規準表為七個面向各給等級，並引用草稿原句作為依據。
```

```
這是我們的海報。請先依海報規準審一次，然後模擬三位不同領域的評審，一次問我們一題。
```

```
同儕互評有人寫「假設是怎麼來的？」，這是什麼意思？我們要從哪裡改起？
```

## 檔案結構

```
skills/tmt-final-project-reviewer/
├── SKILL.md                  審稿流程與原則
└── references/
    ├── checklist.md          論文 Checklist A–G
    ├── paper-rubric.md       論文評分規準（含法學組）
    ├── poster-rubric.md      海報展示評分規準
    ├── diagnosis.md          問題診斷表
    └── course-info.md        作業規範、期限、違規處理（每學期更新這一份）
skills/tmt-final-project-reviewer-en/   英文版，結構相同
dist/                         打包好的 zip（中、英各一）
prompt/                       單檔版（中、英各一）
tools/                        維護用的產生腳本
```

## 給維護者

規準表改版時：

1. 用 pandoc 把新版 docx 轉成 Markdown：`pandoc 規準表.docx -t gfm --wrap=none -o rubric.md`
2. 重新產生 references：`python3 tools/gen_refs.py rubric.md skills/tmt-final-project-reviewer/references`
3. 重新打包 zip 與單檔版：`python3 tools/build_dist.py`

只改日期與週次時，直接編輯 `references/course-info.md`，再跑第 3 步。

英文版是人工翻譯，第 2 步不會更新它。中文規準改了之後，要同步修改 `skills/tmt-final-project-reviewer-en/` 裡對應的檔案，再跑第 3 步。

## 來源與致謝

Checklist 與評分規準表由授課教師郭孟倫依上課講義、歷年常見問題與方法論經典著作編製，Claude Opus 5.5 協助整理；法學部分由李淙源老師提供修訂意見。評分規準的部分要點整合自 Whalen, S., *Rubric from Contemporary Health Issues Research Paper*。

## 使用範圍

本工具供《管理與科技專題》修課同學學習使用。轉載或改作請先聯絡授課教師。

---

## English

A rubric-based review coach for the final research paper and poster of the NTHU course "Management and Technology Project" (管理與科技專題). It audits a draft against the course Checklist, assigns a level and score range for each rubric dimension with verbatim quotes as evidence, maps reviewer comments to the course worksheets, and runs mock poster Q&A.

It does not write any part of the paper, it cannot verify that a reference exists, and its scores are for practice only. The formal grade is the one given by the instructor and reviewers.

**Download the English version**

- Skill (for Claude, ChatGPT Skills, Codex, Gemini CLI, and other tools that support Agent Skills): [`dist/tmt-final-project-reviewer-en.zip`](https://github.com/tonnykuo/tmt-final-project-reviewer/raw/main/dist/tmt-final-project-reviewer-en.zip)
- Single file (for any other AI chat): [`prompt/tmt-final-project-reviewer-prompt-en.md`](https://github.com/tonnykuo/tmt-final-project-reviewer/raw/main/prompt/tmt-final-project-reviewer-prompt-en.md)

**Quick start with the single file**

1. Open a new chat and upload the file.
2. Type: "Please act as our review coach following this file."
3. Paste or upload your draft or poster.

**Before you use it**

- Remove interview recordings, transcripts, and any personal data of interviewees or companies before uploading.
- Using this tool counts as AI use. Record it in the appendix "AI Use Statement" (AI使用聲明) of your paper.
- The English Checklist and rubric are translations. Where they differ from the Chinese versions handed out in class, the Chinese versions apply.
- The length requirement is stated in Chinese characters (字). If you write in English, confirm the required word count with the instructor.
