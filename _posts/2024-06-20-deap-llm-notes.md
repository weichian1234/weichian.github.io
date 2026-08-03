---
title: "用 LLM 抽取攻擊生命週期：DEAP-LLM 筆記"
date: 2024-06-20
permalink: /posts/2024/06/deap-llm-notes/
tags:
  - LLM
  - Cybersecurity
  - MITRE
  - NLP
categories:
  - Research
excerpt: "碩論 DEAP-LLM 的核心想法：從 CTF write-up 自動抽取並對應 MITRE 攻擊生命週期，處理資料不平衡與細節抽取困難。"
---

碩士論文做的是 **DEAP-LLM**：一個可重現的框架，用來從 CTF write-up 抽取攻擊手法，並對應到 MITRE 攻擊生命週期。

這篇不是論文全文，而是把「為什麼需要它、怎麼切問題」寫成工程師也能用的筆記。

## 為什麼要自動化？

安全研究與紅隊報告常以長文描述攻擊步驟。若要大量整理成 MITRE 生命週期／技術對應，人工標註成本很高，也難一致。

痛點通常有兩個：

1. **資料不平衡**：某些 tactic / technique 樣本很少
2. **細節抽取難**：文章寫得很散文，模型容易抓到關鍵字卻對錯階段

## DEAP-LLM 在做什麼？

高層流程：

```text
CTF write-up
   ↓ 前處理 / 分段
候選攻擊描述
   ↓ Enhanced-LLM 對應
MITRE lifecycle / technique 標註
   ↓ 回饋到資料集
更完整、可重現的標註集合
```

重點不在「讓模型一次答完」，而在：

- 把抽取與 mapping 拆成可驗證步驟
- 在資料不足時，用模型輔助擴充，而不是假裝資料已經夠
- 讓結果可重現（同一輸入、同一設定，應對出可比對輸出）

## 實務啟發（做 Agent / RAG 也適用）

1. **先定義 ontology**：MITRE 就是現成的標籤體系
2. **拆任務**：抽取 ≠ 分類 ≠ 對應，混在一個 prompt 裡容易糊
3. **接受模型上限**：能力不夠時，框架要能「降級」成半自動，而不是全崩
4. **評估要對齊用途**：看的是 lifecycle 對應是否有用，不是只看 BLEU

## 結語

LLM 很適合當「標註加速器」，但不該被當成「唯一真相來源」。DEAP-LLM 的價值在於把安全文本轉成可累積的結構化知識——這跟現在做 RAG / Agent 時「先結構、再生成」的精神是同一條路。
