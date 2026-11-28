# 文獻檢索與證據紀錄

檢索日：2026-11-28（臺灣時間）。本紀錄將 ScholarMCP 回傳、書目查核與實際可支持的論述分開。書目吻合不等於論文方法或實驗結果已由本研究重現。DIC03 的 R1–R12 與原 README 編號一致。

## 來源盤點

| 來源 | 重用內容及差異 |
|---|---|
| `DIC03/README.md` | 摘要、引言、相關研究、12 筆原始文獻、五項核心思維、三項取捨、十個深度問題及系統方案。 |
| `DIC03/DESIGN.md` | 更完整的模組、資料品質、時空對齊、決策紀錄、LLM 邊界與評估；明示為目標設計。 |
| `DIC03/Introduction重構.docx` | 細分三項挑戰、RQ1–RQ3 與預期貢獻，章節序號為課程提案而非本文 A2Z。 |
| `DIC03/RelatedWork重構.docx` | AI 與領域知識分組；另增 [13]–[15]（2026 服務與氣候報告），並非 README 原 12 筆；其數值及新文獻需另行核查，故本稿不依賴。 |
| `DIC03/openspec/changes/implement-personalized-weather-assistant-mvp/tasks.md` | 任務均未勾選；配合 `DESIGN.md` 只能認定資料內未見實作證據，不能證明專案外不存在實作。 |
| `DIC03/A2Z outline example.pdf` | 原頁視覺核對為單頁 A–Z SOP，P 細分 PA–PM；其中 4×5 表格、模擬與證明為範例結構，不能作為已取得結果的證據。 |

## ScholarMCP 檢索日誌

工具 `search_literature_graph`；以下均使用 OpenAlex + Crossref，limit=3。列出回傳 DOI 或可用識別碼，結果僅為候選；本次多次 Crossref HTTP 429，OpenAlex 仍回傳。日期均為 2026-11-28。

| 查詢 | 結果識別碼（依回傳順序） | 來源狀態 |
|---|---|---|
| `context aware personalized weather recommendations` | 10.1007/978-981-15-1301-5_16；10.1145/3231933；10.1109/tits.2016.2565643 | OpenAlex；研究為地點或路線推薦，不直接驗證本系統 |
| `personalized thermal comfort models` | 10.1016/j.buildenv.2023.111129；10.23919/chicc.2017.8029020；10.1145/3600100.3626256 | OpenAlex；多屬室內舒適研究 |
| `environmental data fusion air quality weather` | 10.1109/jsen.2020.2964396；DBLP `fusion2013/JohanssonKW13`；`ceur-ws.org/Vol-1222/paper5.pdf` | OpenAlex；Crossref 429 |
| `large language model air quality monitoring MCP` | R2；10.48550/arxiv.2609.17954；10.26868/30680611.2026.1307 | OpenAlex；前兩項涉及空品，第三項與研究主題不直接相同 |
| `large language models grounding factuality` | 10.17979/spu.23.c55；10.1007/978-981-96-9771-7_13；10.1145/3742420 | OpenAlex；Crossref 429 |
| `10.1109/ISAECT68904.2025.11318775` | 10.48550/arxiv.2606.12821；10.48550/arxiv.2610.09112；10.3390/s26041193 | Crossref 429；均非 R2 |
| `10.1016/j.jag.2025.104774` | 10.2172/17076224；10.3390/atmos17010002；10.4491/eer.2026.089 | Crossref 429；均非 R3 |
| `10.48550/arXiv.2502.10050` | 10.56147/aaiet.1.3.19；10.48550/arxiv.2603.06065；10.48550/arxiv.2602.17442 | Crossref 429；均非 R4 |
| `10.48550/arXiv.2505.03824` | 10.1145/3799682.3840721；10.48550/arxiv.2603.29247；`scholarcommons.scu.edu/eng_phd_theses/66` | Crossref 429；均非 R5 |
| `10.18653/v1/2025.findings-acl.207` | 10.18653/v1/2025.acl-demo.24；10.18653/v1/2026.findings-acl.178；10.18653/v1/2025.blackboxnlp-1.32 | Crossref 429；均非 R6 |
| `10.1016/j.jobe.2025.111938` | 10.3390/su172310531；10.1016/j.ebesb.2026.100012；10.1145/3802133.3802309 | Crossref 429；均非 R7 |
| `10.5194/icuc12-572` | 10.22541/essoar.176400779.92817736/v1 | Crossref 429；非 R8 |
| `10.1136/bmj-2023-076322` | R9；10.3389/fpubh.2025.1704279；10.1029/2024gh001214 | Crossref 429；僅第一筆與 R9 相符 |
| `10.1111/php.14028` | 10.64094/jz41km49；10.30742/rexcgq44；10.1371/journal.pone.0362675 | Crossref 429；均非 R10 |
| `10.1175/2008BAMS2509.1` | 10.1098/rsta.2014.0454；10.48550/arxiv.1610.07676；10.1175/bams-d-21-0024.1 | Crossref 429；均非 R11 |

OpenAlex 對上述 DOI 字串進行文字搜尋而非精確 DOI lookup；所有不匹配結果均排除，不以查詢本身作為書目核對。

提案階段另曾查詢 `personalized thermal comfort weather recommendation`，取得 10.3390/buildings15091470、OpenAlex W2805564027、10.1016/j.buildenv.2018.01.023；其主題偏室內建築，未直接作為戶外效益證據。

## DIC03 書目核對與使用狀態

「書目核對」只表示所列可取得官方來源支持主要書目欄位；「待查」表示部分欄位或全文未獲確認。R2、R3、R7、R9、R11 的出版商頁面無法直接讀取時，明示限制。

| ID | 原資料與查核來源 | 狀態／證據限制 |
|---|---|---|
| R1 | Weathernews, *Making Weather More Accessible with AI-Powered Weather Agent*, 2025-08-08，[官方文章](https://global.weathernews.com/blog/article-2025080802/) | 官方產品介紹可讀；2025-01 為功能上線，08-08 為文章日期；非獨立效益評估。 |
| R2 | Pan & Nipu, *LLM-enhanced Air Quality Monitoring Interface via Model Context Protocol*, 2025，DOI [10.1109/ISAECT68904.2025.11318775](https://doi.org/10.1109/ISAECT68904.2025.11318775) | ScholarMCP/OpenAlex 匹配標題、作者、年份；IEEE 頁面阻擋，正式頁碼與細節待查；不引用精確評分。 |
| R3 | Gao 等，*Instructor–Worker large language model system for policy recommendation*, 2025，[10.1016/j.jag.2025.104774](https://doi.org/10.1016/j.jag.2025.104774)；[作者機構記錄](https://research.aalto.fi/fi/publications/instructorworker-large-language-model-system-for-policy-recommend/) | 機構書目與 DOI 可核對，出版商全文不可得；預印本作者名單與正式版不同，引用以正式版書目為準；不宣稱健康效益。 |
| R4 | Peng 等，*A Survey on LLM-powered Agents for Recommender Systems*, 2025，[arXiv:2502.10050](https://arxiv.org/abs/2502.10050) | 作者存檔與摘要可讀；預印本，非天氣領域。 |
| R5 | Chen, *Memory Assisted LLM for Personalized Recommendation System*, 2025，[arXiv:2505.03824](https://arxiv.org/abs/2505.03824) | 作者存檔與摘要可讀；一般推薦，非個人體質推斷。 |
| R6 | Yu 等，*WXImpactBench*, Findings of ACL 2025，[ACL Anthology](https://aclanthology.org/2025.findings-acl.207/)，10.18653/v1/2025.findings-acl.207 | 官方出版紀錄與摘要可讀；劇烈天氣影響不等同日常行程。 |
| R7 | Abdulraheem, Lee & Jung, *Dynamic personalized thermal comfort model*, 2025，[10.1016/j.jobe.2025.111938](https://doi.org/10.1016/j.jobe.2025.111938) | 待查：出版商無法讀取，作者、細節及結果需核對；本稿不依賴其量化結果。 |
| R8 | Shih, Huang & Hwang, *Exploring the Long-Term Trends of Outdoor Thermal Comfort*, ICUC12 摘要，[10.5194/icuc12-572](https://meetingorganizer.copernicus.org/ICUC12/ICUC12-572.html) | 會議官方摘要可讀；非個人耐受度模型。 |
| R9 | Sun 等，*Short term exposure to low level ambient fine particulate matter ...*, BMJ 384, 2024，[10.1136/bmj-2023-076322](https://doi.org/10.1136/bmj-2023-076322) | OpenAlex 匹配；出版商返回 403，待核原文；美國觀察研究不能直接設定臺灣門檻。 |
| R10 | Kaiser 等，*The extent of public awareness and use of the Global Solar UV Index*, 2025，[作者機構資料庫](https://cris.fau.de/publications/334455181/)，[10.1111/php.14028](https://doi.org/10.1111/php.14028) | 機構書目與摘要可讀；不同地區的研究異質，不證明本介面有效。 |
| R11 | Joslyn, Nadav-Greenberg & Nichols, *Probability of precipitation: Assessment and enhancement of end-user understanding*, 2009，[10.1175/2008BAMS2509.1](https://doi.org/10.1175/2008BAMS2509.1) | 待查：出版商無法讀取；[大學書目](https://www.sci.utah.edu/~kpotter/Library/Papers/joslyn%3A2009%3APPAE/index.html)可交叉核對標題與作者，研究細節仍需原文。 |
| R12 | WMO, *Guidelines on Multi-hazard Impact-based Forecast and Warning Services*, WMO-No.1150, 2015，[官方全文](https://etrp.wmo.int/pluginfile.php/16270/mod_resource/content/0/wmo_1150_en.pdf) | 可讀原始指引；主要面向多重危害與警報，日常個人化僅為設計類比。 |

## 本稿論述與證據邊界

| 論述 | 證據 | 支持範圍與限制 |
|---|---|---|
| 天氣對話式服務已有產品案例 | R1 | 功能介紹；非成效試驗。 |
| LLM 可結合空品資料工具，並有多代理人空品分析研究 | R2、R3 | 書目／摘要層級；不支持本系統正確率或臨床效益。 |
| 個人化推薦可採使用者檔案與相關歷史 | R4、R5 | 一般推薦領域；不直接代表戶外耐受度。 |
| 氣象影響理解應經情境評測 | R6 | 劇烈天氣基準；對日常場景是方法論參考。 |
| 熱環境可因地區變動，UVI 認知有地區差異 | R8、R10 | 會議摘要與文獻回顧；不能直接證明個人化系統成效。 |
| 從環境資訊連結影響與行動 | R12 | 多重危害指引之理念，日常情境為設計類比。 |

本稿不引用尚待查的 R7、R9、R11 之實質結果；不論是否引用，12 筆原始書目均保留在本表供追蹤。
