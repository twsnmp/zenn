---
title: "OpenTelemetry (OTel) 監視"
---
# OpenTelemetry (OTel) 監視

> [!NOTE]
> **対応バージョン**: TWSNMP FK / TWSNMP NEO で利用可能です。**TWSNMP FC は未対応**です。

## 1. 概要

OpenTelemetry (OTel) コレクターまたは計測対象アプリケーションから TWSNMP（OTLP レシーバー）に送信されたメトリクスおよび分散トレースを監視します。

外部へ能動的にリクエストを送るのではなく、TWSNMP のデータストアに蓄積された OTel テレメトリを定期的に評価し、メトリクス閾値超過、トレースのエラー率・レイテンシ悪化、テレメトリの受信途絶（ハートビート切れ）を検知します。

## 2. ポーリング設定

- **種別**: `otel`
- **モード**:
  - `metric` (デフォルト / 空欄): 受信済み OpenTelemetry メトリクスの最新データポイントを監視します。
  - `trace`: 分散トレースのスパンを集計し、エラー率やレイテンシ（平均・最大・P95）を監視します。
  - `heartbeat` (または `last`): メトリクスまたはトレースの最終受信時刻からの経過時間を監視し、送信元の停止や通信断を検知します。
- **パラメータ**: 監視対象を絞り込む条件を `key=value` のカンマ区切り、または位置指定（`host,service,scope,name`）で指定します。
  - `host`: ホスト名（例: `host=web-01`）
  - `service`: サービス名（例: `service=frontend`）
  - `scope`: 計測スコープ名（例: `scope=github.com/my/pkg`）
  - `name`: メトリクス名またはスパン名（例: `name=jvm_memory_used`）
  - （位置指定の例: `web-01,frontend,,jvm_memory_used`）
- **フィルター**: `heartbeat` (`last`) モード時に、タイムアウト判定の閾値（秒）を数値文字列で指定します（例: `300`）。省略時は「ポーリング間隔 × 2」秒になります。
- **スクリプト**: 取得した変数を用いた判定ロジックを JavaScript で記述します。

## 3. 取得結果 (PE.Result)

### `metric` モード時
- **`gauge`**: 最新データポイントの Gauge 値
- **`sum`**: 最新データポイントの Sum 値
- **`min`**: 最新データポイントの最小値
- **`max`**: 最新データポイントの最大値
- **`count`**: データポイント数または総カウント
- **`lastTime`**: 最終データポイントのタイムスタンプ（ナノ秒）
- **`elapsed`**: 最終データポイントからの経過時間（秒）

### `trace` モード時
前回ポーリング時刻（初回は過去 `PollInt` 秒）から現在までに受信したスパンを集計します。

- **`count`**: 対象となったスパン総数
- **`error`**: エラーと判定されたスパン数（`error=true`、`status_code=ERROR`、HTTP 400以上、gRPC非0ステータス等）
- **`errorRate`**: エラー率（%：`error / count * 100`）
- **`avgDur`**: 平均処理時間（秒）
- **`maxDur`**: 最大処理時間（秒）
- **`p95Dur`**: 95パーセンタイル処理時間（秒）
- **`lastTime`**: 集計終了時刻（ナノ秒）

> [!TIP]
> `trace` モードでスクリプトを空欄にした場合、`error > 0`（エラーが1件以上）で障害状態になります。

### `heartbeat` / `last` モード時
- **`elapsed`**: 該当するメトリクスまたはトレースを最後に受信してからの経過時間（秒）
- **`lastTime`**: 最終受信時刻（ナノ秒）
- **`threshold`**: フィルターから解釈されたタイムアウト閾値（秒、スクリプト内変数）

> [!TIP]
> `heartbeat` モードでスクリプトを空欄にした場合、`elapsed > threshold` で障害状態になります。

## 4. JavaScript 判定例

### メトリクス値（Gauge）の閾値監視
- **モード**: `metric`
- **パラメータ**: `service=app,name=jvm_memory_used`
- **スクリプト**: `gauge < 80.0`

### トレースのエラー率と P95 レイテンシ監視
- **モード**: `trace`
- **パラメータ**: `service=frontend`
- **スクリプト**: `errorRate < 5.0 && p95Dur < 1.0`

### テレメトリ受信途絶（ハートビート）監視
- **モード**: `heartbeat`
- **パラメータ**: `service=backend`
- **フィルター**: `300`
- **スクリプト**: `elapsed < threshold`

## 5. 注意点

- **OTLP レシーバーの有効化**: システム設定等で TWSNMP の OpenTelemetry (OTLP) 受信機能を有効にし、監視対象や OTel Collector からデータを送信している必要があります。
- **対象未検出時**: 指定条件に合致するメトリクスがまだ受信されていない場合、ポーリングは失敗（`unknown` または指定レベル）となります。
