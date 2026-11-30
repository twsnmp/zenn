---
title: "リファレンス"
---

## データストア内のファイル・フォルダ

データフォルダ内に以下のファイルやディレクトリが保存・参照されます。カスタマイズやバックアップにご利用ください。

- `twsnmpfk.db`: データベースファイル（bbolt形式。マップ構成、ノード、ポーリング、アイコン、各種設定などを保存）。
- `logs/*`: Apache Parquet形式のログデータ（日次パーティション `date=YYYY-MM-DD/*.parquet` として保存）。
- `extmibs/*`: 追加MIBファイル（起動時に自動で読み込まれます）。
- `mib.txt`: カスタムMIB定義ファイル（配置時に優先読み込み）。
- `sigma/*`: カスタムSigmaルールファイル（YAML形式。`sigma/config/` にフィールドマッピング設定を配置可能）。
- `cmd/*`: コマンドポーリングや障害時/復帰時アクションで実行する外部コマンド・スクリプトの配置先。
- `polling.json`: カスタムポーリングテンプレート定義ファイル。
- `nodedetect.json`: ノード種別自動判定のカスタムルール定義ファイル。
- `services.txt` / `mac-vendors-export.csv`: サービスポート定義・MACベンダーOUI定義の上書き用ファイル。
- `geoip.mmdb`: GeoIPデータベースファイル（地図表示、経路分析、IP位置特定で利用）。
- `.twsnmpfk.ini`: 起動パラメータを記述する設定ファイル。

## 起動パラメータ

コマンドラインから指定可能なオプションです（`--help` でも一覧を確認できます）。

### 基本・表示・動作設定
| パラメータ | 説明 | デフォルト |
| --- | --- | --- |
| `-datastore` | データフォルダのパス | （起動時選択） |
| `-lang` | 表示言語（`en` または `ja`/`jp`） | （設定/OS言語） |
| `-kiosk` | キオスクモード（フレームレス・フルスクリーン表示） | `false` |
| `-lock` | マップ編集の無効化とページロック（`map` または `loc`） | `""` |
| `-maxDispLog` | 画面に表示するログの最大件数 | `10000` |
| `-ping` | PING送信モード（`icmp` または `udp`） | `""` |

### 受信サーバーポート
| パラメータ | 説明 | デフォルト |
| --- | --- | --- |
| `-syslogPort` | Syslog受信ポート | `514` |
| `-trapPort` | SNMP TRAP受信ポート | `162` |
| `-netflowPort` | NetFlow受信ポート | `2055` |
| `-sFlowPort` | sFlow受信ポート | `6343` |
| `-sshdPort` | SSHサーバーポート | `2022` |
| `-tcpdPort` | TCPログサーバーポート | `8086` |
| `-otelGRPCPort` | OpenTelemetry gRPC受信ポート | `4317` |
| `-otelHTTPPort` | OpenTelemetry HTTP受信ポート | `4318` |
| `-mqttTCPPort` | MQTTサーバーTCPポート | `1883` |
| `-mqttWSPort` | MQTTサーバーWebSocketポート | `1884` |
| `-notifyOAuth2Port` | 通知OAuth2リダイレクトポート | `8180` |

### TLS証明書・アクセス制御
| パラメータ | 説明 | デフォルト |
| --- | --- | --- |
| `-clientCert` / `-clientKey` / `-caCert` | TLS / gRPCクライアント用証明書・秘密鍵・CA証明書パス | `""` |
| `-otelCert` / `-otelKey` / `-otelCA` | OpenTelemetryサーバー用証明書・秘密鍵・CA証明書パス | `""` |
| `-mcpCert` / `-mcpKey` | MCPサーバー用証明書・秘密鍵パス | `""` |
| `-mqttCert` / `-mqttKey` | MQTTサーバー用証明書・秘密鍵パス | `""` |
| `-mqttFrom` | MQTTクライアント接続許可IP | `""` |
| `-mqttUsers` | MQTT接続ユーザー名・パスワード | `""` |

### データベースの最適化（コンパクション）
コマンドライン引数として `compact` サブコマンドを指定することで、bboltデータベースファイルのサイズ最適化を行えます。

```bash
twsnmpfk compact <元のDBパス> <出力先DBパス>
```

## 設定ファイル例 (`.twsnmpfk.ini`)

データフォルダ直下に `.twsnmpfk.ini` を配置すると、起動時のデフォルトパラメータを設定できます。

```ini
# 基本設定
lang=ja
# kiosk=true
# lock=map
# maxDispLog=10000
# notifyOAuth2Port=8180

[logger]
syslogPort=8514
trapPort=8162
netflowPort=2056
sFlowPort=6343
sshdPort=2022
tcpdPort=8086

[OTel]
otelGRPCPort=4317
otelHTTPPort=4318
# otelCert=/path/to/cert.pem
# otelKey=/path/to/key.pem
# otelCA=/path/to/ca.pem

[client]
# clientCert=/path/to/client.crt
# clientKey=/path/to/client.key
# caCert=/path/to/ca.crt

[MCP]
# mcpCert=/path/to/mcp.crt
# mcpKey=/path/to/mcp.key

[MQTT]
mqttTCPPort=1883
mqttWSPort=1884
# mqttCert=/path/to/mqtt.crt
# MqttKey=/path/to/mqtt.key
# mqttFrom=192.168.1.0/24
# MqttUsers=user:pass
```
