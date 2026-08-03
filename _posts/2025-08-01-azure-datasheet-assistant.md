---
title: "從零組裝一台 Azure AI 資料手冊助理"
date: 2025-08-01
permalink: /posts/2025/08/azure-datasheet-assistant/
tags:
  - Azure
  - LLM
  - RAG
  - AIoT
categories:
  - Cloud AI
excerpt: "如何把內部資料庫、Azure OpenAI 與 Document Intelligence 串成可查詢的電子零件資料手冊助手，並把百份文件的檢索壓到約一分鐘。"
---

在工研院的專案裡，工程師常需要對照大量電子零件 datasheet。傳統做法是開 PDF、搜關鍵字、再人工比對參數——慢，也容易漏。

這篇文章整理我實作 **AI-powered datasheet query assistant** 時的架構與取捨。

## 問題定義

目標很單純：

1. 支援被動、主動、機構等 **30+** 類型零件
2. 同時查內部庫與外部網頁資料
3. 單一零件查詢與零件比較都要可用
4. 百份資料手冊的批次檢索盡量壓到 **約 1 分鐘**

## 系統拼圖

核心服務大致分四層：

| 層級 | 角色 | 技術 |
|------|------|------|
| Ingest | 解析 PDF / 表格 | Azure Document Intelligence |
| Index | 結構化 + 向量索引 | 內部 DB + 搜尋索引 |
| Reason | 問答與比較 | Azure OpenAI |
| Serve | API / Chat UI | FastAPI 或內部 ChatBot |

流程可以想成：

```text
PDF / Web
   ↓ Document Intelligence
結構化欄位 + 片段文字
   ↓ Indexing
可檢索知識庫
   ↓ Prompt + Tools
答案 / 比較表 / 引用來源
```

## 為什麼不只丟整份 PDF 給 LLM？

直接塞全文會遇到：

- **Context 長度**不夠穩定
- 表格參數容易被「講得很像，但其實錯」
- 無法保證引用來源

用 Document Intelligence 先抽欄位，再讓 LLM 在「已驗證的片段」上推理，準確率會穩很多。實務上我們在零件比較與單件查詢可達到 **80%+** 的可用準確度（以內部驗收標準）。

## Prompt 與工具設計小技巧

1. **先檢索、再生成**：禁止模型在沒有來源時瞎編參數
2. **比較模式**獨立成 tool：輸出固定欄位表（額定電壓、封裝、容差…）
3. **來源必回**：每個關鍵數字都附文件 ID / 頁碼
4. **失敗可重試**：解析失敗時降級成「關鍵段落摘要」而不是整份放棄

## 部署備註

這類服務放在 **Azure VM** 上很好維運：模型呼叫走 Azure OpenAI，文件解析走 Document Intelligence，應用本體用 Docker 打包後就能水平擴。

## 結語

「會聊天」不是重點；重點是把 **文件理解 → 檢索 → 受約束生成** 串成一條可靠管線。下一篇可以再寫如何把這套助手升級成帶工具呼叫的 Agent。
