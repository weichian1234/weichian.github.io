---
title: "Edge AI 模型上板：Hailo / ARMNN 的實務路徑"
date: 2025-07-15
permalink: /posts/2025/07/edge-ai-hailo-armnn/
tags:
  - Edge AI
  - Hailo
  - ARMNN
  - Embedded
categories:
  - AIoT
excerpt: "從 MTK Genio 開機、ARMNN 物件偵測，到 HailoRT 模型轉換與推論——整理一段可複用的 Edge AI 上板 checklist。"
---

邊緣裝置上的 AI 跟雲端差很多：算力有限、工具鏈碎、驅動版本敏感。這篇整理我在工研院實習期間，在 **MTK Genio** 系列板上把模型跑起來的實務路徑。

## 板上環境

常見起步組合：

- 板子：MT8365、Genio 350 / 510
- OS：Ubuntu 或 Yocto
- 推理 runtime：ARMNN、HailoRT、NeuroPilot（視 SoC / 加速器而定）

先把系統裝穩，再談模型——很多「模型不能跑」其實是 kernel module / 函式庫路徑問題。

## 路徑 A：ARMNN 快速驗證

ARMNN 適合先在 CPU / GPU 路徑上驗證流程是否通：

1. 安裝 ARMNN 與依賴
2. 準備 ONNX / TFLite 模型
3. 跑官方或自製的 object detection demo
4. 量測 latency / FPS，確認 pipeline（decode → preprocess → infer → postprocess）沒斷

這步的價值是：**先證明「板上能推論」**，再決定要不要上專用加速器。

## 路徑 B：HailoRT 轉換與推論

若目標是 Hailo 加速器：

```text
訓練好的模型
   ↓ 轉換工具鏈
Hailo 可執行格式
   ↓ HailoRT
板上推論
```

實務注意：

- 輸入尺寸、量化設定要和訓練時一致
- 前後處理常被忽略，卻是 FPS 殺手
- 轉換失敗時，先確認算子是否被 runtime 支援，而不是先怪驅動

## Checklist（建議照順序）

1. 板子能 SSH、有穩定電源與散熱
2. 系統映像版本與 BSP 文件對得上
3. 用簡單模型（例如小 CNN）打通 runtime
4. 再導入目標偵測模型
5. 量測端到端延遲，而不是只看純推論時間
6. 文件化：映像版本、模型版本、轉換參數

## 結語

Edge AI 最花時間的往往不是「準確率再擠 1%」，而是把 **系統、驅動、轉換、前後處理** 收斂成可重現流程。把這份 checklist 當圖鑑進化條件，之後換板或換模型會快很多。
