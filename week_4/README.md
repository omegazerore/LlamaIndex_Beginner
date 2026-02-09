# 進階檢索策略：ReRank 與 Hybrid Retriever（Week 4）

本專案為 Week 4 教學筆記，聚焦於檢索系統中「重新排序（Re-ranking）」與「混合檢索（Hybrid Retrieval）」的實務策略與比較。內容涵蓋本地開源 reranker、以 LLM 為基礎的列表式重排序、託管型重排序服務，以及如何將關鍵字檢索與語意檢索結合以提升召回與精準度。

---

## 📅 專案資訊

- **模組**：week_4  
- **Notebook**：notebook.ipynb

---

## 🚀 本週核心重點

### 1. ReRank：二階段檢索架構的關鍵
- 理念：以「先廣後精」的檢索漏斗來平衡速度與精準度。第一階段以向量搜尋快速召回大量候選結果；第二階段再以高容量或更高理解力的模型對候選集做精排（Re-ranking）。
- 關鍵參數：top_n（最終送入 LLM 作為 Context 的文檔數量），決定資訊完整性與成本/延遲之間的折衷。

### 2. 在地/託管 ReRank 方案比較
- FlagEmbeddingReranker（BAAI/bge-reranker）
  - 特性：Cross-Encoder 架構、適合在自有 GPU 上執行以節省外部 API 成本、對短候選集（例如前 10–50 筆）有高排序精度。
- RankGPT / GPTReranker
  - 特性：Listwise 重排序，利用強大 LLM 的推理能力對整組候選同時排序，適合作為「最後磨光」的高標準步驟；成本與延遲較高。
- Cohere Rerank 4（託管）
  - 特性：企業級穩定性、多語言與長上下文支援（32k token）、提供 Pro / Fast 等不同性能/延遲選擇，適合生產環境。

### 3. 多層 ReRank 與 Ensemble 策略
- 動機：以多階段、多模型的方式結合不同排序訊號（向量相似度、關鍵詞重疊、LLM-based 判斷），達成更穩定且可靠的排序結果。
- 成效：先用快速、低成本模型過濾，再以高理解力模型精排，能同時兼顧 recall 與 precision，同時降低將大量雜訊送入昂貴 LLM 的成本。

### 4. Hybrid Retriever（混合式檢索）
- 核心：結合 BM25（關鍵字/倒排索引）與語意向量檢索（FAISS 等）以彌補單一檢索器的盲點。
- 優勢：
  - BM25 擅長精確字詞與專有名詞匹配，向量檢索擅長語意相似但用詞不同的文件；兩者合併能顯著提升召回率與實務可用性。
- 應用：支援 metadata filtering、持久化 docstore，以及在多語言或中文斷詞場景下的調適。

### 5. QueryFusion / RAG-Fusion 思維
- 概念：透過產生多個衍生查詢、並融合來自不同檢索器的結果（例如 Reciprocal Rank Fusion、Relative Score Fusion 等），以多角度捕捉語意並降低單一查詢的不確定性。
- Fusion 模式比較（選擇影響排序混合行為）：
  - Reciprocal Rank Fusion（RRF）：根據名次加權，通用且低成本。
  - Relative Score Fusion：正規化分數後融合，適用於信心分數可靠的檢索器。
  - Distribution-Based Score Fusion：考量分數分布（mean、std），用於處理不同檢索器的分數尺度差異。
  - Simple Fusion：基本串接或加總，常作為基線。

### 6. 中文斷詞與實務注意事項
- 中文場景需處理分詞/tokenization（例如 jieba 與自訂繁中字典），BM25 與混合檢索的效果高度依賴於斷詞品質與停用詞設定。
- 在中文資料上實作 Hybrid Retriever 時，需同步評估分詞、檢索器配置與向量化模型的一致性。

---

## 🧠 本週學習目標（完成後你會做到什麼）

- 理解兩階段檢索（Candidate Retrieval → Re-ranking）的設計，並能說明何時使用重排與設定 top_n 的考量。  
- 能比較並判斷不同 ReRank 解法（本地 Cross-Encoder、LLM-based 列表式重排、託管 Rerank 服務）在成本、延遲、準確度與可部署性的取捨。  
- 能將 BM25 與語意向量檢索結合為混合式檢索器，理解何時靠關鍵字、何時靠語意搜尋來提高召回與精準度。  
- 了解 QueryFusion（多查詢生成 + 結果融合）如何增強檢索的穩健性，以及常用的融合演算法（RRF、Relative Score、Distribution-Based）。  
- 在中文檢索場景中掌握分詞（tokenization）對檢索結果的影響，並能評估斷詞策略對 BM25 與向量檢索的影響。

---

## ⚖️ 設計原則（實務考量）

- 以「效率 → 精準」分工：大型系統中，昂貴模型應只處理有限的高潛力候選，降低成本並控制延遲。  
- 多訊號融合比單一指標穩定：結合名次、分數與 LLM 判斷可減少單一方法的偏誤。  
- 針對語言與資料型態微調檢索策略：中文需重視分詞；技術文檔可偏好向量檢索補語意；專名詞或數字可仰賴 BM25。  
- 監控與可觀察性：在引入多階段 ReRank 或 ensemble 時，保留中間結果以便檢測何處出錯（Recall 損失 vs. Precision 提升）。

---

## 🛠️ 技術棧（參考）

- ReRank / Reranker：
  - 本地 Cross-Encoder：BAAI/bge-reranker 系列（FlagEmbeddingReranker）
  - LLM-based 列表式重排：RankGPT / GPTReranker
  - 託管服務：Cohere Rerank v4
- 向量檢索：FAISS、HuggingFace embeddings（如 BAAI/bge-m3）
- 關鍵字檢索：BM25（多種實作）、倒排索引
- 混合策略：QueryFusionRetriever、Reciprocal Rank Fusion（RRF）、Relative/Distribution-based fusion
- 中文處理：jieba（自訂繁中字典）、自訂 tokenizer 與停用詞表
- 應用框架：LlamaIndex / RetrieverQueryEngine、LangChain（互補）

---

## 最後總結

本週重點不在於單一工具的用法，而在於建立一套可解釋、可衡量且可落地的檢索策略：如何在有限成本與延遲下，同時兼顧召回（Recall）與排序精度（Precision）；如何在中文/英語混合或專業領域資料中，合理選擇並組合 BM25、向量檢索與不同類型的 ReRank。掌握這些策略後，你將能設計出在生產環境中既穩定又具有競爭力的 RAG 檢索管線。