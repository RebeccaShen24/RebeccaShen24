## 關於我｜Machine Learning Portfolio

嗨！我是 **沈孟萱**，輔仁大學餐旅管理學系大四學生。
這裡是我的「機器學習」課程學習歷程與數位簡歷，集中記錄各單元實作、模型比較與分析反思。

### 學習經歷
- 🏫 主修：餐旅管理學系
- 💼 輔修：企業管理學系
- 📊 微學分：教育大數據微學分學程
- 🏅 112-1～114-2 班級排名平均第 4 名（Top 7%）

### 社團與活動參與
- 💛 偏鄉教育關懷中心：大學伴 - 小組長 - 帶班老師
- ✈️ 職涯發展與就業輔導組：產學特派員

### 個人特質
`執行力強` · `團隊協作` · `追求卓越`

---

### 技能與工具
- **程式與環境**：R / RStudio、Python / Google Colab、SPSS
- **視覺化與呈現**：Tableau、資料診斷與比較圖表
- **機器學習方法**：PCA 降維、LDA / QDA、SVM、Decision Tree、Random Forest、XGBoost
- **時間序列與深度學習**：SARIMA、SimpleRNN / GRU / LSTM（TensorFlow / Keras）

---

### 課程作業與專題索引

| 週次／進度 | 主題 / Repository | 主要方法與工具 | 說明 |
| :--- | :--- | :--- | :--- |
| 維度縮減 & 支援向量機 | [Breast-cancer-pca-lda-svm](https://github.com/RebeccaShen24/Breast-cancer-pca-lda-svm) | PCA（前 5 主成分）+ LDA / QDA / Linear & RBF SVM（RStudio） | WDBC 分類分析報告（PDF）；四模型準確率 0.983，QDA 與 Linear SVM 漏判最少（FN = 1） |
| 類神經網路 | [Breast_Cancer](https://github.com/RebeccaShen24/Breast_Cancer) | Logistic Regression + ANN、ROC 與閾值調整（RStudio） | 乳癌良惡性分類主程式，與 PCA/SVM 報告各自獨立 |
| 類神經網路 | [diabetes_progression](https://github.com/RebeccaShen24/diabetes_progression) | ANN 驗證選模與殘差分析（RStudio） | 糖尿病病程進展分析 |
| 決策樹與隨機森林 | [Decision-tree-baseball](https://github.com/RebeccaShen24/Decision-tree-baseball) / [Random-Forest-Baseball](https://github.com/RebeccaShen24/Random-Forest-Baseball) / [XGBoost-Baseball](https://github.com/RebeccaShen24/XGBoost-Baseball) | CART（`rpart`）/ RF（`mtry`、OOB MSE、`Batcr`）/ XGBoost（OHE、`max_depth`）（RStudio） | 棒球資料樹狀模型實驗；`Decision-tree-baseball` 誠實揭露 `fit1`/`fit2` 切分與評估限制 |
| 遞迴神經網路 | [Simulated-cgm-glucose-forecast](https://github.com/RebeccaShen24/Simulated-cgm-glucose-forecast) | SimpleRNN / GRU / LSTM vs. Naive（Colab） | 教學用模擬 CGM 30 分鐘血糖預測（14 天、5 分鐘取樣）；測試集以 `GRU` 最佳（RMSE 11.4） |
| 傳統時間序列與遞迴神經網路 | [Mauna-loa-co2-forecast](https://github.com/RebeccaShen24/Mauna-loa-co2-forecast) | SARIMA / LSTM / Naive / Drift / Seasonal Naive（Colab） | Mauna Loa CO₂ 月平均預測，含 24 期與 60 期測試集比較 |
| **自主資料分析** | **[Taipei-attractions-forecast](https://github.com/RebeccaShen24/Taipei-attractions-forecast)** | `SARIMA(0, 1, 2)(0, 1, 1)12` vs. 基準與遞迴式 LSTM（Colab） | 以 `a04001201_2124008128.csv` 轉出之 `taipei_zoo_monthly.csv`（346 期）為例；測試期 RMSE 36,227.854、Ljung–Box $p = 0.138$ |
> **資料倫理與限制說明**：本頁面展示之專案皆不使用個人敏感資料，教學與模擬資料均清楚標示來源與限制。

### 聯絡方式
- Email：frzydxtd@gmail.com
- Phone number：0906-807-649
