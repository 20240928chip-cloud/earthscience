# 北市大暑假地球科學課程計畫

> **地震學、地球物理與 AI/Agent 輔助教學實作**

---

## 📌 專案簡介

本專案是 **2026 年北市大暑假地球科學課程** 的教學計畫與資源倉庫，專為 **中小學現職教師** 設計。課程結合 **地震學、地球物理** 專業知識與 **AI/Agent 工具**（如 GitHub、Google Workspace、Hugging Face、Vercel 等），目標是讓教師能將地震學概念轉化為適合中小學的教學內容，並透過數位工具提升教學效率與互動性。

---

## 🎯 核心目標

1. **建立基礎認知**：讓教師理解地震學與地球物理的核心概念（如地震波、震央定位、規模與震度等）。
2. **實作教學工具**：使用真實地震資料（如 IRIS、USGS）進行分析，並設計成教學活動。
3. **熟練數位工具**：掌握 GitHub、Google Apps Script (GAS)、Python、Vercel、Hugging Face 等工具，自動化教學流程。
4. **產出教學成果**：每週完成一個可展示的作業，最終整合為一份可直接在學校使用的 **地震教學教案**。

---

## 📅 課程資訊

| 項目 | 內容 |
|------|------|
| **時間** | 2026/7/17 起，每週四上午，共 6 週（每次 4 小時） |
| **對象** | 中小學現職教師 |
| **地點** | 線上/線下（依課程安排） |
| **授課語言** | 中文 |

---

## 📚 6 週課程大綱

| 週次 | 主題 | 工具/資源 | 交付成果 |
|------|------|-----------|----------|
| **Week 1** | 課程介紹、地震基礎、工具環境建立 | Google GWS、GitHub、Hugging Face、Vercel、GAS、opencode、Hermes agent | 完成個人作業環境 |
| **Week 2** | 地震波、地震規模、震度 | 手機感測器、Google Sheets、GAS、IRIS 地震活動 | 簡易震動觀測活動 |
| **Week 3** | P-S 到時差、旅行時間曲線、震央定位 | IRIS 震央定位、Python、opencode、GitHub | 震央定位教學範例 |
| **Week 4** | 課本第 4 章精讀與真實地震波形資料 | *Introduction to Earthquake Seismology* 第 4 章、jAmaSeis、Hugging Face Dataset | 第 4 章導讀與波形分析小報告 |
| **Week 5** | 規模、震度、場址效應與建物反應 | IRIS 規模/震度、Buildings in Earthquakes、Vercel、GAS | 地震防災互動網頁初版 |
| **Week 6** | 野外實察、成果整合與教案發表 | 地震儀/手機感測器、Teachable Moments、Hermes agent、GitHub Pages | 完成教案與 5–7 分鐘發表 |

---

## 🛠 使用的工具與技術

### 地震學資源
- [IRIS](https://www.iris.edu/)：地震資料與教學資源
- [USGS](https://earthquake.usgs.gov/)：真實地震資料
- *Introduction to Earthquake Seismology*：課程指定教材

### 開發工具
- **版本控制**：[GitHub](https://github.com/)（Git）
- **雲端協作**：Google Workspace (GWS)、Google Apps Script (GAS)
- **程式語言**：Python（資料分析、腳本編寫）
- **部署平台**：[Vercel](https://vercel.com/)（網頁部署）
- **資料集平台**：[Hugging Face](https://huggingface.co/)（地震資料集）

### AI 輔助工具
- [opencode](https://opencode.ai/)：AI 輔助編程
- [Hermes agent](https://github.com/EleutherAI/hermes)：AI 代理工具
- Antigravity CLI：自動化任務工具

---

## 📂 專案結構

```
earthscience/
├── README.md              # 專案介紹（本檔案）
├── course_plan.md         # 詳細課程計畫
├── index.html             # 課程網頁介面
├── 學習指引.md            # 學習指引文件
└── LICENSE               # 授權文件
```

---

## 🚀 快速開始

### 1. 克隆倉庫
```bash
git clone https://github.com/20240928chip-cloud/earthscience.git
cd earthscience
```

### 2. 閱讀課程計畫
- 詳細的課程內容請參閱 [`course_plan.md`](course_plan.md)。
- 學習建議請參閱 [`學習指引.md`](學習指引.md)。

### 3. 設定環境
- 註冊 [GitHub](https://github.com/)、[Google](https://accounts.google.com/)、[Vercel](https://vercel.com/)、[Hugging Face](https://huggingface.co/) 帳號。
- 安裝 [Python](https://www.python.org/downloads/) 和 [VS Code](https://code.visualstudio.com/)。

---

## 📖 相關文件

- [課程計畫](course_plan.md)：詳細的 6 週課程內容、評量標準、工具使用說明。
- [學習指引](學習指引.md)：逐週學習重點、工具準備、資源推薦、學習技巧。

---

## 🤝 貢獻與協作

歡迎教師們貢獻教學資源、修正錯誤或提出建議！

1. Fork 此倉庫
2. 建立新分支 (`git checkout -b feature/your-feature`)
3. 提交變更 (`git commit -m "Add your feature"`)
4. 推送到分支 (`git push origin feature/your-feature`)
5. 開啟 Pull Request

---

## 📜 授權

本專案採用 [MIT 授權](LICENSE)，歡迎自由使用、複製、修改及分發。

---

> **最後更新**：2025-07-17
> **維護者**：[20240928chip-cloud](https://github.com/20240928chip-cloud)
