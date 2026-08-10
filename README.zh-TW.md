# RelayHearth

[English](./README.md) | [简体中文](./README.zh-CN.md) | [繁體中文](./README.zh-TW.md)

`RelayHearth` 是一個開源、可自建部署的智慧家居與監控平台，核心路線圍繞 `ESP32` 裝置、`MQTT`、本地邊緣中樞與 Rust 終端客戶端。它面向的是使用者自行擁有與維護的部署，而不是共用型公有雲服務。

## 預期核心能力

目前規劃中的使用者能力主要包括：

- 基於 `ESP32` 的感測、開關、監控與輕量執行節點
- 裝置節點的 `Wi-Fi` 連線與配網
- 節點、中樞服務與控制介面之間的本地 `MQTT` 訊息流
- 以區域網路內控制與監控作為第一階段運行基線
- 基於 `clap` 與 `ratatui`、用於設定、監控與手動控制的 Rust CLI / TUI
- 以 `PostgreSQL` 為基礎的歷史、事件與狀態資料儲存
- 針對受支援裝置的 bootloader 型 OTA 升級路徑

## 部署模型

`RelayHearth` 的定位是自建部署。
第一階段預設只考慮你自己網路內部的區域網路使用。
後續是否支援你從區域網路外存取自己的部署，可以作為後續方向再評估，但不屬於第一階段穩定承諾。
專案不打算做成多租戶的公用雲平台。

## 未來方向

以下方向很重要，但不會取代專案的基線主線：

- 可選的區域網路外遠端存取能力
- 面向機械臂等高階設備的可選 `ROS 2` 橋接
- 受控自動化工作流中的 `MCP` 整合
- 進階機器人或任務策略的 `RL` 實驗
- 語音輸入與語音辨識
- `LLM` 輔助控制、摘要與操作流程
- 面向使用者自有部署的 `LLM + MCP` 協同控制能力
- 可選的圖形客戶端，包括後續再評估的 `Qt` 桌面 / 平板控制台

## 當前狀態

`公開規劃中 / 倉庫早期搭建階段`

`RelayHearth` 現在並不是一個已經完工的成品倉庫。
目前倉庫更像這個專案的公開主倉，主要用於對外說明專案方向、範圍與後續組件分工。
具體的韌體、邊緣服務與控制台實作，會隨著階段推進逐步進入倉庫。

## 公開入口

- [`hardware/README.md`](./hardware/README.md)：節點與網關的公開硬體說明
- [`firmware/README.md`](./firmware/README.md)：`ESP32` 裝置側相關公開說明
- [`edge/README.md`](./edge/README.md)：本地中樞 / 邊緣側概覽
- [`apps/terminal-console/README.md`](./apps/terminal-console/README.md)：第一階段 CLI / TUI 控制端
- [`apps/qt-console/README.md`](./apps/qt-console/README.md)：後續可選的圖形客戶端方向
- [`robotics/README.md`](./robotics/README.md)：可選的機器人擴充方向
- [`docs/README.md`](./docs/README.md)：公開文件入口

## 現在可以期待什麼

如果你現在造訪這個倉庫，最值得期待的是：

- 清晰的專案方向
- 穩定的智慧家居主線範圍
- 公開的裝置、中樞與控制台角色說明
- 主線平台與未來高階擴充之間清楚的邊界

如果你現在期待的是「倉庫裡已經有完整可運行實作」，那這個專案目前還沒有到那個階段。

## 現階段不打算把它做成什麼

- 通用型公有雲 IoT 服務
- 透過 `MQTT` 直接承擔機械臂即時閉環控制
- 為不相關使用者提供共用的公用平台
- 在核心主鏈路穩定前就承諾大範圍相容性
- 一開始就以 `RL`、`LLM` 或 agent 作為專案主敘事

## 貢獻

在做較大改動前先看 [`CONTRIBUTING.md`](./CONTRIBUTING.md)。

## 授權

本倉庫採用 Apache License 2.0。
