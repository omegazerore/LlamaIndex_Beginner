# RAGAS 實作：RAG 評估指標與知識圖譜單跳測試集生成 (Week 5)

本專案為 RAG（Retrieval-Augmented Generation）系列的 Week 5 筆記，聚焦於以 RAGAS 框架量化評估 RAG 系統的「檢索」與「生成」品質，並示範如何從原始語料建立 Knowledge Graph (KG)，為後續的 Single-hop / Multi-hop 測試集與合成資料做準備。

---

## 📅 專案資訊

- 初版日期：2026.02.09  
- 筆記版本：v1.0.0  
- Notebook：`notebook.ipynb`（Week 5）

---

## 🚀 本週核心重點

1. RAG 評估維度（Retrieval ↔ Generation）
   - 建立一套可分解的指標體系：檢索品質（Context Precision / Context Recall）、生成品質（Faithfulness、Answer Relevance、Answer Accuracy）、以及進階的穩定性指標（Noise Sensitivity）。
   - 將檢索與生成分離評估，提升對問題根源的可診斷性。

2. 合成測試集與自動化評估
   - 以 LLM-as-a-Judge 的方式量化回答品質，並示範如何自動生成問題、對應上下文與參考答案（Single-hop / Multi-hop / reasoning-based）。
   - 強調以合成資料補足人工標註不足的場景，並將評估流程納入可重複的實驗流程。

3. Knowledge Graph (KG) — 為 Multi-hop 測試集做基礎
   - 從語料建立節點（Node），為每個節點抽取語意特徵（headlines、keyphrases、summary、embeddings），再以相似度或重疊度建立邊（Relationship）。
   - 利用 KG 的結構性關聯，設計更具挑戰性的跨文本推理題（Multi-hop）。

4. Transforms 與 Pipeline 編排
   - 建構以 Extractors（如 Headlines、Keyphrases、Summary、Embedding）與 Relationship Builders（如 OverlapScore、Cosine、Jaccard）為核心的轉換流水線，並支援並行化處理以提升效能。
   - 將處理後的 KG 持久化 (save / load)，作為後續數據合成與測試集生成的輸入。

5. 噪音敏感度與指標解讀
   - 介紹 Noise Sensitivity 的判讀方式，並強調需與 Context Recall、Faithfulness 等指標共同觀察，以避免誤判「0 分」為良好表現。

---

## 完成後你會做到什麼（Outcome-driven）

完成本週內容後，你將能夠：

- 使用 RAGAS 的指標體系，針對 RAG Pipeline 分別量化「檢索」與「生成」兩大面向的表現，並找出性能瓶頸。
- 從一批原始文本（例如維基文本）建立 Knowledge Graph 節點，為每個節點擷取語意特徵（標題、關鍵詞、摘要、向量）。
- 設計並運行一組 transforms（包括並行階段），以自動化建立節點間的語意關聯（overlap / cosine / jaccard 等），並將結果保存為可重現的 KG 檔案。
- 依據 KG 的關聯結構，準備 Single-hop 測試集並為未來的 Multi-hop 合成做鋪陳。
- 解讀並運用 Noise Sensitivity、Faithfulness、Answer Relevance 等指標來評估模型在有雜訊/錯誤資訊情況下的穩健性，將評估結果納入模型迭代與回歸測試流程。

---

## 🧠 核心設計原則

- 數據驅動：以指標變化作為優化依據，而非僅靠主觀檢視。
- 模組化與可重複性：Extractors、Relationship Builders 與 transforms 可重用與組合，便於在不同語料或領域間遷移。
- KG-first 思維：以知識圖譜捕捉文件間隱性連結，提升 Multi-hop 測試題的挑戰性與多樣性。
- 指標多維並用：單一指標不足以全面描述系統表現，應協同觀察以避免誤判。

---

## 🛠️ 技術棧（概要）

- RAGAS（v0.4+）
- LLM-as-a-Judge：Ollama（範例中使用 gpt-oss:120b-cloud）
- Embeddings：HuggingFace（BAAI/bge-m3 或等效模型）
- 文件載入：LangChain DirectoryLoader
- 繁簡轉換：OpenCC（用於中文語料正規化）
- 資料來源示例：Wikipedia API（中文頁面）
- KG 元件：HeadlinesExtractor / HeadlineSplitter / KeyphrasesExtractor / SummaryExtractor / EmbeddingExtractor / OverlapScoreBuilder / CosineSimilarityBuilder / JaccardSimilarityBuilder
- 執行管理：RunConfig（控制併發、timeout、重試等）

---

## 資料準備與產出（高階說明）

- 本次示例以多篇中文維基文章為語料，透過 Extractors 與 Relationship Builders 建立 single-hop Knowledge Graph，並將其儲存為可供後續合成與測試使用的 JSON 格式（範例檔案：week_5/knowledge_graph_single_hop.json）。
- 所產生的 KG 可作為下一階段 Multi-hop 測試集合成的輸入，或作為檢索索引與 QA pipeline 的語意圖層。

---

若你正在構建或評估一個 RAG 系統，本週內容會讓你具備把「質性觀察」轉為「可量化指標」的能力，並能用系統化的資料處理流程產生穩定且可重現的測試集，進一步提升模型在真實檢索情境下的可靠性與穩健性。