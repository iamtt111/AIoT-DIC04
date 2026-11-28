# DIC4 — IEEE Conference Paper Development Plan

> 執行對象：Codex / AI Coding Agent  
> 專題：個人化天氣助理 Agent  
> 狀態：待確認規格、待實作

## 1. 任務目標與範圍

課程原始要求：

> DIC4: Overleaf draft for conference using MCP and OpenSpec
> 1. Overleaf draft for IEEE conference
> 2. OpenSpec on GitHub

延續 DIC3 Project Proposal Refactor，將既有提案轉換成英文 IEEE Conference 論文初稿，使用 OpenSpec 管理需求、MCP 輔助真實文獻檢索、GitHub 管理版本，最後於 Overleaf 編譯。

上述工具分工、章節與驗收條件為建議實作規格，並非教師已確認的額外要求。不要求投稿、不要求完成尚未執行的實驗、不要求直接透過 MCP 操作 Overleaf。

## 2. Codex 執行規則

- 先盤點現有 repository、README、DIC3 文件、OpenSpec 規格與實作狀態；不得假定檔案已存在。
- 保留既有程式碼與使用者修改；不覆寫、不重設 Git 歷史。
- 先提出 OpenSpec change，待使用者確認研究範圍與章節規劃後再實作。
- 遇到缺少原始資料、研究方法不明、MCP 權限不足、目標會議格式不明等問題，停止受影響的工作並詢問；可繼續獨立且已確認的任務。
- 不得捏造文獻、DOI、數據、實驗結果、已完成的功能或研究貢獻。
- 區分已實作、規劃中、待驗證的功能；未驗證的效益只能寫為假設或研究目標。
- 不將 API key、PAT、MCP credentials、個人資料提交至 GitHub。
- 未經確認不得建立公開 repository、發布論文、投稿或執行遠端寫入。

## 3. 工具分工與工作流程

| 工具 | 職責 |
|---|---|
| Codex | 盤點、規格撰寫、文獻分析、LaTeX 實作與驗證 |
| OpenSpec | 定義需求、設計、任務及驗收條件 |
| Academic Search MCP | 搜尋真實文獻、取得書目資訊與可追溯證據 |
| GitHub MCP（選用） | 遠端 repository、issue、PR 操作 |
| Git | 本地版本控制與經授權的遠端同步 |
| Overleaf | IEEE LaTeX 編輯、協作與編譯 |

```mermaid
flowchart TD
    A[DIC3 Existing Materials] --> B[OpenSpec Proposal and Approval]
    B --> C[Codex Agent]
    C <--> D[Academic Search MCP]
    C --> E[LaTeX and BibTeX]
    E --> F[GitHub Repository]
    B --> F
    F --> G[Overleaf Import or Sync]
    G --> H[IEEE Conference PDF]
    H --> I[Validation and Review]
```

MCP 應提供實質外部能力，優先用於 Related Work，而非重複 Codex 已有的本地檔案操作。Overleaf 不依賴 MCP。

## 4. Phase 1 — DIC3 成果盤點

- [ ] 找出 Abstract / A–F、5 Cores、3 Trade-offs、10 Details。
- [ ] 找出 Introduction、Related Work、Research Gap、design.md、workflow。
- [ ] 檢查現有系統架構、資料來源、實作及實驗證據。
- [ ] 建立 `docs/dic4/source-inventory.md`，記錄來源路徑、可重用內容、缺漏與實作狀態。
- [ ] 確認目標會議、頁數限制、作者資訊及匿名審查要求；未指定時先使用通用 IEEE Conference 模板及明確占位符。

## 5. Phase 2 — OpenSpec 規格建立

先檢查既有版本與指令：

```bash
openspec --version
openspec --help
```

若未安裝，可在確認 Node.js 環境與官方安裝方式後執行：

```bash
npm install -g @fission-ai/openspec@latest
```

僅在尚未初始化的 repository 執行 `openspec init`。依實際安裝版本的 workflow 建立 change `create-ieee-conference-draft`，不強制覆寫既有設定。

### Change artifacts

| 檔案 | 內容 |
|---|---|
| proposal.md | Why、What Changes、Impact、scope |
| design.md | 論文章節、MCP、資料來源、LaTeX 與 GitHub/Overleaf 流程 |
| specs/conference-paper/spec.md | 可驗證的需求與 scenarios |
| tasks.md | 分階段 checklist |

### 建議需求範例

```markdown
## ADDED Requirements

### Requirement: IEEE Conference Format
The paper SHALL use the IEEEtran conference document class.

#### Scenario: Compile conference draft
- WHEN the LaTeX project is compiled
- THEN a valid two-column PDF SHALL be produced without compilation errors.

### Requirement: Reference Integrity
Every cited source SHALL be traceable to a verified publication or official source.

#### Scenario: Validate a citation
- WHEN a citation is added
- THEN its BibTeX entry SHALL exist and its bibliographic metadata SHALL be verified.

### Requirement: MCP-Assisted Literature Retrieval
The workflow SHALL use an approved academic retrieval MCP server for literature discovery or verification.

#### Scenario: Retrieve literature
- WHEN the agent searches for related work
- THEN the query, MCP tool, retrieved source identifiers and verification status SHALL be recorded.

### Requirement: Research Integrity
The draft SHALL distinguish proposed methods from completed experiments.

#### Scenario: Results are unavailable
- WHEN no verified experimental results exist
- THEN the draft SHALL identify the evaluation as planned and SHALL NOT invent results.
```

- [ ] 建立上述 artifacts。
- [ ] 依安裝版本執行 OpenSpec validation（例如 `openspec validate create-ieee-conference-draft`，先確認 help）。
- [ ] 提交規格供使用者審查，通過後才進入撰寫。

## 6. Phase 3 — MCP 與論文環境

### MCP 設定

候選資料來源：Semantic Scholar、Crossref、OpenAlex、arXiv、Zotero。這些是資料來源或服務，並不代表已有官方 MCP server。

- [ ] 查核候選 MCP server 的來源、維護狀態、授權、工具 schema、認證與 Codex 相容性。
- [ ] 優先選擇一個能實際檢索學術文獻的 MCP server；GitHub MCP 非必要。
- [ ] 依 Codex 當前版本的 MCP 設定方式安裝，使用 `codex mcp --help` / `codex mcp list`（若版本支援）確認。
- [ ] 執行至少一次真實 MCP 檢索，確認工具回傳結果可用。
- [ ] 將可重現的設定說明（不含 secrets）與操作紀錄保存於 `docs/dic4/mcp-usage.md`。

若 MCP 不可用，記錄錯誤並請使用者選擇替代 server；一般網頁搜尋不得冒充 MCP 操作。

### LaTeX 環境

使用 IEEE 官方模板：https://www.ieee.org/conferences/publishing/templates.html 。Overleaf：https://www.overleaf.com/ 。

本地可選 TeX Live 或 MiKTeX；若無本地編譯器，使用 Overleaf 驗證。不要自行安裝大型系統套件，先取得確認。

## 7. Repository 結構

以下為建議新增結構，保留原有 DIC3 與應用程式目錄：

```text
project/
├── README.md
├── docs/
│   └── dic4/
│       ├── source-inventory.md
│       ├── mcp-usage.md
│       ├── literature-evidence.md
│       └── validation-report.md
├── openspec/
│   ├── config.yaml
│   ├── specs/
│   └── changes/
│       └── create-ieee-conference-draft/
│           ├── proposal.md
│           ├── design.md
│           ├── tasks.md
│           └── specs/conference-paper/spec.md
└── paper/
    ├── main.tex
    ├── sections/
    │   ├── abstract.tex
    │   ├── introduction.tex
    │   ├── related_work.tex
    │   ├── system_architecture.tex
    │   ├── methodology.tex
    │   ├── experimental_design.tex
    │   ├── results.tex
    │   └── conclusion.tex
    ├── figures/
    ├── tables/
    └── references.bib
```

IEEEtran.cls 通常由 LaTeX 發行版提供，只有在模板或編譯環境需要時才額外加入。

## 8. Phase 4 — 論文撰寫

暫定英文題目（待確認）：**A Personalized Weather Assistant Agent for Context-Aware Decision Making Using Multi-Source Environmental Data**。

| 章節 | 內容與來源 |
|---|---|
| Abstract | 背景、問題、提出方法、預期貢獻；不宣稱未驗證成果 |
| I. Introduction | DIC3 Introduction、Research Gap、研究問題及貢獻 |
| II. Related Work | Agent、個人化推薦、熱舒適、空氣品質、多源資料整合 |
| III. System Architecture | DIC3 design.md、資料流、Agent workflow、資料來源 |
| IV. Methodology | 個人耐受度、時空對齊、規則決策、LLM 解釋與可追溯性 |
| V. Experimental Design | Baselines、測試場景、評估指標、實驗程序 |
| VI. Results and Discussion | 真實結果、Trade-offs、限制；未實驗則明確標註待驗證 |
| VII. Conclusion | 已完成工作、限制、未來驗證方向 |
| References | 已查核的 BibTeX 文獻 |

### 系統方法待確認項目

以 DIC3 為準，核對下列候選模組：需求解析、地點與時段標準化、個人偏好、氣象與空品資料、資料品質及時空對齊、規則決策、建議彙整、LLM 解釋、證據與限制、回饋更新。不得將規劃中的模組描述為已部署。

### 文獻檢索流程

1. 透過 MCP 搜尋 personalized thermal comfort、context-aware weather recommendation、environmental data fusion、LLM agent grounding、air quality risk 等主題。
2. 記錄搜尋字串、工具名稱、日期、結果識別碼及來源 URL。
3. 驗證標題、作者、年份、出版來源、DOI（若存在）；優先核對出版商或官方書目來源。
4. 閱讀可取得的原文或摘要，區分證據範圍，不以標題推論研究結果。
5. 建立 `literature-evidence.md`，記錄每項論述、支持來源、證據限制與 BibTeX key。
6. 撰寫比較與研究缺口，避免未經系統性檢索即宣稱沒有任何相關研究。
7. 更新 `references.bib` 並核對所有 `\\cite`。

### Experimental Design（候選，待確認）

| Baseline | 比較目的 |
|---|---|
| 一般天氣資訊展示 | 評估個人化建議的額外價值 |
| 非個人化規則系統 | 評估個人耐受度建模 |
| LLM-only 建議 | 評估規則及資料 grounding 的作用 |
| Proposed system | 完整方法 |

候選指標：建議與使用者偏好一致性、數值正確性、證據可追溯率、規則違反率、回應延遲。先定義 ground truth、資料集、測試樣本與計算方式，再執行實驗；本次不預設任何結果。

### main.tex 最小骨架

```latex
\documentclass[conference]{IEEEtran}
\usepackage{cite}
\usepackage{amsmath,amssymb}
\usepackage{graphicx}
\begin{document}
\title{A Personalized Weather Assistant Agent for Context-Aware Decision Making Using Multi-Source Environmental Data}
\author{\IEEEauthorblockN{Author Name}\IEEEauthorblockA{Affiliation}}
\maketitle
\begin{abstract}
\input{sections/abstract}
\end{abstract}
\begin{IEEEkeywords}
Weather assistant, AI agent, personalization, environmental data
\end{IEEEkeywords}
\input{sections/introduction}
\input{sections/related_work}
\input{sections/system_architecture}
\input{sections/methodology}
\input{sections/experimental_design}
\input{sections/results}
\input{sections/conclusion}
\bibliographystyle{IEEEtran}
\bibliography{references}
\end{document}
```

各 section 檔案自行包含 `\section{...}`，abstract 除外。所有圖表應有 caption、label 與正文引用；不得引用不存在的圖片。

- [ ] 轉換 DIC3 內容並完成章節初稿。
- [ ] 完成 MCP 文獻檢索與證據表。
- [ ] 完成 BibTeX 與文內引用。
- [ ] 完成方法與實驗設計，標示未完成結果。
- [ ] 加入可追溯的系統架構圖及必要比較表。

## 9. Phase 5 — 編譯、GitHub 與 Overleaf

若已安裝 latexmk：

```bash
cd paper
latexmk -pdf -interaction=nonstopmode -halt-on-error main.tex
```

若無 latexmk，可使用適當的 LaTeX/BibTeX 編譯流程或 Overleaf。檢查 undefined citations、references、missing files、overfull boxes 與 PDF 版面。不要將編譯暫存檔提交至 Git；依既有 .gitignore 補充規則。

Overleaf：將 `paper/` 內容打包為 ZIP（main.tex 位於 ZIP 根目錄），建立新 project 並匯入；若帳號支援 Git/GitHub 整合，可改用同步。設定 main.tex 為主文件並編譯。未取得 Overleaf 存取權時，交付 ZIP 與操作說明，不宣稱已完成雲端編譯。

GitHub：先檢查 `git status`、remote 與 diff；依授權 commit/push。OpenSpec change 僅於驗收完成後依版本支援的 archive workflow 處理，保留可追溯歷史。

## 10. 驗收條件（Definition of Done）

| ID | 驗收項目 | 證據 |
|---|---|---|
| AC-01 | DIC3 內容有來源對照 | source-inventory.md |
| AC-02 | OpenSpec artifacts 完整且通過驗證 | validation output |
| AC-03 | 至少一次真實 MCP 文獻檢索 | mcp-usage.md |
| AC-04 | 所有引用均有可查核來源及 BibTeX | literature-evidence.md / references.bib |
| AC-05 | IEEE 雙欄 PDF 可成功編譯 | PDF / compile log |
| AC-06 | 無虛構實驗或未經證實的實作宣稱 | 人工審查 |
| AC-07 | GitHub 保存 OpenSpec 與 LaTeX | repository URL / commit |
| AC-08 | Overleaf project 可開啟並編譯 | project URL / compile evidence |
| AC-09 | 無 secrets 或不必要的個人資料提交 | diff review |

未取得遠端權限或未執行的驗收項目標記 BLOCKED / NOT RUN，不得標記 PASS。

## 11. 最終交付

- IEEE Conference PDF、LaTeX/BibTeX source、Overleaf import ZIP。
- GitHub repository URL、OpenSpec change artifacts、commit 資訊（已授權並完成時）。
- Overleaf project URL（實際建立後）。
- MCP 操作紀錄、文獻證據表、驗收報告。
- README：專題背景、工具分工、重現步驟、未完成項目。

## 12. Codex 啟動指令（Prompt）

> Read DIC4_CODEX_DEVELOPMENT.md and inspect the existing repository without modifying files. Identify DIC3 source materials, existing OpenSpec configuration, implementation status, missing inputs, and available MCP capabilities. Report a source inventory and proposed change plan. Ask for approval before implementing the paper or making remote changes. After approval, follow the phased tasks and acceptance criteria. Never fabricate references, experimental results, or completed actions. Record blockers and validation evidence.

第一輪僅進行唯讀盤點與規劃。實際 MCP server、目標會議、作者資料、GitHub repository、實驗狀態均需依現有環境或使用者確認，不得自行假定。
