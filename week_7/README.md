# MLflow 與 LlamaIndex：可重現的 Index 管理與 Property Graph 檢索（Week 7）

本專案為 LlamaIndex / RAG 類系統在實務導入 MLflow 的教學筆記（Week 7），聚焦於「實驗可追蹤性、模型與資料關聯管理」以及「Property Graph Index 在檢索系統中的應用與定位」。

---

## 📅 專案資訊

- **週次**：week_7  
- **初版日期**：2026.02.xx  
- **筆記版本**：v1.0.0  
- **Notebook**：`notebook.ipynb`

---

## 🚀 完成後你會做到什麼

- 建立可重現的 LlamaIndex 實驗流程，讓 Index / Query Engine 的每一次變更都有明確的記錄（包含模型、embeddings、向量庫與相關 metadata）。  
- 把無法完整序列化的外部向量引擎（例如 FAISS）納入生產化管理：以「程式碼 + 依賴」方式封裝成 MLflow 可部署的 PyFunc model，達成可部署、可回溯的模型版本管理。  
- 將「模型版本」與「數據版本」（Dataset lineage / metadata）建立明確關聯，能透過模型版本找到對應的原始資料與 artefacts（或反向由資料追蹤到使用的模型版本）。  
- 在 MLflow Registry 中管理模型的版本、別名（alias）、描述與 tags，支援團隊化運作（A/B 測試、分階段上線等）。  
- 使用 MLflow 的 dataset metadata 與 artifact 機制，做到「模型與資料血緣（data lineage）」紀錄，而非僅僅提交模型檔案。  
- 了解何時應以「log index」為紀錄（快速記錄）與何時以「log code + loader entry」為部署型紀錄（可復原、可 load），並能選擇合適策略以利生產環境部署。  
- 理解 Property Graph Index（屬性圖索引）在檢索體系中的角色，並能評估何時以 Graph Index 補強傳統 Vector / BM25 檢索。

---

## 🔑 核心重點

### 1. 為何把 MLflow 放進 LlamaIndex 專案？
實務上 LlamaIndex 的「模型」並非單一檔案，而是由多個元件組成（LLM、Embedding model、Vector Store、Index 結構、Query Engine、程式碼/配置）。MLflow 提供：

- 實驗追蹤（Experiments & Runs）
- 模型封裝與註冊（Model Registry）
- 與資料的 lineage（Dataset metadata + artifacts）
- 以程式碼為中心的可部署模型（PyFunc / entry file）

這些能力能夠讓 RAG / 文件問答系統在開發到部署間做到可重現與可審查。

### 2. 模型登錄策略：記錄 vs. 可載入
- 記錄 Index 的元資料可以快速追蹤實驗，但當向量引擎為 native binary（例如 FAISS）或遠端服務時，直接序列化通常不可行。  
- 為了讓模型可在 MLflow 中 load、serve，實務做法是以 Python entry file（包含 load_context() 等載入邏輯）作為模型 artifact，將向量庫的載入與初始化流程明確封裝在程式碼中，確保 MLflow load_model 後能復原完整環境。  
- 多檔依賴（code_paths）與 signature 能提升部署品質與相容性。

### 3. Dataset 與 Artifact 的正確角色
- MLflow 的 dataset API 主要用於「metadata 與 lineage」，不等同於把資料本體存入 MLflow。若需保存資料檔案，應同時使用 artifact（或外部 storage）。  
- 將 dataset metadata 與 model run 綁定，可透過模型版本快速定位建立該 index 的數據來源與 fingerprint。

### 4. Registry 操作與實務管理
- 透過 Registry 能對模型版本指派 stage、alias、description 與 tags，便於團隊協作、A/B 比較與稽核。  
- 將模型版本與資料 run_id 綁定，能快速定位建立模型的實驗記錄與使用的 dataset metadata。

### 5. Property Graph Index 的定位與優勢
- Property Graph（節點、邊、屬性）補足了純向量或純關鍵字檢索的不足：可顯性表達關係、有向性與屬性化資訊，利於結構化查詢與圖路徑推理。  
- 在實務場景中，Graph Index 常與同義詞檢索（LLM-driven）、向量檢索混合使用，以兼顧精準性與語意覆蓋。  
- Graph-based retriever 支援過濾（metadata / property）與基於路徑深度的擴展（path traversal），適合需要明確邏輯路徑或因果鏈的問答場景。

---

## 🧭 應用情境總覽（你可以用來達成的事）

- 追蹤並比較不同 embedding model、chunking 策略與 index 建置參數對下游問答效能的影響。  
- 將 LlamaIndex 的 query engine 以可部署的 model 實體化、登錄到 MLflow Registry，並以版本化方式做 rollbacks / promoted stages。  
- 建立「模型 ↔ 建模資料」的可稽核鏈路，支援日後審計與回溯分析。  
- 在需要精準知識檢索的領域，使用 Property Graph Index 提供結構化的實體與關係作為檢索骨幹（同時搭配向量檢索以擴充語意覆蓋）。  
- 利用 Registry 的 tags / aliases 管理模型生命周期（例如指定某個版本為 champion），並透過 MLflow API 查詢模型版本與其 run metadata。

---

## 🛠️ 技術棧（Tech Stack）

- LlamaIndex / PropertyGraphIndex（Graph-based retrievers & extractors）  
- MLflow（Tracking, Model Registry, Dataset metadata, Artifacts）  
- 向量引擎：FAISS（示範）；也可支援 Chroma、Weaviate 等  
- Embeddings：HuggingFace（例如 BAAI/bge-m3）  
- LLM：Ollama / OpenAI（作為 Query Engine 或 Graph extractor 的後端）  
- 開發語言：Python（Notebook 與生產化 entry file）  
- 資料管理：parquet / CSV 作為 artifact 範例

---

## 🧠 設計原則（Brief）

- 以「程式碼即資產」為核心：把環境與載入邏輯放在可追蹤的 entry file，避免把不可序列化物件當作黑盒紀錄。  
- 分離「metadata」（在 MLflow）與「資料本體」（在適當的 artifact 或外部 storage），以兼顧合規與效能。  
- 將 Graph Index 作為檢索策略組合的一環，而非孤立替代品：在需要邏輯路徑與屬性過濾時優先採用，否則與向量檢索並用以提升健壯性。

---

## 結語

本週重點在於把 LlamaIndex 的實驗與部署過程提升到「可追蹤、可復現與可部署」的水平。透過 MLflow 的實驗追蹤、Model Registry 與 dataset lineage 機制，搭配適當的模型封裝策略（以程式碼驅動的載入流程），你可以將研究原型順利轉換為可管理的工程產物；同時，Property Graph Index 提供了一種結構化的檢索視角，能在複雜知识查詢場景中提升可靠性與可解釋性。

歡迎將本 Notebook 作為範例，整合到你自己的 LlamaIndex 生產化流程中，達成可審計、可部署與可維運的檢索型服務。