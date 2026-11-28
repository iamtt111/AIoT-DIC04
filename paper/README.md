# Overleaf 匯入說明

此專案是英文 IEEE conference 論文初稿，以 DIC03、A2Z 草稿及使用者提供的人工文獻查核結果撰寫。系統與實驗仍為規劃；作者、單位、電子郵件及目標會議格式尚待補充。

## 匯入與編譯

1. 在 Overleaf 建立 Project，選擇 Upload Project，上傳交付的 `overleaf-ieee-draft.zip`；ZIP 根目錄包含 `main.tex` 與 `references.bib`。
2. 確認 `main.tex` 是主文件，選用 pdfLaTeX，執行 Recompile；Overleaf 預期會依引用執行 BibTeX。
3. 在 `main.tex` 的 `\author` 區塊填入作者、單位與電子郵件；若目標會議要求匿名，依其規範調整。
4. 核對 PDF 雙欄版面、頁數、缺漏圖表、編譯警告及每一項引用。具體會議模板與頁數限制尚未提供，本稿不宣稱符合特定會議投稿規範。

使用者已確認六筆文獻的人工核對結果；R4 採 ACL 正式出版版本。請將最終參考文獻、特別是 DOI、頁碼及作者順序，與使用者核對過的出版頁再次比對。R11 使用使用者確認的 185–194 頁。原始核對紀錄位於專案 `docs/dic4/literature-verification-backlog.md`。

## 本地編譯（若已安裝 TeX Live 或 MiKTeX）

```sh
latexmk -pdf -interaction=nonstopmode -halt-on-error main.tex
```

也可依序執行 `pdflatex main.tex`、`bibtex main`、`pdflatex main.tex`、`pdflatex main.tex`。編譯後檢查 log 的 undefined citations／references、missing files、overfull boxes 和 PDF 版面；不要提交 `.aux`、`.bbl`、`.blg`、`.fdb_latexmk`、`.fls`、`.log` 等暫存檔。
