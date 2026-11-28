# 個人化天氣助理論文專案

本專案延續 DIC03 的個人化天氣助理提案，整理研究資料、文獻證據與 OpenSpec 規劃，並提供可匯入 Overleaf 的英文 IEEE conference 論文草稿。論文探討如何結合臺灣多站行程、氣象與空氣品質資料、使用者偏好及可追溯的行前建議

目前內容屬於**研究提案與論文初稿**。系統實作、實驗結果及效益尚未確認；評估章節描述的是計畫，並非已完成的實驗

## 專案內容

| 路徑 | 說明 |
| --- | --- |
| [`paper/main.tex`](paper/main.tex) | 使用 `IEEEtran` conference 格式的英文論文草稿 |
| [`paper/references.bib`](paper/references.bib) | 論文參考文獻的 BibTeX 資料 |
| [`paper/README.md`](paper/README.md) | Overleaf 匯入、本地編譯及檢查說明 |
| [`docs/dic4/a2z-project-draft.md`](docs/dic4/a2z-project-draft.md) | 依 A2Z 架構整理的繁體中文研究草稿 |
| [`docs/dic4/a2z-coverage.md`](docs/dic4/a2z-coverage.md) | A–Z 與 PA–PM 條目及文件位置對照 |
| [`docs/dic4/literature-evidence.md`](docs/dic4/literature-evidence.md) | ScholarMCP 檢索紀錄、書目來源及證據限制 |
| [`docs/dic4/literature-verification-backlog.md`](docs/dic4/literature-verification-backlog.md) | 人工文獻核對清單與核查結果 |
| [`openspec/`](openspec/) | OpenSpec 設定與 change 規劃文件 |
| [`DIC4_CODEX_DEVELOPMENT.md`](DIC4_CODEX_DEVELOPMENT.md) | DIC4 基礎開發與驗收計畫 |
| [論文 PDF](A%20Personalized%20Weather%20Assistant%20for%20Context-Aware%20Decisions%20Using%20Multi-Source%20Environmental%20Data.pdf) | 專案中保存的論文 PDF；提交前請確認與最新原始檔一致 |

原始 DIC03 資料位於本機 `DIC03/`，目前依 `.gitignore` 不納入此 repository。文獻紀錄中對 DIC03 檔案的路徑引用，因此在新複製的 repository 中可能無法直接開啟

## 匯入 Overleaf

1. 將 `paper/` 目錄中的檔案打包為 ZIP，確保 `main.tex` 與 `references.bib` 位於 ZIP 根目錄

   如果同名 ZIP 已存在，請先確認是否需要保留，再使用其他檔名或自行移除舊檔。產生的 ZIP 不會加入 Git

2. 在 Overleaf 選擇 **New Project → Upload Project** 並上傳 ZIP
3. 設定 `main.tex` 為主文件，使用 pdfLaTeX 編譯；檢查文內引用、參考文獻、警告與 PDF 雙欄版面
4. 補上作者、單位與聯絡資訊，並依目標會議的頁數、匿名審查及模板規範調整

如已安裝 TeX Live 或 MiKTeX，可在 `paper/` 執行：

```sh
latexmk -pdf -interaction=nonstopmode -halt-on-error main.tex
```

其他編譯方式見 [paper/README.md](paper/README.md)

## 文獻與 ScholarMCP

文獻檢索使用 [ScholarMCP](https://github.com/lstudlo/ScholarMCP)，並在證據表中保留查詢、結果識別碼及來源限制。人工核對清單涵蓋 R2、R3、R4、R7、R9 與 R11；論文採用 R4 的 ACL 正式出版版本。提交前仍應核對最終書目、作者順序、DOI、頁碼及各項論述與來源的一致性

ScholarMCP 與 Node.js 的本機工具檔不隨 repository 提供。若要重現 MCP 檢索，請先在自己的環境安裝相容的 Node.js，並依 ScholarMCP 的安裝說明在使用的 MCP 客戶端完成設定；不要將 API key 或其他憑證提交至 Git

## OpenSpec 狀態

目前 repository 保留以下兩項已完成任務、尚未封存的 change：

- [`rewrite-dic03-a2z-with-scholarmcp`](openspec/changes/rewrite-dic03-a2z-with-scholarmcp/)：整理 DIC03 來源、A2Z 草稿及文獻證據
- [`verify-dic03-literature-sources`](openspec/changes/verify-dic03-literature-sources/)：建立人工查驗清單

這些狀態表示各 change 的追蹤任務已完成，不代表所有研究問題、實驗或論文投稿要求均已完成

## 待確認事項

- 目標會議、頁數限制、作者資料及匿名審查要求
- Overleaf 最新編譯結果是否與 repository 中的 PDF 一致，以及引用和版面是否正確
- 官方資料的實際端點、覆蓋範圍、時效與防護規則來源
- 系統實作、資料集、比較組、評估方法及實驗結果；不得將計畫中的效果寫成已驗證成果
