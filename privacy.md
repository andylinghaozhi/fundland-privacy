# FundLand 隱私權政策

**生效日期：2026 年 6 月 21 日**
**最後更新：2026 年 6 月 21 日**

FundLand（下稱「本 App」、「我們」）由凌浩智（Haozhi Ling）開發及營運。我們高度重視
您的個人資料私隱，本政策說明我們點樣蒐集、使用、儲存及保護您嘅資料，並符合香港
《個人資料（私隱）條例》（PDPO，Cap. 486）及 Apple App Store 嘅披露要求。

---

## 1. 適用範圍

本政策適用於：
- iOS 平台嘅 FundLand 應用程式
- 與本 App 相關嘅 Firebase 雲端服務

如您唔同意本政策，請停止使用本 App。

---

## 2. 我們蒐集嘅資料

我們蒐集以下 **8 類** 個人資料：

| 類別 | 具體內容 | 蒐集方式 |
|---|---|---|
| **姓名** | 您喺 onboarding 設定嘅顯示名稱 | 您主動輸入 |
| **電子郵件地址** | 透過 Apple Sign in / Google Sign in 取得 | OAuth 授權 |
| **使用者識別碼** | Firebase UID、好友邀請碼 (friendCode) | 系統自動生成 |
| **購買記錄** | App 內購買項目同訂閱項目嘅交易紀錄 | StoreKit |
| **產品互動** | 完成課堂、答題紀錄、模擬交易動作、Tab 切換等 | 系統自動記錄 |
| **其他使用者內容** | Avatar emoji、區域偏好、模擬投資公司名/章程/公告 | 您主動輸入 |
| **當機資料** | App 崩潰時嘅 stack trace 同系統狀態 | 自動傳送（匿名） |
| **效能資料** | App 啟動時間、page load 時間等 | 自動傳送（匿名） |

**我們唔會蒐集嘅資料：**
- 真實財務資訊（信用卡號、銀行帳號、收入等）
- 健康同體能資料
- 精確地理位置（只記錄您選擇嘅區域偏好，例如 HK / TW / SG）
- 聯絡人、相片、影片、音訊、瀏覽紀錄、搜尋紀錄
- 種族、政治觀點、宗教信仰等敏感資料
- 兒童個人資料（見第 7 條）

---

## 3. 使用目的

我們會將上述資料用於以下用途：

- **App 功能性** — 使用者認證、雲端同步、好友邀請、模擬公司運作、IAP 恢復購買
- **產品個人化** — 根據學習進度推薦下一堂課、答錯題目嘅補強內容
- **分析** — 透過 Firebase Analytics 了解功能使用率、留存率、付費 funnel
- **改善穩定性** — 透過 Crashlytics / Performance Monitoring 修 bug 同最佳化效能

**我們唔會：**
- 將您嘅資料用於第三方廣告或行銷
- 將您嘅資料賣俾任何 data broker
- 跨 App / 跨網站追蹤您嘅行為（無 IDFA、無 cross-app tracking）

---

## 4. 模擬性質聲明

本 App 屬**教育用途模擬器**。所有金額、股票、交易、投資公司、收益均為**虛擬資金**，
並非真實金融服務，亦不構成任何投資建議。我們唔會處理、儲存或傳輸任何真實財務資料。

---

## 5. 資料儲存同保安

- **儲存位置**：Firebase Firestore，asia-east2 (香港) region
- **加密**：傳輸過程使用 TLS 1.2+，靜態儲存由 Firebase 提供 AES-256 加密
- **存取控制**：Firestore 安全規則嚴格限制每位用戶只能存取自己嘅資料
（owner-only），公司子集合限合夥人/員工存取
- **保留期限**：帳號有效期內保留；您刪除帳號後 30 日內永久刪除

---

## 6. 第三方服務

本 App 使用以下第三方服務，每項服務有其自身嘅隱私權政策：

| 服務 | 用途 | 政策 |
|---|---|---|
| Apple Sign in | 身份認證 | https://www.apple.com/legal/privacy/ |
| Google Sign in | 身份認證 | https://policies.google.com/privacy |
| Firebase (Auth, Firestore, FCM, Analytics) | 後端、推播、分析 | https://firebase.google.com/support/privacy |
| Yahoo Finance API | 公開市場行情顯示 | https://legal.yahoo.com/us/en/yahoo/privacy/ |
| Logo.dev | 股票 logo 顯示 | https://logo.dev/privacy |

Yahoo Finance API 只用於顯示公開市場數據，唔涉及您個人資料嘅傳送。

---

## 7. 兒童隱私

本 App **建議 12 歲或以上**使用。我們唔會明知地蒐集 13 歲以下兒童嘅個人資料。
若您係家長或監護人並發現您嘅小朋友未經同意提交咗個人資料，請聯絡我們，
我們會盡快刪除。

---

## 8. 您嘅權利（PDPO）

根據香港《個人資料（私隱）條例》，您有以下權利：

- **查閱權**：要求查閱我們持有關於您嘅個人資料
- **更正權**：要求更正不準確嘅資料
- **刪除權**：要求刪除您嘅帳號同所有相關資料
- **撤回同意權**：隨時撤回您之前授予嘅同意

行使以上權利請電郵至：andy.linghaozhi@gmail.com，我們會喺 40 日內回覆。

---

## 9. 跨境資料傳輸

本 App 嘅後端由 Firebase 提供，數據儲存喺香港 (asia-east2) region。
部分輔助服務（例如 Crashlytics、Analytics）可能由 Google 喺其他地區處理，
惟所有處理均符合 GDPR / PDPO 標準同 Google 嘅 Data Processing Addendum。

---

## 10. 政策更新

我們可能會不時更新本政策。重大變更會喺 App 內通知您。繼續使用本 App
即視為您接受最新政策。

---

## 11. 聯絡我們

如對本政策有任何疑問或要行使您嘅權利，請聯絡：

**凌浩智 (Haozhi Ling)**
電郵：andy.linghaozhi@gmail.com
App：FundLand
管轄地：香港特別行政區

---

© 2026 凌浩智 (Haozhi Ling)
