# RAG 實戰工作坊（LlamaIndex 系列）— 專案總覽

一本面向工程實作與評估的教學示範庫，逐週帶領你從「最小可行的向量檢索與 RAG 流程」到「生產級持久化、進階檢索策略、重排序、合成測試集與實驗追蹤」。每週均以可執行的 Jupyter Notebook 為主體，示範工程化設計、常見陷阱與產業實務建議，適合希望把研究原型推向工程化或想評估 RAG 解決方案的技術決策者與工程團隊。

核心交付物
- 逐週 Notebook（notebook.ipynb）：可復現的教學示範與實驗範例  
- 範例資料與 persist 範例路徑（示意）  
- 評估與測試集生成範例（RAGAS-based synthetic datasets）  
- MLflow 整合範例（實驗追蹤、model registry、artifact & dataset lineage）

主要學習成果（你將能做到）
- 建構端到端的 RAG Pipeline：從文件切分、Embedding、向量庫（FAISS / Qdrant）、到 Retriever + LLM 回應生成。  
- 部署可持久化的向量索引：理解 persist / load 流程與增量更新的工程實務。  
- 設計並評估進階檢索策略：DocumentSummaryIndex、HyDE、RecursiveRetriever、QueryFusion 等混合檢索模式。  
- 建置重排序（Re‑ranking）流程：兩階段檢索（粗選 → 精排）、本地 Cross‑Encoder 與 LLM‑based reranker 的折衷。  
- 產生並使用合成 single‑hop / multi‑hop 測試集，結合 Knowledge Graph 驅動的題目生成與 RAGAS 指標化評估。  
- 在實驗管理層面達到可追溯性：使用 MLflow 做模型/資料/實驗追蹤，並封裝可重建的 index 供部署與版本管理。  
- 探索多模態檢索（圖文檢索）與 Property Graph Index，理解何時以圖結構補強向量檢索的不足。

課程定位（適合對象）
- 機器學習工程師與資料工程師：希望將 RAG 原型提升為可維運服務。  
- 應用研究工程師：需要驗證不同檢索/重排序策略的成效與成本。  
- 技術決策者 / 企業架構師：評估 RAG 技術選型（Embeddings、向量庫、reranker、實驗追蹤）與運營風險。  
- 進階學生與研究生：系統化學習 RAG pipeline、合成資料與評估方法。

技術與工具（重點）
- 框架：LlamaIndex（索引、retriever、各式 index 類型）  
- 向量儲存：FAISS（本地高效） / Qdrant（metadata filter 與持久化）  
- Embeddings：HuggingFace（BAAI/bge 系列示例）；CLIP / AltCLIP / jina‑clip 用於多模態  
- LLM：Ollama（示例）、可對接 OpenAI 等雲端模型  
- 評估：RAGAS（Context Precision / Recall、Faithfulness、Noise Sensitivity 等）  
- 合成測試集：Knowledge Graph（節點/邊/Extractors/Relationship Builders）驅動的 single‑ & multi‑hop 生成  
- 實驗追蹤：MLflow（Experiments, Model Registry, Dataset lineage, Artifacts）  
- 資料處理與分析：Pandas、LangChain loader、OpenCC（繁簡處理）等

每週摘要（高階成果導向）
- Week 1 — 向量檢索與 RAG 最小可行流程  
  達成：從文件到可查詢索引的端到端最小流程（chunk → embed → vector store → retriever → LLM），並示範基本 batch 評估流程與常見陷阱。適合快速驗證 RAG 的可行性與速度/成本估計。

- Week 2 — 持久化 RAG 系統實作（FAISS / Qdrant）  
  達成：資料建模與 metadata 設計、index persist／還原與增量更新流程、多 index / shared StorageContext 的管理策略。重點在把實驗原型工程化以支援持久化與可維護性。

- Week 3 — 進階檢索策略與多模態檢索  
  達成：DocumentSummaryIndex、HyDE（假想文件）、查詢分解、多階層遞歸檢索（RecursiveRetriever）、PandasQueryEngine 與多模態（CLIP 類）策略的概念化整合。可為長文件與跨模態場景設計混合檢索路徑。

- Week 4 — ReRank 與 Hybrid Retriever（BM25 + Semantic）  
  達成：實作兩階段檢索與精排流程，評估本地 Cross‑Encoder（BGE）與 LLM‑based reranker 的折衷，並示範 BM25 與向量檢索的融合策略及中文斷詞考量，支援低延遲與高準確性的系統設計。

- Week 5 — RAGAS 與知識圖譜測試集生成（評估指標導入）  
  達成：建立以 RAGAS 為核心的評估指標體系（檢索面向 + 生成面向），並示範把文件轉為 Knowledge Graph 並以 Extractors/Builders 生成合成題目，讓回歸測試可量化且自動化。

- Week 6 — Knowledge Graph 驅動的 single‑hop / multi‑hop 測試集  
  達成：系統化生產單跳與多跳測試題，使用 persona 驅動題目多樣性、執行節點過濾（embedding-based）以降低噪音，並把生成測試集投入 RAG pipeline 做批次評估，實現 CI/CD 友好的 regression 測試樣板。

- Week 7 — MLflow 整合與 Property Graph Index  
  達成：把實驗追蹤、model registry 與資料血緣納入工程流程，示範如何以 entry file 封裝「可重建」的 index（解決 FAISS 等 native 物件序列化問題），並介紹 Property Graph Index 的應用場景與檢索組合策略，提升可重現性與部署可控性。

工程與生產考量（風險、成本與最佳實務）
- Embedding 維度一致性、vector store 的 persist/restore 流程與資源鎖定為常見工程陷阱。  
- 對於需要 metadata driven filtering 的功能（Auto‑Retrieval），選擇能支援 metadata 的向量庫（如 Qdrant）。  
- 兩階段檢索（粗選大量候選 → 精排少量候選）是成本/延遲與精準度之間的常用折衷。  
- 合成測試集與指標（RAGAS）可作為 CI 回歸檢測，建議將測試集與評估流程納入實驗追蹤（MLflow）。  
- MLflow 的 model registry 與 dataset lineage 有助於版本管理，但 native binary（FAISS）需以 reproducible entry file 處理以確保 loadable。  
- 多模態與 PandasQueryEngine 等功能在生產使用時需要額外的安全與沙箱策略（例如對 LLM‑生成程式碼的執行控制）。

如何使用此資源（高階建議）
- 讀者可按自身需求選擇切入週次：驗證概念請從 Week 1 開始；欲向生產推進請依序閱讀 Week 2 → Week 4 → Week 7；若重點在測試/評估與健壯性，優先參考 Week 5–6。  
- Notebook 以實驗示範為主，建議在自有環境中替換為企業自用模型/向量庫與安全控制後再部署。  
- 把合成測試集與評估指標納入模型發布流程，並以 MLflow 綁定實驗與 dataset lineage，能顯著提升可追溯性與回歸檢測品質。

版權與貢獻
- 本專案為教學示範與範例集合，歡迎社群針對範例、最佳實務與部署案例提出 Issue 或 Pull Request（請遵守 repo 的貢獻指南與資料安全規範）。

聯絡與延伸閱讀
- Notebook 內含參考連結（LlamaIndex 官方文件、FAISS / Qdrant、RAGAS 與 MLflow 文件），建議閱讀以深入理解各元件的 API 與限制。  
- 若需針對企業場景的架構諮詢（部署選型、成本估算、合規性評估），歡迎在 repo issue 中說明使用情境，我們會提供建議路線圖。

最後一句
這個系列旨在把 RAG 從「研究原型」帶到「工程可運行」：從最小可行流程到評估與追蹤，涵蓋設計決策與實務陷阱，幫你在可控成本下構建可靠的檢索增強生成系統。歡迎直接打開每週的 notebook 開始探索。