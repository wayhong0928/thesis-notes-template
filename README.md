繁體中文 | [English](README.en.md)

# thesis-notes-template

給碩士生用的 Obsidian 論文筆記庫範本：五種筆記的模板、文獻筆記的填寫規則、一張文獻矩陣表，和可以直接貼給 AI 的 prompt（安裝一段、工作六段）。下載解壓縮，用 Obsidian 打開就能用。

Prompt 只是文字，不綁特定 AI 工具，repo 裡也沒有任何 AI 工具的設定檔。目前用 Claude Code 和 Codex 測過部分段落，網頁版、Mac 和從零安裝還沒測；哪幾段測過、怎麼測的，見論文指南[範本說明頁](https://wayhong0928.github.io/mis-thesis-guide/pages/thesis-notes-template.html)的「這些提示詞測過哪些」。

五種筆記長什麼樣，還有從安裝到論證健檢的八個步驟，見介紹頁：<https://wayhong0928.github.io/thesis-notes-template/>

## 下載與開啟

**用 AI 安裝**：有 Claude Code 或 Codex 的話，把 [`00_總覽/prompt.md`](00_總覽/prompt.md) 第 0 段貼給它。它會裝好 Zotero、Obsidian、Python 和 PyMuPDF，下載這個範本，再一步一步帶你點完 Better BibTeX 和 Obsidian 的設定。

**自己來**：

1. 裝好 [Obsidian](https://obsidian.md/download)（筆記軟體）和 [Zotero](https://www.zotero.org/download/)（管理文獻的軟體），兩個都免費。
2. 按這頁上方的綠色 **Code** → **Download ZIP**，解壓縮到你想放的地方（例：`文件/碩士論文/02_筆記`）。
3. 打開 Obsidian，選「開啟資料夾作為儲存庫」（Open folder as vault），選剛解壓縮的資料夾。
4. 先讀 `00_總覽/開始使用.md`。

## 裡面有什麼

```
00_總覽/
├── 開始使用.md          第一眼看的短版說明
├── 研究設計速查.md      研究問題、假說表、構念對假說、理論借用、構念邊界、主張強度
├── 術語表.md            構念的標準中譯、英文原名、量表來源、文獻中的別名
├── 文獻筆記填寫規則.md  頁碼、數字、TBD、構念譯名、證據強度用詞、自我核對清單
├── prompt.md            安裝 prompt＋六段工作 prompt（工作的六段有網頁版＋CLI 版）
└── 文獻矩陣.base        所有文獻筆記排成一張表
01_理論/  02_變數/  03_文獻筆記/  04_論文草稿/  05_假設推演/  06_方法/
07_模板/                 理論、變數、文獻筆記三型＋速記版、假設推演、方法，共 8 份
_tools/                  extract_text.py 把 PDF 轉成標好頁碼的文字，crop_figure.py 從 PDF 裁原文的圖
```

`01` 到 `06` 每個資料夾裡的 `說明.md` 寫了檔名規則和用法。`Davis1989`、`PU_知覺有用性`、`知覺有用性→使用意圖` 三份是填好的示範，看懂後可以刪。

## 第一週清單

- [ ] Zotero 裝好 Better BibTeX，設好 citekey 公式（見下一節）
- [ ] Zotero 的日期欄位統一格式（例如一律填 `YYYY-MM-DD` 或只填 `YYYY`）；格式不一致時，citekey 可能解析不出年份
- [ ] 決定中文作者姓名用單欄還是兩欄，語言欄填 `zh-TW`（見下一節最後的連結）
- [ ] 填 `術語表.md` 和 `研究設計速查.md`（可以用 prompt 第 1 段請 AI 從計畫書填初稿）
- [ ] 讀 `文獻筆記填寫規則.md`，寫第一份文獻筆記
- [ ] 把整個資料夾放進有版本紀錄的雲端硬碟，另外每月手動備份一次

## Zotero 怎麼接

筆記庫和 Zotero 靠 **citekey** 對上：文獻筆記的檔名就是 citekey，例如 `Davis1989.md`。

- **citekey 公式**：Better BibTeX 的預設公式是 `auth.lower + shorttitle(3,3) + year`（作者姓氏＋標題前三個字＋年份）。範本的示範用的是較短的 `auth.capitalize + year`（產生 `Davis1989`），同作者同年份時 Better BibTeX 會自動加 a、b 字尾。兩種都可以，選定後就不要再換。改公式不會自動改掉既有的 key，要選取項目後手動 Refresh（[Better BibTeX 官方說明](https://retorque.re/zotero-better-bibtex/citing/)）。
- **citekey 定了就不改**：筆記改名會讓連結斷掉。
- **PDF 留在 Zotero 就好**：CLI 版的 prompt 會透過 Better BibTeX，用 citekey 查出 PDF 在 Zotero 存放區的位置直接讀，不用另外複製或改檔名。跑的時候 Zotero 要開著。

中文作者姓名用單欄還是兩欄、語言欄怎麼填，見 mis-thesis-guide 文獻管理頁的[〈中文文獻：作者姓名與語言欄〉](https://wayhong0928.github.io/mis-thesis-guide/pages/tools-knowledge.html)（2.3.8）；校外連線、Better BibTeX 安裝、Word 引用也在同一頁，Zotero 的日期欄位怎麼填看 2.3.6。範本不需要任何 Obsidian 外掛，想用 Zotero 相關外掛的話，各外掛的維護狀況見[範本說明頁](https://wayhong0928.github.io/mis-thesis-guide/pages/thesis-notes-template.html)。

## 怎麼更新

筆記庫填了你自己的內容之後，不要把新版整包覆蓋上去。下載新版（ZIP 解壓縮到別的資料夾，或另外 clone 一份），只把這六項複製到你的筆記庫，覆蓋舊的：

- `07_模板/` 整個資料夾
- `_tools/` 整個資料夾（你自己放進去的 `zotero.lua` 要留著）
- `00_總覽/文獻筆記填寫規則.md`
- `00_總覽/prompt.md`
- `00_總覽/文獻矩陣.base`
- `04_論文草稿/說明.md`

`00_總覽/術語表.md` 和 `00_總覽/研究設計速查.md` 是你填過的，不要覆蓋；`01_理論` 到 `06_方法` 裡其他的檔案是你的筆記，也不要動。你自己改過模板或文獻矩陣的話，覆蓋前先把改過的檔案另存一份，換完再補回想留的改動。舊筆記不用重寫，缺的欄位照新模板補上就好。

2026-12-23 以前建的筆記庫，`研究設計速查.md` 還沒有第五到七節。從新版複製這三節，貼到你那份的最後面，再刪掉標「（示範）」的列。

2026-12-01 以前建的筆記庫，`.gitignore` 還沒排除裁下的原文圖。打開你的 `.gitignore`，自己加一行 `03_文獻筆記/附件_模型圖/`（理由見「授權」）。

## 回報問題

模板或 prompt 有錯、照步驟做不出來，請到 [Issues](https://github.com/wayhong0928/thesis-notes-template/issues) 回報。

## 同系列

| 資源 | 適合誰 |
|---|---|
| [mis-thesis-guide](https://wayhong0928.github.io/mis-thesis-guide/) | 研究方法與論文寫作的知識庫，查觀念、查判準 |
| [一小時上手](https://wayhong0928.github.io/mis-thesis-guide/pages/ai-quickstart.html) | 只用 ChatGPT、Claude、Gemini 網頁版，想在一小時內建好論文助手（另有 [Claude Code、Codex 版](https://wayhong0928.github.io/mis-thesis-guide/pages/ai-quickstart-agent.html)） |
| [thesis-notes-template](https://github.com/wayhong0928/thesis-notes-template) | 想用 Obsidian 做文獻筆記，要現成的模板和填寫規則 |
| [mis-thesis-skills](https://github.com/wayhong0928/mis-thesis-skills) | 用 Claude Code 或 Codex，想讓 AI 陪你收斂方向、檢查研究問題 |
| [claude-workflow-template](https://github.com/wayhong0928/claude-workflow-template) | 用 Claude Code 做論文或研究專案，想要現成的工作流程設定：接續進度、派工模板、獨立驗收 |

## 授權

MIT。示範筆記引用的 Davis（1989）原文版權屬原出版者，筆記只摘錄定義與數字並附頁碼。

從 PDF 裁下的模型圖預設不進 git，`.gitignore` 排除了 `03_文獻筆記/附件_模型圖/`。筆記庫放在私有 repo、想連圖一起備份的話，刪掉那一行即可。你的文獻筆記會有原文引句和摘錄，整個筆記庫請放私有 repo，不要公開。
