# 持久化 RAG 系統實戰（Week 2）

本專案為 Week 2 的工程導向筆記，聚焦於把 RAG（Retrieval-Augmented Generation）從「可跑的原型」進階為「可持久化、可擴展且可維運」的工程化系統。內容涵蓋資料建模、向量儲存（FAISS / Qdrant）之持久化策略、Multi‑Index 管理，以及多種進階檢索策略的設計與取捨。

---

## 📅 專案資訊

- 初版日期：2026.02.xx  
- 筆記版本：v1.0.0  
- Notebook：`notebook.ipynb`  
- 模組：week_2

---

## 🚀 本週核心主題與成果摘要

本週重點放在「系統可靠性與檢索精準度」的工程問題上。完成本週內容後，你將能夠：

- 辨識並排解常見的 persistence 問題（例如向量維度不一致、向量存在但檢索不到等），理解其對系統穩定性的影響。  
- 設計並實作可持久化的向量儲存架構（FAISS、Qdrant），確保 Index 與 Storage Context 的一致性與可恢復性。  
- 管理 multi‑index 與 shared storage context，實現同一儲存後端中多個索引的協調與更新流程。  
- 選擇並套用適合不同規模與查詢型態的檢索策略，以在精準度與上下文完整性間做有效權衡。  
- 建構混合式檢索管線（包含句級、段落級與摘要級索引），以支援從「精細事實定位」到「高階概覽理解」的查詢需求。  

---

## 🧭 核心議題（高階概念）

1. 資料建模（Document Layer）
- 資料與 metadata 的結構直接影響檢索效果與後續擴展性。合理的 metadata 設計可作為搜尋子空間的約束條件，並提升檢索在大規模資料上的穩健性。

2. Persistence 與儲存一致性
- 向量儲存（FAISS / Qdrant）需與索引元結構（index metadata / index_id / storage context）保持一致。持久化不僅是把向量寫到磁碟，更要確保 Index 與 DocStore 的邏輯一致性，才能在重啟或擴容後預期地還原系統狀態。

3. Multi‑Index 管理
- 當系統包含多個獨立資料集或需按主題拆分索引時，應採用能支援多索引管理的儲存邏輯，以避免遺留未使用的臨時索引或索引 ID 衝突，並保留有效的更新/刪除機制。

4. 檢索粒度與上下文權衡
- 小 chunk（句級）有利於精準匹配與事實定位；大 chunk（段落/章節）則有助於保留語境與完整性。適當的分層索引（hierarchical nodes）和自動合併機制可以在兩者間取得平衡。

---

## 🔍 進階檢索策略（你會接觸到的方案與適用場景）

- Small‑to‑Big Retrieval（Sentence Window）
  - 適用於長文件與精細事實查詢，能在精準命中與上下文還原間取得折衷。

- Auto‑Retrieval（Metadata‑driven Retrieval）
  - 當資料規模擴大時，先以 metadata 收窄搜尋子空間，再進行向量搜尋，可有效抑制雜訊。

- Hierarchical Parsing + Auto‑Merging Retriever
  - 建立多層節點（root / mid / leaf），在多個 leaf 被檢索到時自動向上合併為父節點以提供完整上下文，改善斷章取義與碎片化輸入對生成品質的影響。

- Summary Index（全域語意摘要）
  - 提供全局視角與高層次摘要，適合需要概覽或整體理解的查詢，並能與更細粒度索引協同使用。

- Recursive Retriever + IndexNode（階層式遞迴檢索）
  - 以索引節點作為連結不同層級索引的橋樑，讓檢索由粗到細、分層深入，適合大型、結構化知識庫的擴展式檢索流程。

---

## 🧩 完成後你會做到什麼（能力導向）

- 設計與評估向量儲存方案的可靠性（FAISS vs Qdrant 的工程考量）。  
- 建立可恢復的 storage context 與索引管理流程，支援索引的持續更新與擴容。  
- 在不同查詢類型下選擇最合適的檢索管線（句級/段落/摘要/遞迴式），並理解其優劣與運營成本。  
- 組裝混合索引架構（SummaryIndex + VectorIndex + Hierarchical Nodes），以提升系統在真實世界資料下的可用性。  
- 在系統運維層面辨識常見問題並採取對應緩解策略，提升 RAG 系統的穩定性與使用者體驗。

---

## 🛠️ 技術棧（高階概覽）

- 檢索索引框架：LlamaIndex  
- 向量儲存：FAISS、Qdrant  
- Embeddings：HuggingFace（BAAI/bge-m3）或等價向量模型  
- LLM（回應合成與檢索策略驅動）：Ollama / 其他 LLM  
- 文件處理：文本分割器、階層化節點解析器（sentence / hierarchical）  
- 儲存協調：Storage Context / DocStore / Multi‑Index 管理機制

---

## 核心工程原則（高層指導方針）

- 系統視為「Stateful」：把索引當成長期的系統狀態來設計與管理，而非一次性腳本產物。  
- Metadata 作為搜尋第一道濾網：把 metadata 視為縮小檢索空間與提升精準度的工程工具。  
- 粒度與上下文的平衡：使用分層索引與動態合併來兼顧精準度與語境完整性。  
- 善用混合索引：不同索引類型應並存並互相補強，根據查詢需求動態選擇最合適的檢索路徑。  
- 持久化即是可復原性：持久化設計應考量重啟、擴容、資料更新與 index lifecycle 的一致性與可追蹤性。

---

若你是工程導向的使用者，本週內容能幫助你把 RAG 系統從原型推進到可長期運營的生產化系統，並掌握在面對大規模資料與多樣查詢時，如何選擇與協調索引與檢索策略以維持系統穩定與檢索品質。