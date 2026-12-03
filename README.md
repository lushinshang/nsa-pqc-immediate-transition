# NSA 後量子密碼導讀：立即加速，但沒有立即且廣泛的威脅

對 2026-12-02 美國政府公開文件（NSA 新聞稿、ONCD／NSA／CISA 聯合聲明、advisory PP-26-4956）的繁中深度導讀。資料截至 2026-12-03。

## 製作聲明
本導讀由 AI 模型完成，不是人類分析，未經人工逐句校稿。
- 主控與整合、SVG 腳本、建置：Claude Sonnet 5.5
- 證據帳本、撰稿、事實審稿、審稿合併、總編潤稿與終審、譯文核對：Claude Opus 5.5
- 編輯審稿與第二輪總編輯潤稿：Claude Sonnet 5.5；異質模型唯讀審查：codex gpt-6.2-sol
- 譯文初稿與圖內文字讀回：agy（Gemini 4 Hydrogen）
- 概念圖：codex exec 生圖（圖內無文字）；向量圖（含 3 張動畫）：Claude 撰寫腳本

## 200字介紹
2026-12-02，NSA 建議國家安全系統的擁有者、營運者與供應商立即加速轉向後量子密碼；同日 ONCD、NSA、CISA 的聯合聲明評估，近期超級智慧（SI）進展對受影響的密碼沒有立即且廣泛的威脅。本導讀整理官方說了什麼、哪些事還沒公開、六項立即行動、演算法與期限，以及台灣組織可以先做的事。

## 檔案
- `index.html`：導讀網頁
- `nsa-pqc-immediate-transition.md`：導讀原稿
- `translation-zh.html`：三份官方文件非官方繁中譯文
- `images/`：插圖與圖表

## 主要來源
- [NSA 新聞稿](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)
- [Advisory PP-26-4956（PDF）](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF)
- [聯合聲明（PDF）](https://www.whitehouse.gov/wp-content/uploads/2026/12/Encryption-Statement.pdf)
- [CNSA 2.0 FAQ](https://media.defense.gov/2022/Sep/07/2003071836/-1/-1/0/CSI_CNSA_2.0__FAQ_v2.2.PDF)
- [EO 14412](https://www.federalregister.gov/documents/full_text/text/2026/06/25/2026-12909.txt)
- [RFC 10024](https://www.rfc-editor.org/rfc/rfc10024)

## 發布
https://lushinshang.github.io/nsa-pqc-immediate-transition/（2026-12-03）
- 初版 commit：0836a6e；2026-12-03 第二輪總編潤稿更新
