---
title: "SNMP MIB監視"
---
# SNMP MIB監視

## MIB Counter

SNMPのカウンタ（Counter32/Counter64）は累積値であるため、単発の取得値ではなく「差分」や「単位時間あたりの変化量」を監視することが重要です。

### 1. 概要
指定したMIBオブジェクト（OID）の値を取得し、前回取得時との差分や、1秒あたりの変化率を計算します。
主にインターフェイスの通信量、エラー数、ディスクI/Oなどの累積値を監視する際に使用します。

### 2. ポーリング設定
- **種別**: `snmp`
- **モード**:
    - `ps`: 単位時間（1秒）あたりの変化量（Rate）を計算します。
    - `delta`: 前回取得時との単純な差分を計算します。
- **パラメータ**: 取得対象のMIBオブジェクト名またはOID。カンマ区切りで複数指定可能です（例: `ifInOctets.1,ifOutOctets.1`）。
- **スクリプト**: 取得結果を判定するJavaScript。

### 3. 取得結果 (PE.Result)
取得したMIB名（またはOID名）をキーとして、以下の値が格納されます。

- **`[MIB名]`**: 今回取得した生の値（累積値）
- **`[MIB名]_Delta`**: 前回との差分（`delta`モードおよび`ps`モードで有効）
- **`[MIB名]_PS`**: 1秒あたりの変化量（`ps`モードで有効）
- **`sysUpTime`**: 対象機器の起動時間（`ps`モードでの時間計算に使用）
> [!NOTE]
> `ps` モードでの計算式： `(今回の値 - 前回の値) * 100 / (今回のsysUpTime - 前回のsysUpTime)`
> ※SNMPのsysUpTimeは100分の1秒単位であるため、100を掛けています。

### 4. JavaScript 判定例
- **パラメータ**: `ifInOctets.1`
- **スクリプト**: `ifInOctets_PS < 10000000` (10Mbps未満なら正常)

---

## プロセス監視

対象機器上で動作している特定のプロセスを名前で監視し、プロセス数やプロセスの再起動（PIDの変化）を検知します。

### 1. 概要
ホストリソースMIB（RFC 2790）の `hrSWRunTable` を使用して、稼働中のプロセスを調査します。
プロセス名が正規表現フィルタに一致するものをカウントし、さらにPID（プロセスID）の合計値を記録することで、プロセスが入れ替わった（再起動した）ことを検知できます。

### 2. ポーリング設定
- **種別**: `snmp`
- **モード**: `process`
- **パラメータ**: 通常は空欄（内部で `hrSWRunName` OIDを使用します）。
- **フィルター**: 監視対象のプロセス名を指定する正規表現（例: `^nginx$`, `.*java.*`）。
- **スクリプト**: 判定条件を記述します。

### 3. 取得結果 (PE.Result)
- **`count`**: フィルターに一致したプロセスの数。
- **`pidSum`**: 一致したプロセスのPIDの合計値。
- **`changed`**: 前回取得した `pidSum` と異なる場合に `1`、同じなら `0`。

---

## TCP コネクション監視

SNMPを使用して、対象機器のTCP接続数や接続状態を確認します。

### 1. 概要
標準的なMIB-II (RFC 1213) の `tcpConnTable` を走査し、条件に一致するコネクションの数をカウントします。特定のサービスへの接続数や、確立されているセッションの総実数を監視するのに適しています。

### 2. ポーリング設定
- **種別**: `snmp`
- **モード**: `count`
- **パラメータ**: 監視対象のテーブルオブジェクト名。通常は `tcpConnState` を指定します。
- **フィルター**: 監視したい状態に対応する値の正規表現。
- **スクリプト**: 判定条件（例: `count < 100`）。

---

## LANポート トラフィック監視

ネットワークインターフェイス（LANポート）の通信量（スループット）、パケット数、エラー数を詳細に測定します。

### 1. 概要
SNMPのインターフェイスMIB (`ifTable` および `ifXTable`) を使用して、指定したインデックスのポート情報を取得します。
TWSNMPは、対象機器がサポートしていれば自動的に **64ビットカウンター (HC)** を使用するため、1Gbpsを超える高速なインターフェイスでも正確に測定可能です。

### 2. ポーリング設定
- **種別**: `snmp`
- **モード**: `traffic`
- **パラメータ**: 監視対象の `ifIndex` （自動発見テンプレートでは `$i`）。
- **スクリプト**: しきい値判定を記述します。

### 3. 取得結果 (PE.Result)
以下の合計値および単位時間あたりの変化量が自動的に計算されます。

- **`bps`**: 受信通信速度 (bits per second) (単位: bit/s)
- **`obps`**: 送信通信速度 (bits per second) (単位: bit/s)
- **`pps`**: 受信パケット数 (packets per second) (単位: pkt/s)
- **`opps`**: 送信パケット数 (packets per second) (単位: pkt/s)
- **`eps`**: 受信エラー数 (errors per second) (単位: err/s)
- **`bytes`**: 受信総バイト数（差分） (単位: bytes)
- **`outBytes`**: 送信総バイト数（差分） (単位: bytes)
- **`erros`**: 受信エラー総数（差分） (単位: packets)

---

## Cisco Wi-Fi・内部温度・モバイル回線テンプレート (TWSNMP FK v2.9.0〜)

TWSNMP FK v2.9.0 では、無線LAN・機器温度・セルラー回線監視向けの組み込み SNMP テンプレートが追加され、**障害許容時間（`FailTolerance`）**／**復旧許容時間（`RepairTolerance`）**と組み合わせた誤報抑制の設定例としても活用できます。

| テンプレート名 | モード | 主なパラメータ / MIB | 判定スクリプト例 | 許容時間設定 |
| --- | --- | --- | --- | --- |
| Cisco WLC Wi-Fi クライアント過負荷監視 | `get` | `bsnDot11EssNumberOfMobileStations.1` (`AIRESPACE-WIRELESS-MIB`) | `bsnDot11EssNumberOfMobileStations < 50` | 障害許容 300秒 / 復旧許容 120秒 |
| Cisco WLC Wi-Fi クライアントゼロ検知（サイレント障害） | `get` | `bsnDot11EssNumberOfMobileStations.1` (`AIRESPACE-WIRELESS-MIB`) | `bsnDot11EssNumberOfMobileStations > 0` | 障害許容 1800秒 |
| Cisco 機器内部温度監視 | `stats` | `ciscoEnvMonTemperatureStatusValue` (`CISCO-ENVMON-MIB`) | `avg < 65` | 障害許容 180秒 |
| モバイル回線 (LTE/5G) 電波品質監視 | `get` | `c3gCurrentGsmRssi.1` (Cisco WAN 3G/LTE MIB) | `c3gCurrentGsmRssi > -115` | 障害許容 300秒 / 復旧許容 120秒 |

> [!NOTE]
> TWSNMP FK v2.10.0 では `mib.txt` の Cisco EnvMon MIB OID が修正されています。
