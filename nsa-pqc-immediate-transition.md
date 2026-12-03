---
title: NSA 建議「立即加速」轉向後量子密碼：官方說沒有立即且廣泛的威脅，為什麼現在就要動
subtitle: 拆解 2026-12-02 美國三份官方文件：說了什麼、還不知道什麼、資安團隊與台灣組織可以先做什麼
date: 2026-12-03
language: zh-Hant-TW
sources:
  - type: 新聞稿
    title: "NSA Advises Immediate Transition to Post-Quantum Cryptography to Protect National Security Systems"
    url: https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/
  - type: 報告
    title: "Cybersecurity Advisory PP-26-4956: Immediate Actions to Push Toward Post-Quantum"
    url: https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF
  - type: 其他
    title: "ONCD／NSA／CISA Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities"
    url: https://www.whitehouse.gov/wp-content/uploads/2026/12/Encryption-Statement.pdf
  - type: 報告
    title: "CNSA 2.0 and Quantum Computing FAQ (v2.2, October 2026)"
    url: https://media.defense.gov/2022/Sep/07/2003071836/-1/-1/0/CSI_CNSA_2.0__FAQ_v2.2.PDF
  - type: 其他
    title: "Executive Order 14412: Securing the Nation Against Advanced Cryptographic Attacks"
    url: https://www.federalregister.gov/documents/full_text/text/2026/06/25/2026-12909.txt
---

![舊鎖正被換成晶格結構的新鎖，背景是伺服器](images/hero-16x9.webp)
*概念示意：把現役的密碼保護換成抗量子的新機制。AI 生成概念圖，本文整理。*

> 本導讀的分析與撰稿由 AI 模型完成，不是人類分析，也沒有經過人工逐句校稿。模型分工與限制見文末〈製作說明〉。

2026 年 12 月 2 日，美國政府在同一天說了兩句乍看方向相反的話。白宮國家網路總監辦公室（ONCD）、國家安全局（NSA）與網路安全暨基礎設施安全局（CISA）的[聯合聲明](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities)評估，近期超級智慧（Super Intelligence，SI）的進展，對受影響的密碼**沒有立即且廣泛的威脅**；同一天的 [NSA 新聞稿](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)卻要國家安全系統（NSS）的擁有者、營運者與供應商**立即加速**轉向後量子密碼（PQC）。

既然官方評估沒有立即且廣泛的威脅，行動為什麼要立即？這個疑問預設了一件事：只有當攻擊已經能用，才值得緊急處理。密碼遷移等不到那時候。換一套演算法要動到憑證、信任根、韌體、採購合約與已經裝在機房裡的設備，動輒以年計；新聞稿也說，對手已經在蒐集加密資料，等解得開再說。等威脅確定才起跑，時間已經不夠。

截至 2026-12-03，官方沒有說是哪家公司揭露了什麼、哪些演算法受影響、攻擊需要什麼條件。這篇導讀主要回答三件事：12 月 2 日的文件到底寫了什麼、哪些事還不知道，以及資安團隊這個月能做什麼。

## 三十秒版

- NSA 新聞稿要 NSS 擁有者、營運者與供應商立即加速轉向 PQC，理由之一是「前沿 SI 公司」向美國政府揭露了影響部分現役密碼的發現。
- 同日的三機關聯合聲明說，目前評估這些進展沒有立即且廣泛的威脅。**兩句要一起讀，只引一句都會失真**。
- 沒公開的：哪家公司、哪些演算法、什麼條件下可行。
- 12 月 2 日的文件沒有宣布新期限。NSS 依 CNSSP 15 仍是 2027、2030、2031 三個節點；非 NSS 的聯邦高價值與高衝擊系統，依行政命令 14412 交辦 OMB 的指引，金鑰建立 2030 年底、數位簽章 2031 年底。
- 能先做的，是新聞稿指向的 NSA advisory 列出的六項行動，第一步是盤點密碼用在哪裡。
- 台灣一般企業不受 CNSA 2.0 直接約束；金管會有參考指引，數產署支持產業聯盟發行一份遷移指引，資安署規劃中的政府機關遷移政策截至 2026-12-03 未查到正式發布。

## 12 月 2 日的文件與兩種語氣

[NSA 新聞稿](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)標題是〈NSA Advises Immediate Transition to Post-Quantum Cryptography to Protect National Security Systems〉。首句建議（advises）NSS 的擁有者、營運者與供應商立即加速（immediately accelerate）轉向 PQC。理由在第二段：前沿 SI 公司（原文 Frontier SI companies）已向美國政府負責任地揭露近期發現，這些發現影響部分現役密碼系統的安全；這項威脅連同既有的量子運算疑慮，對保護敏感資訊的密碼系統構成「重大威脅」（significant threat）。

[聯合聲明](https://www.whitehouse.gov/wp-content/uploads/2026/12/Encryption-Statement.pdf)由 ONCD、NSA、CISA 共同發出，SI 這個詞由它交代：Super Intelligence，超級智慧。聲明說美國公司開發的最新一代 SI 前沿模型，已能解出一些先前未解的數學難題，對密碼系統有實際影響；近期有美國 SI 公司揭露了影響部分現役密碼安全的發現。接著這句很關鍵：與這些公司諮商後，目前評估近期 SI 進展對該密碼沒有立即且廣泛的威脅（do not present an immediate and widespread threat）。下一句才轉折：SI 演進太快，產業與政府有責任盡速升級。

「重大威脅」與「沒有立即且廣泛的威脅」並不衝突。依本文的讀法，前者把 SI 發現與量子威脅合在一起講嚴重程度，後者只評估 SI 進展眼下是否構成「立即」且「廣泛」的威脅。**兩句的主詞和時間尺度不同**。

新聞稿的語氣有輕重之分。「必須」（must）出現兩次：先是泛稱的組織必須優先轉向 PQC；再來對象明確是 NSS 的擁有者與營運者，要優先實作 CNSA 2.0、找出量子脆弱的密碼依賴、建立現代化計畫。後面的六項清單，主詞同樣是「組織」，動詞換成「應該」（should）。新聞稿也指向 NSA 剛發布的 [advisory〈Immediate Actions to Push Toward Post-Quantum〉](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF)，編號 PP-26-4956，文件自署 2026 年 12 月 Ver 1.0，具體步驟都在這裡。

背景是半年前的[行政命令 14412](https://www.federalregister.gov/documents/full_text/text/2026/06/25/2026-12909.txt)。它在 2026-06-22 簽署、06-25 刊登於聯邦公報，要求聯邦機關加速轉向 PQC，NSS 的部分則要 NSA 局長定期向總統報告遷移狀態。聯合聲明說，隨著 SI 能力推進，政府在這道命令之上又進一步加速。

同一天還有兩份外部回應。Amazon、Anthropic、Apple、Cloudflare、Google、Microsoft、OpenAI、Oracle 八家公司發出[聯合聲明](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography)，支持美國政府呼籲組織改用 NIST PQC 標準、盡快遷移；聲明沒有提 CNSA 2.0，也沒有說誰揭露了什麼。英國國家網路安全中心（NCSC）的[回應](https://www.ncsc.gov.uk/news/ncsc-advises-urgent-action-on-migration-to-post-quantum-cryptography)以「呼籲緊急行動」為題，但沒有提前時程：持有高價值資料、運行關鍵系統或技術依賴複雜的組織，仍以 2031 年 1 月 1 日前完成最高優先行動為目標；對多數使用者與系統，PQC 遷移仍宜採取穩健（measured）的做法。

![時間軸：6 月行政命令 14412 簽署與刊登、10 月 FAQ 更新、12 月 2 日的官方文件與回應](images/fig-timeline-zh.svg)
*從行政命令 14412 到 12 月 2 日的官方文件時間軸。advisory 只自署 2026 年 12 月，依新聞稿「剛發布」的說法列在 12/2。本文整理自行政命令、FAQ、新聞稿與聯合聲明。*

## 已知的、未知的，以及一篇時間太近的論文

幾份官方文件疊起來看，能確定的事不多。前沿 SI 公司（複數）已向美國政府揭露發現；發現影響「部分」現役密碼的安全；官方目前評估沒有立即且廣泛的威脅；12 月 2 日的文件沒有提出任何新期限。

不知道的反而比較多。沒有一份文件點名公司，也沒有一份文件說是哪個演算法、要多少運算資源、在什麼條件下可行。advisory 只在 Purpose 段把超級智慧（SI）列為 NSA 的任務之一，正文完全沒有提到 SI 或任何揭露。**填補這些空白的說法目前都是推測**。

最容易被拿來填空的，是一篇時間點太近的研究。2026 年 11 月 30 日，Anthropic 在 GitHub 公開[四篇格密碼論文](https://github.com/anthropics/formal-math/tree/main/lattices)，說明結果由內部研究用的 Claude 模型發現、形式化證明由 AI 模型撰寫。主要結果是量子演算法，說明中自述結果屬漸近性質，演算法對 ML-KEM 與 ML-DSA 的參數集並不實用。同日，密碼學事件審查小組 CIRG 的[聲明](https://cirg.org/statements/1/)評估這項攻擊離破解現行 NIST 標準還很遠，並建議繼續轉向後量子密碼；12 月 1 日，英國 NCSC 另發[聲明](https://www.ncsc.gov.uk/news/ncsc-statement-on-recent-post-quantum-cryptography-research)，說它不構成對已標準化、已部署的 ML-KEM 與 ML-DSA 的威脅，Cloudflare 的[部落格](https://blog.cloudflare.com/pq-is-still-safe/)也說這是純理論研究、不影響已部署系統的安全。

論文發表兩天後就是 NSA 公告，時間相鄰，很容易讓人以為是同一件事。目前沒有文件支持這個連結：美方各份文件都沒有點名任何研究，論文說明、CIRG、Cloudflare 與 NCSC 12 月 1 日的聲明也都沒有提到美國的公告。兩者的關聯**未經證實**。另外，論文自述對 ML-KEM、ML-DSA 的參數不實用，而 NSA 要大家轉向的 CNSA 2.0，金鑰建立與簽章用的正是這兩套格密碼。這是本文依文件做的推論，只能說明「把兩件事畫上等號」缺乏依據，不能反推揭露的是什麼，也不能排除兩者有關。

![已知與未知對照：左欄官方確認的事，右欄未公開的事，下方虛線框是 11 月 30 日格密碼論文，標示關聯未證實](images/fig-known-zh.svg)
*截至 2026-12-03 的已知與未知。格密碼論文與公告之間以虛線表示關聯未證實。本文整理。*

## 六項立即行動，換成資安團隊的工作

這次出現了兩份「六項」，內容不同，容易混在一起。

新聞稿的六項是給組織的優先事項，意譯如下：

1. 盤點密碼依賴，包括公鑰演算法、數位簽章與韌體驗證機制。
2. 優先讓韌體簽章與硬體信任根具備抗量子能力，這兩者採購後可能很難、甚至無法更新。
3. 在採購中寫明 CNSA 2.0 要求，優先選經過適當驗證的產品。
4. 為已部署的設備擬定轉換計畫，必要時包含更換硬體。
5. 確保系統有密碼敏捷性：運算能力、記憶體與容量要留夠，未來才換得了演算法。
6. 依適用規定追蹤並回報量子脆弱的系統。

新聞稿最後另列三步：盤點、評估風險、分級處理並實作，並提醒確認供應商的 PQC 準備程度、現在就實作緩解措施。

[advisory](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF) 的六項是另一份清單，比較像工程作業順序。它開宗明義說排序原則是**先做見效快、觸及面最廣的事**：先取得可見度，再更新 TLS 與信任鏈、簽章依賴，接著靠軟韌體更新與升級啟用所需功能，最後圍堵暫時無法修補的系統，全部納入依行政命令 14412 規劃的整體遷移。

![advisory 六項行動路線圖，六個站點依序點亮，上方標示四個階段](images/fig-roadmap-zh.svg)
*advisory PP-26-4956 的六項行動與四個階段。本文整理。*

下表把六項行動各自放到攻擊、偵測、防禦、治理四個角度看。行動名稱出自 advisory，四個角度的對應是**本文歸納**，不是 NSA 的說法；部分內容取自 advisory 原文，例如第 6 項的即時流量偵測。

| advisory 行動 | 攻擊者看什麼 | 偵測 | 防禦 | 治理 |
|---|---|---|---|---|
| 1. 盤點密碼使用位置 | 沒人管的弱演算法 | 清點協定、演算法、憑證 | 依清單排修補順序 | 記型號、修補層級、負責人 |
| 2. TLS 服務升到 1.3 | 降級到舊群組 | 看流量的版本與金鑰交換群組 | 開 PQC 或最強核准選項 | 變更留紀錄並驗證 |
| 3. 建 PQC 憑證機構與信任根 | 信任鏈最弱的一環 | 盤點根憑證演算法與長度 | 先備好 PQC CA 與根 | 委外者與業者確認更新的 CA 與根 |
| 4. 換憑證、PKI 與程式碼簽章 | 偽造簽章與更新包 | 憑證清冊、簽章流程 | 重簽軟韌體、移除舊信任錨 | 每張憑證有負責團隊 |
| 5. 更新軟體與韌體 | 留著沒關的舊預設值 | 升級後稽核實際設定 | 只用核准的設定檔 | 無法升級者列為風險 |
| 6. 隔離並即時偵測 | 打不能升級的舊系統 | 即時流量找殘留弱密碼 | 網段隔離、限縮路徑 | 行動計畫與里程碑 |

行動 1 要記下每個系統在金鑰建立、簽章、憑證各用什麼演算法，特別留意 CNSA 2.0 與 1.0 都沒核准的，例如 DSA、用於 ECDH 或 ECDSA 而非 P-384、P-521 的橢圓曲線、EdDSA、已棄用的 DH 群組、配對式密碼（pairing-based cryptography）；再標出存有需長期保護資料、且屬任務關鍵、面向網際網路或被大量依賴的系統，寫下廠牌、型號、修補層級、負責人與使用位置。

行動 2 改設定就能降風險：可行時升到 TLS 1.3，能開 PQC 就開，不能就用最強的核准傳統選項，移除弱選項；無法用 TLS 1.3 的，確認使用 TLS 1.2 並依 CNSA 1.0，兩者都做不到的列入緩解計畫。行動 5 說得直白：升級後不要把非 PQC 的預設值留著。行動 6 承認有些系統暫時救不了，就寫下產品、受影響演算法、任務關鍵程度與後續路徑，能隔離就隔離；過渡期可先改用 CNSA 1.0 演算法。

**先做哪一批，要看資料需要保密多久**。新聞稿寫道，對手已經在蒐集加密資訊，等「能力可用時」再解密；原文沒有說是哪一種能力。行政命令 14412 則明白寫的是大型量子電腦。這種「先收集、後解密」的風險在側錄當下幾乎看不出來，比較實際的偵測方式是回頭盤點：需要保密很多年的資料，走的是哪些通道、協商出哪個金鑰交換群組。

![先收集、後解密的時間流：對手現在側錄並保存加密資料，能力可用時解密；本文推論保密年限越長越該先換](images/fig-hndl-zh.svg)
*先收集、後解密。新聞稿只說「能力可用時」，行政命令 14412 明寫大型量子電腦。最後一句為本文推論。本文整理。*

最難換的是做進硬體裡的東西。新聞稿也提醒，韌體簽章與硬體信任根在採購時沒有納入抗量子保護，可能留下長期弱點，最後只能花錢換硬體。CNSA 2.0 FAQ 寫得更具體：從 2027 年起，NSS 的新產品不應再燒入依賴非抗量子演算法的信任根。對採購來說，這是現在就能寫進規格的條件。

![核心晶片封在裝置外殼深處，技術人員拿著螺絲起子停在半途](images/fig-root-16x9.webp)
*概念示意：硬體信任根封在裝置內部，出廠後很難更換。AI 生成概念圖，本文整理。*

## 該用哪些演算法：CNSA 2.0 與混合金鑰交換

advisory 附錄引用 CNSSP 15 列出兩張表：CNSA 2.0 是目標，CNSA 1.0 是過渡期仍核准的傳統演算法。

| 用途 | CNSA 2.0（目標） | CNSA 1.0（過渡） |
|---|---|---|
| 對稱加密 | AES-256 | AES-256 |
| 金鑰建立 | ML-KEM-1024 | ECDH P-384、DH 與 RSA 至少 3072 位元 |
| 數位簽章 | ML-DSA-87；軟韌體簽章另可用 LMS／XMSS | ECDSA P-384、RSA 至少 3072 位元 |
| 雜湊 | SHA-384 或 SHA-512（硬體內部功能另可用 SHA3-384／512） | SHA-384 |

advisory 行動 3 要求更新基礎設施時，根憑證以 RSA 3K 或 P-384 為基礎長度，這是 CNSA 1.0 的尺寸，屬過渡措施。實作時注意，advisory 內文有兩處和附錄不一致：行動 1 寫 P-384 或 P-521，附錄只列 P-384；行動 3 的腳註說舊系統可能需要 RSA 2K，附錄寫最少 3072 位元。

混合金鑰交換（hybrid）也容易被誤讀。advisory 行動 2 只有一句條件句：如果需要混合金鑰交換，依 [RFC 10024](https://datatracker.ietf.org/doc/rfc10024/) 設定。RFC 10024 為 TLS 1.3 定義三組把傳統橢圓曲線與 ML-KEM 結合的方式：

| 組合 | RFC 10024 自述 |
|---|---|
| X25519MLKEM768 | 已廣泛部署 |
| SecP256r1MLKEM768 | 供兩把共享秘密都需 FIPS 核准機制的情境 |
| SecP384r1MLKEM1024 | 用於高安全環境 |

advisory 引用的 [CNSA 2.0 TLS 1.3 草案](https://datatracker.ietf.org/doc/draft-becker-cnsa2-tls-profile/)寫明 CNSA 2.0 在 TLS 的金鑰建立要用 ML-KEM-1024，伺服器建立合規連線時不得接受其他演算法；這份草案本身不是 IETF 標準，上表三組都沒有列入。[CNSA 2.0 FAQ](https://media.defense.gov/2022/Sep/07/2003071836/-1/-1/0/CSI_CNSA_2.0__FAQ_v2.2.PDF)則說 NSA 對 CNSA 2.0 演算法有信心，不要求 NSS 用混合方案，特定情況可因供貨或互通採用；在 NSA 與標準組織合作並公開混合方案指引的情況下，**只有 NSA 指定的方案才算合規**。FAQ 也說，就某些形式安全性質而言，混合方案可能不比其個別組成更強，甚至更弱，這點在業界與學界仍有很大爭議。

advisory 沒有單獨推薦 X25519MLKEM768，12 月 2 日的文件與 FAQ 也都沒有點名它。它用的是 X25519 與 ML-KEM-768，兩者都不在 CNSA 2.0 或 CNSA 1.0 的核准表內。**依核准清單，本文推論 X25519MLKEM768 在 NSA 另行公告前不構成 CNSA 2.0 合規**；連參數最接近的 SecP384r1MLKEM1024，目前也不在那份草案 profile 裡。密碼學工程師 Filippo Valsorda 在 12 月 2 日的[部落格文章](https://words.filippo.io/nsa-advisory/)把 advisory 的條件句讀成 NSA 允許用 X25519MLKEM768，這是他個人的解讀。NSS 以外的一般組織是另一回事：RFC 10024 自述 X25519MLKEM768 已廣泛部署，要不要用、用到什麼程度，判斷依據是自己要遵循的規範。

![TLS 1.3 混合金鑰交換示意，以及 RFC 10024 三組與 CNSA 2.0 草案的比較](images/fig-tls-zh.svg)
*TLS 1.3 混合金鑰交換，以及 RFC 10024 三組與 CNSA 2.0 草案 profile 的差別。合規與否為本文依核准清單的推論。本文整理。*

## 期限：12 月 2 日沒有新日期

美國有兩套時程，對象、演算法、依據都不同，混成一條線就會出錯。

| 對象 | 日期 | 內容 | 依據 |
|---|---|---|---|
| NSS | 2027-01-01 | 新採購須用 CNSA 2.0 | CNSSP 15（FAQ 轉述） |
| NSS | 2030-12-31 | 淘汰無法支援 CNSA 2.0 的設備與服務，獲准例外者除外 | CNSSP 15（FAQ 轉述） |
| NSS | 2031-12-31 | 強制使用 CNSA 2.0，另有註明者除外 | CNSSP 15（FAQ 轉述） |
| 非 NSS 的高價值與高衝擊系統 | 2030-12-31 | 金鑰建立改用 PQC | 行政命令 14412 交辦 OMB 的指引 |
| 非 NSS 的高價值與高衝擊系統 | 2031-12-31 | 數位簽章改用 PQC | 行政命令 14412 交辦 OMB 的指引 |

NSS 這條的 **2030 是淘汰做不到的設備，2031 才是全面強制使用**，兩個年份意義不同。2027 有條件式的過渡：若屆時沒有合規產品，必要時部署「可能被接受」，條件是供應商以合約承諾提供 CNSA 2.0 更新，加上優先達成部分抗量子、趕得上 2030 期限的實際部署計畫，並定期追蹤回報。行政命令 14412 的 2030 與 2031，是命令要求 OMB 在 90 天內發布的指引內容，適用聯邦機關的高價值資產與高衝擊系統，明文排除 NSS；這裡的 PQC 指 NIST 的 FIPS 標準，不是 CNSA 2.0。同一道命令還要求在 180 天內提案，讓受規範的聯邦承包商在 2030 年底前符合含 PQC 的 FIPS 標準。

> 重點：12 月 2 日的三份文件都沒有宣布新日期，「立即加速」催的是動作。

2026 年 10 月版 FAQ 曾說 NSA 目前不預期調整時程，如需調整會通知 NSS 社群；這句話早於 12 月 2 日的公告，不能當成 NSA 對 SI 揭露的表態。

![雙軌期限圖：上軌國家安全系統 2027、2030、2031，下軌非 NSS 聯邦高價值與高衝擊系統 2030 金鑰建立、2031 數位簽章](images/fig-deadlines-zh.svg)
*NSS 與非 NSS 的雙軌期限，例外條件見上表。本文整理自 CNSA 2.0 FAQ 與行政命令 14412。*

## SI 解出數學難題之後，怎麼讀接下來的消息

美方把近期 SI 進展、公司揭露的發現與既有的量子疑慮一併列為加速的背景，但沒有說明哪項模型成果對應哪項揭露。從「模型解出一個問題」走到「現役系統被攻破」，中間還隔著好幾層：結果要經人驗證、要確認能不能落到實際參數、要估算成本，還要和受影響的廠商協調揭露與修補。

接下來幾週，各種推測會比官方資料多。Valsorda 在同一篇[文章](https://words.filippo.io/nsa-advisory/)推測，未公開的發現可能是對 256 位元橢圓曲線的古典攻擊，依據之一是 advisory 行動 1 把 P-384、P-521 以外的橢圓曲線列為要清查的非核准演算法（等於把 P-256 排除在允許之外），並點名 EdDSA。這是具名專家的推測，作者自稱倉促寫成；另一種讀法同樣說得通：FAQ 指出小型橢圓曲線自 2016 年起在 NSS 已被棄用，2025 年簽署 CNSSP 15 時又撤銷了相關豁免，CNSA 1.0 本來就只核准 P-384，行動 1 的清單可以只是重申既有規則。**兩種讀法都缺官方證據**。

![放大鏡把散亂的報告分群，群間以實線相連，其中一條是斷開的虛線](images/fig-sources-16x9.webp)
*概念示意：把消息依來源分群，看清哪些連結有證據、哪些只是推測。AI 生成概念圖，本文整理。*

轉述時容易走樣的地方有四種。一是改詞：原文的 SI 被寫成 AI，「前沿 SI 公司」被當成某一家已知公司。二是掉限定語：只留「重大威脅」，「沒有立即且廣泛」消失了，或者「部分現役密碼」變成「現行加密」。三是把時間相鄰當成因果，例如 11 月 30 日的格密碼論文。四是把能力展示當成可用攻擊，連論文自述對 ML-KEM 與 ML-DSA 參數不實用都被略過。

簡單的檢查方式：每個說法問四件事。**誰說的、原句是什麼、截至哪一天、什麼證據出現就會推翻它**。拿「NSA 證實橢圓曲線已被破解」試一次，它過不了第二關，官方文件裡找不到這句話。

換到 ML-KEM 與 ML-DSA 未必是最後一次，聯合聲明也說 SI 演進很快，所以新聞稿第 5 項的密碼敏捷性，也就是替換能力，值得先做進系統。

## 台灣組織這個月可以先做的事

CNSA 2.0 的要求對象是美國的 NSS，FAQ 寫明 NSA 鼓勵標準與廠商產品採用，但 NSS 以外「不是 NSA 的要求」。**台灣一般企業不受直接約束**。依此推論，參與美國 NSS 新採購的台灣廠商，2027 年起的要求就會直接相關；行政命令 14412 要求的聯邦承包商 PQC 規則範圍多大，要等規則公布才知道。

台灣目前有三份相關文件。

- 數位產業署支持、後量子資安產業聯盟與資策會發行的[《後量子密碼遷移指引》](https://www-api.moda.gov.tw/File/Get/adi/zh-tw/3m7h6KvGXJUUWmU) v1.00（2025-04-16）是一般性參考，提出建立量子準備計畫、盤點加密資產、與技術供應商討論、確認供應鏈準備程度四個步驟，沒有訂台灣自己的完成期限。
- 金管會 2026 年 6 月發布的[《金融業後量子密碼遷移參考指引》](https://www.fsc.gov.tw/ch/home.jsp?id=2&parentpath=0&mcustomize=news_view.jsp&dataserno=202606180001&dtable=News)也是參考性質，時程表分準備與規劃（2026–2027）、試辦與基礎升級（2027–2029）、優先遷移高風險與高關鍵系統（2029–2032）、全面遷移與收斂（2032–2035），採滾動檢討，與指引引述的 G7 路線圖年份不完全相同；指引在過渡期接受混合模式，這和 NSA 對 NSS 的混合方案立場不同，兩者不能混用。
- 資通安全署在[《資通安全網路月報》（115 年 7 月）](https://moda.gov.tw/ACS/press/report/20430)提到規劃在今年底前發布《政府機關後量子密碼遷移政策》，並擬訂實務參考手冊；截至 2026-12-03，未查到正式發布，也未查到台灣官方對 NSA 公告的回應。

本文查閱的兩份台灣指引都是參考性質，**沒有訂強制完成期限**。

> 重點：台灣組織同樣要考慮先收集、後解密的風險，今天採購的設備也可能一路服役到 2030 年代。

![資訊團隊在桌上清點伺服器、筆電、網路設備與憑證卡片並貼上標籤](images/fig-inventory-16x9.webp)
*概念示意：密碼資產盤點。AI 生成概念圖，本文整理。*

以下是本文參考 advisory 順序整理的起步清單，括號內是對應的行動編號；行動 3、4 見〈六項立即行動〉一節的表：

- 盤點（advisory 1）：列出對外與內部使用 TLS、IPsec、SSH、憑證、程式碼簽章、Wi-Fi、身分憑證的系統，記下各自的金鑰建立與簽章演算法、廠牌型號、修補層級、負責人。
- 排序（advisory 1）：先處理存有需長期保護資料、且屬任務關鍵、面向網際網路或被大量依賴的系統。
- TLS（advisory 2）：可行時把伺服器與負載平衡器升到 TLS 1.3，移除弱選項，變更留紀錄。
- 問供應商（advisory 5）：advisory 引用了澳洲、CISA 與 NSA 合寫的[供應商 PQC 準備度提問清單](https://www.cyber.gov.au/publication/post-quantum-questions-to-ask-your-vendors)，可直接拿來問雲端業者、硬體與軟體廠商。
- 採購（新聞稿第 3 項）：新合約寫進抗量子的韌體簽章與信任根、可更新性與密碼敏捷性要求。
- 圍堵（advisory 6）：暫時換不了的系統做網段隔離、限縮流量路徑，並建立例外清單與追蹤計畫。

## 重點結論

- 「沒有立即且廣泛的威脅」與「立即加速」要並讀；依本文的讀法，前者評估 SI 進展眼下是否立即且廣泛構成威脅，後者要遷移提早起跑。
- 揭露內容截至 2026-12-03 仍未公開；格密碼論文與公告的關聯未經證實。
- 12 月 2 日沒有宣布新期限，NSS 與非 NSS 是兩套時程；advisory 沒有單獨推薦 X25519MLKEM768。
- 本文查到的台灣指引沒有強制期限，但盤點、TLS 1.3、採購條款與隔離計畫現在就能開始。

## 製作說明：這篇導讀由 AI 模型完成

本導讀的分析、撰稿、翻譯、查證、審稿與插圖由 AI 模型完成，不是人類分析，也沒有經過人工逐句校稿。

- 主控與整合：Claude Sonnet 5.5。
- 證據帳本、撰稿與事實審稿：Claude Opus 5.5；編輯與可讀性審稿：Claude Sonnet 5.5；另以 codex（gpt-6.2-sol）做唯讀審查。三份審稿意見由 Claude Opus 5.5 對照原文合併修稿，最後再由 Claude Opus 5.5 依總編輯準則潤稿並標示重點。
- 譯文：初稿由 agy（Gemini 4 Hydrogen）產生，再由 Claude Opus 5.5 逐段核對原文。機器翻譯可能有誤，請以英文原文為準。
- 圖片：封面與概念圖由 codex 生圖，圖內不含文字；時間軸、對照圖、路線圖、TLS 與期限圖等向量圖由 Claude 撰寫腳本產生。
- 採計原則：重要說法以官方或第一手文件為準，只有單方或二手來源者降級標示，推論處標明為本文推論。

三份官方文件（advisory、新聞稿、聯合聲明）的全文繁中譯文見 [三份官方文件繁中譯文](translation-zh.html)。

## 來源清單

官方文件（美國）

- NSA，[NSA Advises Immediate Transition to Post-Quantum Cryptography to Protect National Security Systems](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)，新聞稿，2026-12-02（部分網路環境可能無法開啟）。
- NSA，[Immediate Actions to Push Toward Post-Quantum（PP-26-4956）](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF)，Cybersecurity Advisory，2026 年 12 月 Ver 1.0（部分網路環境可能無法開啟）。
- ONCD、NSA、CISA，[Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities](https://www.whitehouse.gov/wp-content/uploads/2026/12/Encryption-Statement.pdf)，2026-12-02；[CISA 網頁版](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities)。
- NSA，[CNSA 2.0 and Quantum Computing FAQ](https://media.defense.gov/2022/Sep/07/2003071836/-1/-1/0/CSI_CNSA_2.0__FAQ_v2.2.PDF)，v2.2，2026 年 10 月（部分網路環境可能無法開啟）。
- [Executive Order 14412: Securing the Nation Against Advanced Cryptographic Attacks](https://www.federalregister.gov/documents/full_text/text/2026/06/25/2026-12909.txt)，2026-06-22 簽署，2026-06-25 刊登於聯邦公報。
- ASD's ACSC、CISA、NSA，[Post-quantum questions to ask your vendors](https://www.cyber.gov.au/publication/post-quantum-questions-to-ask-your-vendors)，2026（部分網路環境可能無法開啟）。

標準與技術文件

- IETF，[RFC 10024: Post-Quantum Traditional (PQ/T) Hybrid Key Agreement Mechanisms for TLS 1.3](https://datatracker.ietf.org/doc/rfc10024/)，2026 年 8 月。
- [Commercial National Security Algorithm (CNSA) Suite 2.0 Profile for TLS 1.3（draft-becker-cnsa2-tls-profile）](https://datatracker.ietf.org/doc/draft-becker-cnsa2-tls-profile/)，Internet-Draft -06，非 IETF 標準。

產業與國際回應

- Amazon、Anthropic、Apple、Cloudflare、Google、Microsoft、OpenAI、Oracle，[Joint statement on transition to post-quantum cryptography](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography)，2026-12-02；[OpenAI 刊載版](https://openai.com/index/joint-statement-post-quantum-cryptography/)。
- 英國 NCSC，[NCSC advises urgent action on migration to post-quantum cryptography](https://www.ncsc.gov.uk/news/ncsc-advises-urgent-action-on-migration-to-post-quantum-cryptography)，2026-12-02。
- 英國 NCSC，[對近期後量子密碼研究的聲明](https://www.ncsc.gov.uk/news/ncsc-statement-on-recent-post-quantum-cryptography-research)，2026-12-01。
- Filippo Valsorda，[What to Make of the NSA Advisory](https://words.filippo.io/nsa-advisory/)，個人部落格，2026-12-02（個人推測）。

格密碼研究

- Anthropic，[四篇格密碼論文與說明（GitHub）](https://github.com/anthropics/formal-math/tree/main/lattices)，2026-11-30。
- CIRG（Cryptography Incident Review Group），[對 Anthropic 格密碼研究的聲明](https://cirg.org/statements/1/)，2026-11-30。
- Cloudflare，[說明後量子密碼仍然安全的部落格文章](https://blog.cloudflare.com/pq-is-still-safe/)，2026-12-01。

台灣

- 後量子資安產業聯盟、資策會（數位產業署支持），[《後量子密碼遷移指引》v1.00](https://www-api.moda.gov.tw/File/Get/adi/zh-tw/3m7h6KvGXJUUWmU)，2025-04-16；[數產署新聞](https://moda.gov.tw/ADI/news/latest-news/16090)。
- 金融監督管理委員會，[《金融業後量子密碼遷移參考指引》新聞稿](https://www.fsc.gov.tw/ch/home.jsp?id=2&parentpath=0&mcustomize=news_view.jsp&dataserno=202606180001&dtable=News)，2026-06-18；[指引全文 PDF](https://www.fsc.gov.tw/uploaddowndoc?file=news%2F202606181420231.pdf&filedisplay=%E9%87%91%E8%9E%8D%E6%A5%AD%E5%BE%8C%E9%87%8F%E5%AD%90%E5%AF%86%E7%A2%BC%E9%81%B7%E7%A7%BB%E5%8F%83%E8%80%83%E6%8C%87%E5%BC%95.pdf&flag=doc)。
- 數位發展部資通安全署，[《資通安全網路月報》（115 年 7 月）](https://moda.gov.tw/ACS/press/report/20430)。
