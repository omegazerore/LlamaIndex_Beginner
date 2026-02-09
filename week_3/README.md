# 進階檢索策略（Week 3）— DocumentSummaryIndex、HyDE、Recursive Retrieval、Pandas 與 Multi‑Modal

本專案彙整 Week 3 的筆記，聚焦於進階檢索架構與策略：如何用文件級摘要改善檢索完整性、用查詢轉換（HyDE、Step Decompose）提升向量搜尋命中率、以及在多模態場景下建立穩健的檢索與查詢引擎。適合有檢索系統或 RAG 經驗，想將檢索策略推向生產或實驗階段的人員閱讀。

---

## 📌 專案資訊

- **週次**：week_3  
- **內容範圍**：DocumentSummaryIndex、Retriever 設計（embedding vs LLM）、HyDE 偽文件策略、RecursiveRetriever 架構、Query Transform（單步／多步分解）、PandasQueryEngine（結合表格資料的 LLM 分析）、以及多模態檢索（CLIP / AltCLIP / Jina / Qdrant）的應用與實務考量。  
- **形式**：Jupyter Notebook（教學與實驗筆記）

---

## 🚀 本週核心重點（高階摘要）

1. DocumentSummaryIndex：以「文件摘要」為索引單位，先在文件層級匹配再展開對應文件的所有 chunks，藉此保證檢索回來的上下文完整性，適合避免單 chunk 造成的斷章取義問題。

2. Retriever 設計與 trade‑offs：
   - similarity_top_k 是在文件層級選取前 K 份文件，回傳時會帶出整份文件的所有節點（可能導致大量回傳）。
   - retriever_mode 可選「embedding（向量）/ LLM（文本判定）」，兩者在穩定性、效能與成本上有明顯差異：embedding 模式適合生產、LLM 模式多用於小量摘要或實驗除錯。

3. HyDE（Hypothetical Document Embeddings）：
   - 思路：由 LLM 先生成「假想答案／假想文件」，以該文本做向量搜尋（“答對答”），改善問題與文件語義不對稱導致的檢索失準。
   - 優點：對齊語義空間、提升命中率；缺點：額外 LLM 呼叫帶來延遲與成本，並存在 hallucination 導致誤導檢索的風險。

4. Recursive Retrieval 與混合拓撲：
   - 可組合多層索引（例如：文件摘要層 + 文檔內向量索引）形成遞歸檢索流，支援多階段篩選與細節回抓，利於處理大規模文件庫與階層式查詢。

5. Query Transformations（查詢轉換）：
   - 包含單步與多步轉換（如 StepDecomposeQueryTransform），可把複雜問題拆成數個子查詢分別處理，再匯總結果，降低 LLM 一次處理多事實時的混淆。

6. PandasQueryEngine（表格資料的 LLM 分析）：
   - 將 LLM 用於資料探索與統計計算非常方便，但內部會以 eval() 執行模型產生的程式碼，生產環境需嚴格沙盒化與權限控管（安全風險提示）。

7. 多模態檢索（Image + Text）：
   - CLIP / AltCLIP / Jina 等多模態 embedding 能把影像與文字投射到共同語意空間，支援文字找圖、圖找圖、或圖文混合查詢。
   - Qdrant、Faiss 等向量庫可作為多模態向量存儲，並且可結合 image-to-image、image-to-text、以及 image+text 聯合檢索流程。
   - 在多模態 Query Engine 中，檢索到的影像與提示模版會一起送入多模態 LLM（如具影像理解能力的模型）做最終合成回答。

---

## 🎯 完成後你會做到什麼（Outcome‑oriented）

- 能夠說明並評估 DocumentSummaryIndex 在「上下文完整性 vs 回傳量」上的設計取捨，並據此選擇合適的 similarity_top_k 設定。  
- 熟悉 retriever_mode 的差異（embedding vs LLM），在生產與實驗場景做出適切選擇。  
- 能將 HyDE 作為一種查詢轉換策略應用於向量檢索與 recursive pipeline，理解其效益與風險（成本、延遲、幻覺）。  
- 能組裝 RecursiveRetriever 類型的混合檢索架構，實現文件級篩選後展開細節檢索的工作流。  
- 能使用 StepDecompose 等多步查詢轉換把複雜問題拆解成明確可回答的子問題，提高多事實問題的可靠性。  
- 知道如何將 LLM 驅動的 PandasQueryEngine 與檢索引擎結合，用於數據探索與查詢，但同時可評估並落實必要的安全防護（如沙盒化）。  
- 掌握多模態檢索的基本思路（CLIP/AltCLIP/Jina）、向量存儲選擇（Faiss、Qdrant）與常見使用模式（文字找圖、圖找圖、混合檢索），並能設計對應的 image query engine。

---

## 🧭 設計原則與實務建議

- 以「上下文完整性」為優先時，採 DocumentSummaryIndex 可大幅降低單 chunk 缺失重要事實的風險；但務必關注回傳節點數量，避免爆炸性 context 對 LLM window 的壓力。  
- 生產環境傾向使用 embedding retriever：穩定、可量化且擴展性高；LLM‑based retriever 適用於小規模測試或需要語義層面判斷的例外場景。  
- HyDE 適合在語義對齊困難的領域做前置增強，但需用實驗評估是否因 hallucination 而降低下游結果品質。  
- 對於結合資料表（CSV / DataFrame）的查詢，務必評估執行權限與惡意輸出風險；在生產應採沙盒化執行與最小權限原則。  
- 多模態系統需同時考量 embedding 對齊（跨語言、跨模態）與檢索延遲，對雜訊敏感度與內容政策（例如成人內容、個資）要有明確的治理策略。

---

## 🛠️ 技術棧（參考）

- 檢索與索引：LlamaIndex（llama‑index）、DocumentSummaryIndex / VectorStoreIndex / SummaryIndex、RecursiveRetriever、TransformRetriever  
- Embeddings：HuggingFace（BAAI/bge-m3）、CLIP / AltCLIP / Jina 等多模態 embedding 實作  
- 向量庫：Faiss、Qdrant  
- LLM：可接 Ollama、OpenAI 等（視實驗或部署選擇）  
- 資料處理：Pandas（搭配 PandasQueryEngine 用於表格分析）  
- 影像處理：PIL / torchvision 等（多模態索引與顯示）  

---

## ⚠️ 注意事項與限制

- HyDE 與 LLM‑based retriever 都會帶來額外的 API Token 成本與延遲，選用時應衡量效能/成本比。  
- PandasQueryEngine 會執行模型產出的程式碼（eval 類行為），在未受控環境下存在安全風險；生產環境必須採取沙盒與白名單策略。  
- 多模態模型的語言或文化偏差、以及 CLIP 類模型在某些語言（例如中文）上的效果差異，需在資料與 embedding 選擇上加以驗證。  
- 檢索系統設計需始終平衡「檢索完整性」與「LLM context window/計算成本」，避免單方面堆大量上下文導致效能不可用。

---

## 建議的後續實驗方向

- 比較不同 similarity_top_k 設定下的端到端回答品質（Precision / Recall / Faithfulness）。  
- 評估 HyDE 在不同領域（FAQ、技術文件、新聞）對檢索命中率的提升與其帶來的 hallucination 機率。  
- 在受控資料集上測試 StepDecompose 與非拆解策略的答案一致性與可靠度。  
- 建立多模態回溯測試（image→text、text→image、image+text）以評估 AltCLIP / Jina 在中文環境下的表現差異。  
- 對 PandasQueryEngine 進行攻擊面分析，設計可行的沙盒化部署方案。

---

如果你的目標是把檢索系統從「單純召回」提升為「具備層級理解與穩健問答能力」的 RAG Pipeline，本週涵蓋的架構與策略會提供直接可用的概念與實作方向。歡迎把這些模式做為基礎，在你的資料與模型設定上進行針對性的驗證與優化。