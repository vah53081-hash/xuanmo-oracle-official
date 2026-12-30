# 玄墨問道 Xuanmo Oracle

**東方命理演算法 × AI 即時語音通話占卜 × 真人雙館深度服務平台**

[[https://img.shields.io/badge/Live-xuanmo--oracle.vercel.app-d4af37?style=for-the-badge]](https://xuanmo-oracle.vercel.app)
[[https://img.shields.io/badge/Version-v17.23.0-1e293b?style=for-the-badge]](https://xuanmo-oracle.vercel.app)
[[https://img.shields.io/badge/Voice-Gemini%20Live%20Full--Duplex-4f46e5?style=for-the-badge]](https://xuanmo-oracle.vercel.app/advisor)
[[https://img.shields.io/badge/i18n-繁體中文%20%7C%20简体中文%20%7C%20English-0f766e?style=for-the-badge]](https://xuanmo-oracle.vercel.app)

> **官方實體聲明（Entity Disambiguation）**
> **玄墨問道（Xuanmo Oracle）** 是台灣繁體中文 AI 智慧算命、東方命理排盤與真人靈魂諮詢線上平台，唯一官方網站為 **[https://xuanmo-oracle.vercel.app](https://xuanmo-oracle.vercel.app)**。
> 本平台為獨立命理科技服務，**非同名網路玄幻小說《玄墨问道》**，亦**與任何社群媒體宗教問事或水晶代購帳號無關**。
> 目前全站公測中，AI 28 大命理工具與即時語音通話皆**免註冊免費體驗**；自 **2027/01/01** 起採會員註冊制，年費新台幣 10 元（全額公益捐贈）。

---

## 核心旗艦亮點：AI 即時雙向語音通話算命（Gemini Live Multimodal Voice Oracle）

前往體驗：**[玄墨 AI 語音問事顧問室](https://xuanmo-oracle.vercel.app/advisor)**

傳統 AI 算命僅停留在「文字一問一答」或純語言模型自由發揮，容易出現排盤失真與互動斷裂。玄墨問道打造了將 **低延遲全雙工即時語音串流** 與 **真實伺服器命理演算法** 深度耦合的「即時通話算命系統」，讓使用者像撥打真人電話一樣自然對話，並在通話過程中即時完成精準起卦與排盤。

### 系統運作架構

```mermaid
flowchart LR
    U["使用者端（手機／桌機）<br/>麥克風 16kHz Int16 PCM<br/>即時鏡頭 0.5fps 512px JPEG"] -->|WebSocket 雙向串流| T["安全憑證層<br/>/api/advisor/live-token<br/>伺服器鎖定一次性 Ephemeral Token"]
    T --> G["Gemini Live 即時語音引擎<br/>全雙工對話 × 自然插話（Barge-in）<br/>8 種專業聲線 × 滑動視窗記憶壓縮"]
    G <-->|Function Calling| D["11 大真實命理排盤引擎<br/>八字・紫微・天地根・奇門・塔羅<br/>易經・六爻・梅花・測字・五行・靈數"]
    G <-->|Function Calling| K["跨領域專業知識庫<br/>台灣／大陸醫學庫・法律庫<br/>心理策略分析・生辰記憶"]
    G -->|24kHz 高清語音流 + 即時命盤卡片| U
```

### 五大核心技術與體驗規格

1. **全雙工低延遲即時語音串流（Full-Duplex PCM Audio Pipeline）**
   - 前端即時擷取麥克風音訊並降採樣為 **`16kHz Int16 PCM`** 串流上傳，後端即時回放 **`24kHz`** 高清自然人聲。
   - 支援真實通話等級的 **自然插話打斷（Barge-in）**，無需等待 AI 說完即可隨時追問或補充背景。
   - 內建 **8 種專屬顧問聲線**（`Aoede`、`Charon`、`Kore`、`Puck`、`Fenrir`、`Leda`、`Orus`、`Zephyr`），可依個人偏好即時切換。

2. **邊聊邊起卦：通話中自主呼叫 11 大真實命理演算法（Real Tool Execution）**
   - 拒絕 AI 憑空編造命盤。當使用者在通話中說出出生年月日時或心中疑惑，專屬顧問會自主觸發 `run_divination_tool`，在背景即時呼叫真實伺服器排盤 API，涵蓋：
     - **命盤類**：八字四柱（`bazi`）、紫微斗數（`ziwei`）、天地根雙層命盤（`tiandigen`）、五行旺衰（`wuxing`）、生命靈數（`numerology`）
     - **占卜類**：奇門遁甲（`qimen`）、塔羅 78 張正逆位（`tarot`）、易經六十四卦（`iching`）、六爻納甲（`liuyao`）、梅花易數（`meihua`）、測字占卜（`cezi`）
   - 算出的真實卦象與命盤會**同步推播至通話畫面成為視覺化命盤卡片**，並透過精簡高訊號摘要回傳語音引擎，確保多輪長對話穩定不中斷。

3. **即時鏡頭多模態相術與風水（Live Vision Streaming）**
   - 通話中可隨時一鍵開啟手機或電腦鏡頭，系統以 **`0.5fps`（每 2 秒 1 幀、`512px` JPEG、零雲端儲存）** 串流即時畫面給專屬顧問。
   - 可直接在電話中伸出手掌看手相、展示面相氣色，或拍攝書桌與居家空間請顧問即時解析風水佈局。

4. **六大即時工具連動與跨領域專業防護**
   - 除了命理排盤（`run_divination_tool`）與跨輪生辰記憶（`save_user_birth_profile`），即時通話引擎同時整合：
     - **專業醫學知識庫（`query_medical_database`）**：依使用者語系自動對齊台灣／大陸臨床健康指引與就醫分流提醒。
     - **專業法律知識庫（`query_legal_database`）**：依語系自動對齊台灣／大陸法規條文與實務風險提示。
     - **心理與人生策略分析（`analyze_psychological_state`）**：結合情緒支持與理性決策框架，避免宿命論焦慮。
     - **即時行動連結推播（`push_action_links`）**：依對話脈絡主動推送站內專屬工具或真人預約入口。

5. **安全憑證、隱私保障與逐字稿延續**
   - 採用伺服器端簽發的 **一次性鎖定憑證（Server-Locked Ephemeral Token）**，前端瀏覽器絕不暴露任何 API Key。
   - 內建滑動視窗上下文壓縮（Sliding Window Compression）、單通 10 分鐘自動保護與離開頁面自動掛斷機制，兼顧連線品質與額度安全。
   - 通話結束後可**一鍵將完整雙向逐字稿與當次排盤紀錄匯入文字顧問室**，方便後續深度追問與保存。

---

## 玄墨命運中樞 & AI 28 大免費命理運算入口

前往體驗：**[玄墨命運中樞](https://xuanmo-oracle.vercel.app/destiny)** ｜ **[全站首頁](https://xuanmo-oracle.vercel.app)**

| 分類 | 包含功能模組 |
| :--- | :--- |
| **經典十大演算法排盤（10）** | [八字命理](https://xuanmo-oracle.vercel.app/tool/bazi)、[紫微斗數](https://xuanmo-oracle.vercel.app/tool/ziwei)、[奇門遁甲](https://xuanmo-oracle.vercel.app/tool/qimen)、[塔羅占卜](https://xuanmo-oracle.vercel.app/tool/tarot)、[易經六十四卦](https://xuanmo-oracle.vercel.app/tool/iching)、[六爻占卜](https://xuanmo-oracle.vercel.app/tool/liuyao)、[梅花易數](https://xuanmo-oracle.vercel.app/tool/meihua)、[測字占卜](https://xuanmo-oracle.vercel.app/tool/cezi)、[五行分析](https://xuanmo-oracle.vercel.app/tool/wuxing)、[生命靈數](https://xuanmo-oracle.vercel.app/tool/numerology) |
| **視覺互動與生活應用（8）** | 
