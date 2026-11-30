---
title: "地球環境・防災・宇宙天気監視 (Env)"
---
# 地球環境・防災・宇宙天気監視 (Env)

> [!NOTE]
> **対応バージョン**: TWSNMP FK / TWSNMP NEO で利用可能です。**TWSNMP FC は未対応**です。

## 1. 概要

P2P地震情報、気象庁（JMA / LIDEN）、USGS 地震情報、NOAA 宇宙天気（太陽フレア・Kp指数）、Open-Meteo 気象データなどのオープンAPIを定期取得し、拠点周辺の自然災害リスクや気象・宇宙天気の異常を監視するポーリングです。

複数ノードへ設定した場合でも、内部の共有キャッシュと `singleflight` 機構により外部APIへの過剰なリクエストを自動的に抑制します（最小TTL保護およびエラー時の Stale キャッシュフォールバック付き）。

## 2. ポーリング設定

- **種別**: `env`
- **モード**:
  - `quake` (`earthquake`): 地震情報（震度・マグニチュード・震源距離・津波情報）を監視します。
  - `liden` (`lightning`): 拠点周辺の落雷状況（落雷数・最接近距離）を監視します。
  - `space` (`solar`, `swpc`): 太陽X線フラックス（太陽フレア等級）および地磁気嵐指数（Kp指数 / Gスケール）を監視します。
  - `weather` (`openmeteo`): 気温・湿度・現地気圧・3時間気圧変化量・CAPE（対流有効位置エネルギー）・風速・突風・降水量・天気コードを監視します。
- **パラメータ**: `key=value` のカンマ区切り形式で指定します。

### 共通の座標指定と自動解決
`quake`, `liden`, `weather` モードでは、監視対象地点の座標を以下の優先順位で自動解決します（位置情報画面でノードを地図配置済みであれば `lat`/`lon` の指定は省略可能です）。

1. `Params` 内の明示指定（`lat=35.6895,lon=139.6917`）
2. ノードの位置情報（`NodeEnt.Loc`）
3. ノードの IP アドレスからの GeoIP 解決
4. マップ設定の地図中心座標（デフォルトは東京）

### モード別の主なパラメータ
- **`quake` モード**:
  - `source`: `auto`（日本域内は `p2p`、海外は `usgs` を自動選択）, `p2p`（P2P地震情報 API v2）, `jma`（気象庁防災情報）, `usgs`（USGS 全世界対応）
  - `pref`: 都道府県フィルター
  - `area`: 地域名フィルター
  - `max_age`: 監視対象とする地震発生からの経過秒数上限
  - `radius`: 対象とする震源距離の上限（km）
- **`liden` モード**:
  - `source`: `auto`（日本域内は気象庁 LIDEN、海外は Open-Meteo 雷予測を使用）, `openmeteo`
  - `radius`: 監視半径（km、例: `20`）
  - `warn_radius`: 接近警戒半径（km、例: `10`）
- **`space` モード**:
  - `target`: 対象種別フィルター（省略時はフレア・Kp指数の両方を取得）
  - `xray_url` / `kp_url`: 参照先URLの上書き指定
- **`weather` モード**:
  - `url`: Open-Meteo API URL の上書き指定
  - `sync_env_report`: `false` または `0` を指定すると環境センサーレポートへの同期を無効化（デフォルトは有効）

## 3. 取得結果 (PE.Result)

### `quake` モード時
- **`intensity`**: 対象地域または推定の震度（数値）
- **`max_intensity`**: 地震の最大震度
- **`mmi`**: 改正メルカリ震度階級（USGS等）
- **`tsunami`**: 津波警報・注意報フラグ（`0` または `1`）
- **`magnitude`**: マグニチュード
- **`depth_km`**: 震源の深さ (km)
- **`distance_km`**: 監視拠点から震源までの距離 (km)
- **`elapsed_sec`**: 発生からの経過秒数
- **`quake_time`**: 発生時刻（文字列）
- **`hypocenter`**: 震源地名（文字列）
- **`source`**: 使用されたデータソース名（`p2p`, `jma`, `usgs` 等）

### `liden` モード時
- **`strike_count`**: 監視半径（`radius`）内の落雷総数
- **`close_count`**: 接近警戒半径（`warn_radius`）内の落雷数
- **`cg_count`**: 対地雷（Cloud-to-Ground）の数
- **`ic_count`**: 雲放電（Intra-Cloud）の数
- **`nearest_km`**: 最接近落雷までの距離 (km)
- **`national_count`**: 全国（取得範囲全体）の落雷総数
- **`cape`**: 大気不安定度 CAPE（Open-Meteo 使用時）
- **`weather_code`**: WMO 天気コード（Open-Meteo 使用時）
- **`obs_time`**: 観測時刻（文字列）

### `space` モード時
- **`xray_flux`**: GOES X線フラックス（$\text{W/m}^2$）
- **`flare_score`**: フレア等級の対数スコア（例: Cクラス=`2.x`, Mクラス=`3.x`, Xクラス=`4.x`）
- **`flare_class`**: フレア等級文字列（例: `M1.5`, `X2.0`）
- **`kp_index`**: 地磁気 Kp 指数（0〜9）
- **`g_scale`**: NOAA 地磁気嵐スケール（G0〜G5 の数値 `0`〜`5`）

### `weather` モード時
- **`temp`**: 気温（℃）
- **`humidity`**: 相対湿度（%）
- **`pressure`**: 現地気圧（hPa）
- **`pressure_msl`**: 海面更正気圧（hPa）
- **`pressure_diff_3h`**: 3時間前からの気圧変化量（hPa）
- **`cape`**: 対流有効位置エネルギー（J/kg）
- **`wind`**: 風速（m/s または API単位）
- **`wind_gust`**: 最大瞬間風速・突風
- **`precipitation`**: 降水量（mm）
- **`weather_code`**: WMO 天気コード

### 全モード共通
- **`rtt`**: 取得処理時間（ナノ秒）
- **`cached`**: キャッシュからの応答なら `1.0`、新規取得なら `0.0`

## 4. JavaScript 判定例

### 地震震度と距離による段階的アラート (`quake`)
- **パラメータ**: `source=auto,max_age=3600`
- **スクリプト**:
```javascript
if (intensity >= 5.0) {
  setLevel('high');
  false;
} else if (intensity >= 3.0 || (distance_km <= 50 && magnitude >= 5.0)) {
  setLevel('warn');
  false;
} else {
  true;
}
```

### 落雷・サージリスク監視 (`liden`)
- **パラメータ**: `radius=20,warn_radius=10`
- **スクリプト**:
```javascript
if (close_count > 0 || nearest_km <= 10.0) {
  setLevel('high');
  false;
} else if (strike_count > 0) {
  setLevel('warn');
  false;
} else {
  true;
}
```

### 太陽フレア・地磁気嵐監視 (`space`)
- **スクリプト**:
```javascript
if (flare_score >= 4.0 || kp_index >= 7.0) {
  setLevel('high');
  false;
} else if (flare_score >= 3.0 || kp_index >= 5.0) {
  setLevel('warn');
  false;
} else {
  true;
}
```

### 急激な気圧変化・雷雨リスク監視 (`weather`)
- **スクリプト**:
```javascript
if (wind_gust >= 25.0 || cape >= 2500 || pressure_diff_3h <= -10.0) {
  setLevel('high');
  false;
} else if (wind_gust >= 15.0 || cape >= 1000 || pressure_diff_3h <= -5.0 || weather_code >= 95) {
  setLevel('warn');
  false;
} else {
  true;
}
```

## 5. 注意点

- **外部インターネット接続**: オープンAPIへアクセスするため、TWSNMP サーバーから対象API（P2P地震情報、気象庁、USGS、NOAA、Open-Meteo）への HTTPS 通信が可能である必要があります。
- **推奨ポーリング間隔**: 外部APIの更新頻度および共有キャッシュの最小TTL（地震/落雷 60秒、宇宙天気 180秒、気象 300秒）に合わせ、60〜600秒程度の間隔を推奨します。
- **環境センサーレポート連携**: 取得したデータは、TWSNMP の環境レポート（`earthEnv` および `weather` モード時の環境モニター）にも自動的に連携・記録されます。
