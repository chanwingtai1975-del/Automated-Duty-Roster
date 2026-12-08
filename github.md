# 安全政策 (Security Policy)

## 1. 支援版本 (Supported Versions)

目前本專案為單一檔案（Single-File HTML）前端網頁應用程式，僅針對最新版本提供安全維護與問題修復：

| 版本 | 支援狀態 |
| :--- | :--- |
| 最新版 (`main` 分支) | :white_check_mark: 支援 |
| 舊版快取或自行修改之分支 | :x: 不支援 |

---

## 2. 資料隱私與本機儲存安全 (Data Privacy & Local Storage)

本系統採用純前端架構，無後端資料庫伺服器，所有營運資料均保留於使用者本機端：

* **本機持久化儲存**：排班表、屋苑資產庫、工單日誌與假期設定均儲存於瀏覽器的 `localStorage`（`TD_ROSTER_PERSISTENT_DATA_V3`、`TD_ROSTER_SETTINGS_V4`）。
* **API 金鑰隔離**：管理員設定的 Gemini API Key 僅儲存於本機瀏覽器的 `TD_ROSTER_AI_SETTINGS_V1`，**不會**寫入匯出的 `.json` 或 `.json.gz` 備份檔，亦不會傳送至第三方伺服器（僅在呼叫 AI 功能時直接向設定的 Gemini API 端點發送請求）。
* **共用裝置建議**：若於共用電腦或公用終端機使用本系統，離開前請務必：
  1. 在「AI 設定」中點擊 **「清除金鑰」**。
  2. 匯出備份後，點擊頂欄 **「重置」** 以清除瀏覽器內的排班快取。

---

## 3. 已知安全考量與最佳實務 (Security Best Practices)

* **外部 CDN 相依性**：系統載入 Tailwind CSS、FontAwesome、Google Fonts、html2canvas、jsPDF 與 fzstd 等公開 CDN 資源。在高度受限或內網環境部署時，建議將相關靜態資源下載並改為本地端引用，或加入 Subresource Integrity (SRI) 雜湊驗證。
* **備份檔控管**：匯出的排班備份檔包含技術人員姓名、工號與值勤紀錄，請妥善保存於受權限控管的內部磁碟或雲端空間，避免公開上傳至公開儲存庫。
* **XSS 防護**：系統在渲染屋苑名稱、地址及假期備註時已套用 HTML 跳脫處理（`escapeLegendText`）；匯入外部 `.json` / `.gz` / `.zst` 備份檔時，請僅匯入來源可信的檔案。

---

## 4. 安全漏洞回報 (Reporting a Vulnerability)

若您在本系統中發現任何潛在的安全漏洞（例如跨站腳本 XSS、資料外洩風險或相依套件漏洞），請**勿**直接於公開的 GitHub Issues 中披露細節。

請透過以下方式私下聯繫維護團隊：
* 使用 GitHub 儲存庫的 **Security Advisories（私密漏洞回報）** 功能提交報告。
* 回報時請附上問題重現步驟、受影響的功能模組及環境資訊，我們將於收到後盡快評估並釋出修補更新。