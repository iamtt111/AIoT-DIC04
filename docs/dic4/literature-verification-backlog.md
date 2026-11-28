# 文獻人工驗證清單

整理日期：2026-11-28。請依下列連結自行核對；方框目前均未勾選，不代表已取得全文或已完成查證。核對後可把出版頁的書目資料、相關原文摘錄、頁碼及你的判斷回傳，再據此更新證據表與草稿。若有校園網路、圖書館資料庫或合法授權，可用於開啟受限來源；請勿提供帳號密碼。

狀態分成四層：**書目**（作者、題名、年份、出版處、DOI、頁碼）、「摘要」（能否取得與其範圍）、「全文」（是否閱讀相關段落）及「論述」（具體內容是否支持草稿文字）。原 [文獻證據紀錄](literature-evidence.md) 的現有狀態保留不變；下方需要你核對的地方並非已驗證。

## 優先：目前 A2Z 草稿已引用

### R2 — 空氣品質監測與 MCP

- 來源：[IEEE DOI／出版頁](https://doi.org/10.1109/ISAECT68904.2025.11318775)；先前 ScholarMCP 的 OpenAlex 搜尋匹配標題、作者和年份，IEEE 頁面受限。
- 草稿位置：[A2Z 草稿](a2z-project-draft.md)的引言、相關研究表與參考資料 R2。原始待核說法見 `DIC03/README.md` 第 3.1 節 [2]。
- [v] 書目：核對作者完整姓名及順序、正式題名、會議名稱與年份、頁碼或文章編號、DOI。
- [v] 摘要／全文：確認 MCP 是否連接實際空品監測資料，及其資料來源和系統功能。
- [v] 論述：若未來要沿用 DIC03 的數字，核對是否為 **6 位專家、15 則回答、正確性平均 4.78/5**，以及評分者一致性與研究限制；這些數字尚未寫入目前 A2Z 草稿。
- [v] 我的核查結果：作者[Yu-Erh Pan, Ayesha Siddika Nipu]；來源版本／頁碼：2025 7th International Symposium on Advanced Electrical and Communication Technologies (ISAECT), Mohali, Punjab, India, 2025, pp. 1-6, doi: 10.1109/ISAECT68904.2025.11318775.。

### R3 — 野火空品 Instructor–Worker 系統

- 來源：[出版 DOI](https://doi.org/10.1016/j.jag.2025.104774)；[Aalto 大學正式出版書目](https://research.aalto.fi/fi/publications/instructorworker-large-language-model-system-for-policy-recommend/)。機構書目可讀，先前出版商全文不可讀。
- 草稿位置：[A2Z 草稿](a2z-project-draft.md)的引言、相關研究表與參考資料 R3；DIC03 README 第 3.1 節 [3] 有較細描述。
- [v] 書目：核對最終出版版本完整作者順序、期刊、年份、卷號、文章編號與 DOI；若使用預印本，另記版本與作者，勿混用。
- [v] 摘要／全文：確認研究事件、Instructor／Worker 的分工、空品資料來源及輸出種類。
- [v] 論述：核對 DIC03 所述 Google Air Quality API、BERTScore 與參考健康建議是否準確；釐清語意相似度是否被用來衡量臨床正確性或健康成效。
  - 這篇論文可以支持「LLM 結合真實環境資料生成具有參考價值的健康建議」的技術可行性，但無法證明生成建議的臨床正確性及健康效益。這也支持你的專題將數值正確性、規則一致性、建議安全性與個人化適切性分開評估，而非僅依賴 BERTScore 等語意相似度指標
- [v] 我的核查結果：作者[Kyle Gao, Dening Lu, Liangzhi Li, Nan Chen, Hongjie He, Jing Du, Linlin Xu, Jonathan Li]；來源版本／頁碼：International Journal of Applied Earth Observation and Geoinformation, Volume 143, 2025, 104774, ISSN 1569-8432, https://doi.org/10.1016/j.jag.2025.104774.。

### R4 — LLM 推薦代理人綜述的版本

- 來源一：[arXiv:2502.10050 v1](https://arxiv.org/abs/2502.10050)，2025-02-14，列 Qiyao Peng、Hongtao Liu、Hua Huang、Qing Yang、Minglai Shao，DOI `10.48550/arXiv.2502.10050`。
- 來源二：[ACL Anthology 正式出版紀錄](https://aclanthology.org/2025.findings-emnlp.620/)，Findings of EMNLP 2025，頁 11574–11583，列 Qiyao Peng、Hongtao Liu、Hua Huang、**Jian Yang**、Qing Yang、Minglai Shao，DOI `10.18653/v1/2025.findings-emnlp.620`。兩頁同題名，作者名單不同；需依實際選用版本引用。
- 草稿位置：[A2Z 草稿](a2z-project-draft.md)的引言、相關研究表與參考資料 R4；目前草稿標為 arXiv。
- [v] 書目：選擇實際要引用的版本，核對作者順序、會議、頁碼和 DOI，勿把正式版 DOI 配上預印本作者表。
- [v] 摘要／全文：確認 Profile、Memory、Planning、Action 與推薦導向／互動導向／模擬導向分類；檢查這些說明適用於所選版本。
- [v] 論述：確認其一般推薦背景與日常天氣用途之間的限制。
- [v] 我的版本選擇與核查結果：來源二。
  - 這篇論文能夠作為你的個人化天氣助理 Agent 在通用推薦架構上的理論依據，但其研究範圍與日常天氣決策之間存在明顯的 Domain Gap（領域落差）。
  - 尤其應避免因為這篇綜述沒有探討天氣助理，就直接宣稱目前學界不存在相關系統。本次核對僅能確認這篇綜述的研究範圍，若要建立完整的 Research Gap，仍需結合氣象服務、人體熱舒適度、環境健康風險及個人化決策系統等領域的文獻。

## 若擬納入英文稿，再核查：目前 A2Z 草稿未引用其研究結果

### R7 — 個人化熱舒適模型

- 來源：[出版 DOI](https://doi.org/10.1016/j.jobe.2025.111938)；原資料位於 `DIC03/README.md` 第 3.2 節 [7]。目前出版商頁面先前無法取得，相關作者和全文細節仍待核對。
- [v] 書目：核對作者全名順序、題名、期刊、2025、卷 102、文章號 111938 及 DOI。
- [v] 摘要／全文：確認 LSTM 與強化學習各自的作用、模型名稱、資料集與室內／室外場景。
- [v] 論述：確認 DIC03 的時間變化與個人差異說明是否受支持；若考慮使用重構文件的 13.6% 數值，核對比較基準、指標和限制，避免當成戶外成效。
  - Abdulraheem et al. (2025) 提出結合長短期記憶網路（LSTM）與強化學習（RL）的動態個人化熱舒適模型，透過環境及人體生理資料捕捉熱感覺、熱偏好與熱舒適度的時間變化及個人差異。然而，該研究主要聚焦於受控室內環境的熱舒適預測與控制，其結果尚未延伸驗證至戶外氣象情境或日常個人化行動建議。

### R9 — 低濃度 PM2.5 與健康結果

- 來源：[BMJ 出版頁](https://www.bmj.com/content/384/bmj-2023-076322)；[DOI](https://doi.org/10.1136/bmj-2023-076322)。先前 OpenAlex 可匹配書目，出版商回傳 403。原待核說法見 `DIC03/README.md` 第 3.2 節 [9]。
- [v] 書目：核對作者、題名、2024、BMJ 384、文章編號 e076322 及 DOI。
- [v] 摘要／全文：確認研究地區、對象、病例時間序列設計、PM2.5 濃度範圍及所分析的健康結果。
- [v] 論述：核對低於 WHO 2021 指引值的結果與其不確定性；不把美國觀察研究直接轉成臺灣 AQI 或個人防護門檻。
  - Sun et al. (2024) 透過美國大規模病例時間序列研究發現，即使每日 PM2.5 濃度低於 WHO 2021 年的 24 小時空氣品質指引值（15 μg/m³），短期暴露仍與部分住院及呼吸系統疾病急診風險增加具有統計顯著關聯。然而，該研究基於美國成年醫療保險人口的群體層級觀察資料，其結果不宜直接外推為臺灣 AQI 分級或個人健康防護門檻。

### R11 — 降雨機率理解

- 來源：[出版 DOI](https://doi.org/10.1175/2008BAMS2509.1)；[大學書目記錄](https://www.sci.utah.edu/~kpotter/Library/Papers/joslyn%3A2009%3APPAE/index.html)。先前出版商無法讀取。
- 原來源位置：`DIC03/README.md` 第 3.2 節 [11]；目前 A2Z 草稿未引用其研究結果。
- [v] 書目：查出版頁或論文 PDF 首尾頁 - **185–194**。
- [v] 摘要／全文：確認實驗數量、樣本來源，以及是否測量對降雨時間／面積的誤解。
- [v] 論述：核對雨具或外套選擇與誤解之間的觀察是否為原文結論，及其適用限制。
  - 這篇論文支持的是 Forecast Comprehension（預報理解）與 Precautionary Decision Making（防範決策）之間的關聯，而非 Personalization Effectiveness（個人化推薦成效）。
  - 建議將此文獻定位於 Related Work 中的 Weather Forecast Interpretation and Decision Support（氣象預報理解與決策支援），用以說明為什麼單純呈現氣象數值可能不足以協助使用者進行日常決策。

## 全部來源的引用狀態

| 原編號 | A2Z 草稿狀態 | 來源與後續處理 |
|---|---|---|
| R1 | 已引用 | [Weathernews 產品介紹](https://global.weathernews.com/blog/article-2025080802/)；書目與產品描述可見，非獨立效果評估。 |
| R2、R3、R4 | 已引用 | 見上方三項，優先核查出版細節與論述。 |
| R5 | 已引用 | [arXiv:2505.03824](https://arxiv.org/abs/2505.03824)；已讀摘要，若採用研究細節需核對相應全文與版本。 |
| R6 | 已引用 | [ACL：WXImpactBench](https://aclanthology.org/2025.findings-acl.207/)；正式書目及摘要可見，劇烈天氣場景與日常行程不同。 |
| R7、R9、R11 | 未引用研究結果 | 見上方；擬採用時再核對，不因尚未引用而視為已驗證。 |
| R8 | 已引用 | [ICUC12 會議摘要](https://meetingorganizer.copernicus.org/ICUC12/ICUC12-572.html)；僅能依摘要與場景限制使用。 |
| R10 | 已引用 | [作者機構紀錄與摘要](https://cris.fau.de/publications/334455181/)；若要細述結果需核對全文。 |
| R12 | 已引用 | [WMO 2015 指引全文](https://etrp.wmo.int/pluginfile.php/16270/mod_resource/content/0/wmo_1150_en.pdf)；多重危害到日常建議屬設計類比。 |

## DIC03 RelatedWork 重構文件的其他來源

R13–R19 目前**未納入 A2Z 草稿參考文獻**；僅在決定引用時，核對原文、出版日期及所支持的具體數值或官方資料集狀態。

| 編號 | 來源 |
|---|---|
| R13 | [Weathernews：亞運氣象支援](https://global.weathernews.com/news/19067/) |
| R14 | [WMO：State of the Global Climate 2025](https://wmo.int/publication-series/state-of-global-climate/state-of-global-climate-2025) |
| R15 | [WMO：State of the Climate in Asia 2025](https://wmo.int/resources/publication-series/state-of-climate-asia/state-of-climate-asia-2025) |
| R16 | [中央氣象署 F-D0047-089 資料集](https://opendata.cwa.gov.tw/dataset/all/F-D0047-089) |
| R17 | [環境部 AQX_P_432 資料集](https://data.moenv.gov.tw/dataset/detail/AQX_P_432) |
| R18 | [環境部 AQF_P_01 資料集](https://data.moenv.gov.tw/dataset/detail/AQF_P_01) |
| R19 | [WHO：紫外線指數](https://www.who.int/news-room/questions-and-answers/item/radiation-the-ultraviolet-%28uv%29-index/) |

ScholarMCP 搜尋到的其他候選來源尚未採用，完整查詢與識別碼見 [文獻證據紀錄](literature-evidence.md)的「ScholarMCP 檢索日誌」；先篩選相關性，再決定是否需要全文核對。
