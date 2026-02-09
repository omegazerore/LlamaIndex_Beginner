# Week 1 — LlamaIndex 向量檢索（Vector-based RAG）最小可行流程

本專案為 Week 1 的教學展示筆記，聚焦於以 LlamaIndex 建構向量檢索型 RAG（Retrieval-Augmented Generation）系統的核心流程與成果。重點在於理解「資料如何被切分為可檢索單位（Nodes）」、「向量化與向量庫的角色」，以及如何從資料到評估建立一個端到端的工作流程。

---

## 📅 專案資訊

- Notebook：`notebook.ipynb`  
- 主題：LlamaIndex 最小可行 RAG 流程（Embedding → Vector Store → Index → Retriever → Evaluation）

---

## 🚀 本週學習重點（核心概念）

1. 從文件到可檢索單位（Nodes）
   - 理解 Document、Node 的差異與角色：Node 為檢索的最小原子單位，決定檢索回傳的語意片段與上下文範圍。
   - 熟悉常見的 Node Parser 類型（句子/段落/Markdown/HTML/JSON/程式碼專用等），並理解切分粒度對檢索品質的影響。

2. Embedding 與 Vector Store
   - Embedding model 將文字轉為向量（dimension 必須與 vector store 相容）。
   - 了解常見向量庫的特性與取捨：FAISS（本地高效、L2/Inner-product）、Qdrant（支援 metadata 過濾與持久化）。
   - 注意向量庫在 metadata 過濾能力上的差異會影響檢索策略設計。

3. Index 與 Storage Context
   - Index 作為 Node 與 Vector Store 之間的邏輯橋樑，同時協調 Docstore、Index Store 等儲存層。
   - Query Engine / Retriever 為上層查詢介面，負責產生 embedding、比較相似度並回傳最相關的 Nodes。

4. 資料處理管線（Ingestion Pipeline）
   - 將 Node Parser、Embedding、Vector Store 等模組串接成可重複的管線，以達到模組化與可替換性。
   - 在實務上需考量批次化、非同步請求、以及向量計算的效能與成本。

5. 測試集產生與評估（Dataset & Metrics）
   - 使用 DatasetGenerator / QueryResponseDataset 從 Nodes 生成問答對（可控制廣度 num 與深度 num_questions_per_chunk）。
   - 評估面向包含 Correctness、Relevancy、Faithfulness、SemanticSimilarity 等不同維度，適當選擇評估器以反映系統需求。
   - 評估流程可與檢索設定（similarity_top_k、filters）配合，做端到端表現測量。

---

## 🎯 完成後你會做到什麼

- 能夠評估並選擇合適的 Node Parser 與切分策略（例如：句子切分、token/semantic 切分、Markdown/HTML 專用解析器），理解其對檢索與生成的影響。  
- 建置一個基本的向量檢索 Pipeline：將文件切分為 Nodes、產生 embeddings、寫入向量庫並以 Index 對外提供 Retriever / Query Engine。  
- 選擇並部署向量儲存（FAISS 或 Qdrant 等），理解 metadata 過濾能力與相容性需求。  
- 利用 DatasetGenerator 從 Nodes 自動生成測試題，並以 QueryResponseDataset 組織問答樣本以供評估。  
- 使用 LlamaIndex 提供的多種評估器（正確性、相關性、忠實度、語意相似度）進行批次化評估，並解析不同指標所反映的系統弱點。  
- 針對實務考量（向量維度一致性、chunk 大小選擇、非同步呼叫限制）進行合理配置以提升穩定性與效能。

---

## ⚙️ 技術棧（示意）

- LlamaIndex（Index / Node Parser / Ingestion / Evaluation）  
- Embedding models：BAAI/bge-small-en-v1.5（示範用，維度與效能考量）或 BAAI/bge-m3（更高維度用例）  
- 向量儲存：FAISS（本地快速）、Qdrant（支援 metadata filter 與持久化）  
- LLM：Ollama（用於 query generation、回答生成與某些評估器）  
- 其他：Document readers（PyMuPDF、FlatReader 等）、非同步工具與批次管理

---

## 🧭 實務注意事項與建議（非教學步驟）

- 向量維度需在 embedding model 與 vector store 之間一致，切記檢查模型輸出維度。  
- Chunk 化策略（過大或過小）會直接影響檢索精準度與生成品質，務必根據資料性質調整。  
- 若向量庫不支援 metadata 過濾（例如某些 FAISS 設定），但應用需依據 metadata 篩選，請考慮使用支援過濾的向量庫或在上層實作補強。  
- 大規模或批次化呼叫 LLM/向量服務時，需考量速率限制、非同步處理與重試策略以提升穩定性與成本效率。  
- 評估時選擇多維指標（correctness、faithfulness、relevancy、similarity），以免單一指標掩蓋系統實際弱點。

---

## ✅ 建議的後續學習方向

- 深入比較不同 Node Parser 對下游 QA 與多跳推理的影響（SemanticSplitter、Hierarchical Parser 等）。  
- 探索 Metadata-aware 檢索與過濾策略，尤其在公司內部資料使用場景下的權限與分區要求。  
- 將評估流程自動化（BatchEval / CI 整合），並以回歸測試監控 Faithfulness 與 Relevancy 變化。  
- 與知識圖（KG）或 Multi-hop 測試集生成結合，提升系統在跨文件推理任務的健壯性。

---

若你已閱讀 Notebook，本 README 應幫助你快速把握本週學習的目標與最終可交付的能力：建立一條可運行的 LlamaIndex-based RAG 管線、產出測試資料並以多維評估指標衡量系統表現，為後續強化檢索策略、知識圖或多跳推理奠定基礎。