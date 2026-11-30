---
title: "MQTT 監視"
---
# MQTT 監視

## 概要
MQTT監視は、IoTデバイスなどで広く使われているMQTTブローカーに接続し、その状態を監視する機能です。ブローカー自体の生存確認を行う「接続確認」と、指定したトピック（Topic）に届くデータを待ち受けて検証する「サブスクライブ（購読）」の2つの動作モードがあります。

## ポーリング設定
- **種別**: `mqtt`
- **モード**: 
    - `connect`: ブローカーへの接続確認。
    - `twagent`: `twagentneo` エージェントの死活・リソース・トラフィック・AI脅威・SCAを監視。（**TWSNMP NEO 専用**、FK / FC は未対応）
    - それ以外 (通常は `subscribe`): メッセージの受信待ち。受信したメッセージを検証します。
- **パラメータ**: 
    - `ブローカーURL`: (例: `tcp://192.168.1.1:1883`, `ssl://mqtt.example.com:8883`)
    - 空欄の場合は、ノードのIPアドレスを使用して `tcp://<ノードIP>:1883` に接続します。
    - `ssl://...` で始まるURLの場合、システム設定の証明書（CA証明書、クライアント証明書/鍵）を使用してTLS接続を行います。
    - `ssl://...,insecure` と指定すると、証明書の検証をスキップします。
    - ※ 認証用のユーザ名とパスワードは、**ノードの設定**から取得されます。
- **フィルター**: 
    - 購読するトピック名（例: `sensor/temp`, `device/#`）。
- **抽出条件**: 
    - ペイロード（受信データ）の解析方法を指定します。
    - `jsonpath`: JSONデータから特定の値を抽出。
    - `goquery`: HTML/XMLデータからCSSセレクタで抽出。
    - `getBody`: ペイロード全体をそのまま取得。
    - Grokパターン名: 事義定義されたGrokパターンで値を抽出。
- **スクリプト**: 
    - **共通変数**: `topic`, `payload`
    - **connectモード**: `rtt` (接続にかかった時間：ナノ秒)
    - **抽出条件に応じた関数/変数**:
        - `jsonpath("$.path")`: JSONPathでの抽出。
        - `goquery("selector")`: CSSセレクタでの抽出。
        - `getBody()`: ボディ全体の取得。
        - Grokパターンの場合は、名前付きキャプチャの結果が変数名として展開されます。
    - **共通スクリプト関数/変数**:
        - `setResult("name", value)`: 独自の結果を保存。
        - `getResult("name")`: 前回の結果を取得。
        - `setLevel("level")`: 状態（normal, warn, high, low, off）を直接指定.
        - `iterval`: ポーリング間隔（秒）。
        - `<変数名>_last`: 前回の実行時の変数の値。

## 活用例
- **ブローカー生存確認**: `connect` モードでブローカーが稼働しているか監視。
- **センサーデータの検証**: `subscribe` モードでトピックを監視し、温度が一定以上になったら異常とする。
- **デバイス死活監視**: デバイスが定期的に送信するトピックを監視（LWTなど）。
- **`twagentneo` 監視（TWSNMP NEO 専用）**: パラメータに `local`（内蔵ブローカー等）を指定し、以下のトピックとスクリプトでエージェントを統合監視できます。
  - 死活監視（`twsnmpneo/agent/+/status`）: `status == 'online' && ageSec < 600`
  - リソース監視（`twsnmpneo/agent/+/metrics`）: `cpu_percent < 90.0 && mem_percent < 90.0 && disk_used_percent < 95.0`
  - NICトラフィック監視（`twsnmpneo/agent/+/interface`）: `errors < 10.0`
  - AI脅威・FIM監視（`twsnmpneo/agent/+/alert`）: `threatCount == 0 && compCount == 0 && fimCount == 0 && scaCount == 0`
  - 構成監査(SCA)監視（`twsnmpneo/agent/+/sca`）: `scaCount == 0`
