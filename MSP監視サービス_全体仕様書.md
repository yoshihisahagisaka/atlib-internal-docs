# MSP監視サービス 全体仕様書

最終更新: 2026-09-07（作成: 萩坂佳寿 / yoshihisa.hagisaka@atlib.jp）
更新履歴:
- 2026-08-23 原価見積ツール・ISMS診断フォームの`sales-tools`プロジェクトへの分離に伴い、該当箇所を本書の対象外とする形に更新。
- 2026-08-25 顧客オンボーディングの管理画面フォーム化（gcloud/SSH依存を削減）、社内管理画面の認証をBasic認証からGoogle Workspace認証に移行、運用設定（予約リンク等）の管理画面からの編集機能、`sales-tools`への専用ドメイン`sales.atlib.jp`割り当てを反映。
- 2026-09-07 月次レポート（`atlib_monthly_report.html`）の画面仕様（スライド1〜10）と、日次セキュリティバッチのCVE／EoL調査ロジック・`risk_level`判定・Zabbix書き戻し仕様を「4. 社内運用側の管理ページ」に追記。現状の`batch/config.yaml`・`eol_overrides.json`・`cpe_overrides.json`・`setup_discovery.py`・`setup_alerts.py`の設定値に基づくファクトベースの記述。

## この文書について

atLIBのMSP監視サービス（Zabbixベース）は、`c:\dev`配下の複数ディレクトリ（`zabbixserver`／`Sensor Edge`／`msp-frontend-server`／`msp-customer-portal`）に分かれて実装されている。これまで各ディレクトリ内に運用手順書（デプロイ手順・パスワードローテーション手順など「作業のやり方」）は存在したが、**サービス全体として「今何がどう実装されているか」を一望できる資料が存在しなかった**。

本書はその空白を埋めるための**仕様書**であり、作業手順書ではない。対象読者は、このプロジェクトに新しく関わる、または久しぶりに触る社内エンジニア。作業のステップバイステップは既存の運用手順書・実施手順書を参照する形にし、ここでは構成・仕様・データモデル・APIを俯瞰することに専念する。

各セクション末尾に根拠とした一次ファイルへの相対パス（`c:\dev`基準）を付記する。ソースを確認できなかった事項は「未確認」「要確認」と明記する。

---

## 目次

1. [概要](#1-概要)
2. [Zabbixサーバー本体](#2-zabbixサーバー本体)
3. [Zabbix Proxy・顧客拠点（Sensor Edge）](#3-zabbix-proxy顧客拠点sensor-edge)
4. [社内運用側の管理ページ](#4-社内運用側の管理ページ)
5. [顧客ポータル（msp-customer-portal）](#5-顧客ポータルmsp-customer-portal)
6. [セキュリティ・認証管理まとめ](#6-セキュリティ認証管理まとめ)
7. [既知の課題・未解決事項](#7-既知の課題未解決事項)
8. [関連ドキュメント一覧](#8-関連ドキュメント一覧)

---

## 1. 概要

MSP監視サービスは、大きく4つのコンポーネントで構成される。

- **zabbix-server**（GCP VM）: Zabbix Server本体。監視データの集約・アラート判定を行う。
- **Sensor Edge**（顧客拠点設置のRaspberry Pi）: Zabbix Proxyを稼働させ、顧客LAN内の機器を監視し、Chiselトンネル経由でzabbix-serverへデータを送る。
- **msp-frontend-server**（GCP VM）: 社内スタッフ向けの月次レポートツール（`atlib_monthly_report.html`）と、そのZabbix APIプロキシ（`api-bridge.php`）を稼働させる。日次バッチ（CVE/EoL突合等）もここで動く。
- **msp-customer-portal**（Cloud Run）: 顧客向けセルフサービスポータル。顧客はZabbix標準UIには一切アクセスせず、このポータルのみを窓口とする。

### 現状のシステム構成図

```
┌─────────────────┐        ┌──────────────────────┐
│  顧客ブラウザ      │        │  atLIBスタッフブラウザ  │
└────────┬─────────┘        └──────────┬───────────┘
         │ HTTPS                       │ HTTPS（Cloud IAP経由）
         ▼                             ▼
┌─────────────────────┐    ┌────────────────────────────────────┐
│ msp-customer-portal  │    │ msp-frontend-server (GCP VM)         │
│ (Cloud Run)           │    │  - atlib_monthly_report.html         │
│  顧客ポータル          │    │  - api-bridge.php (Zabbix APIプロキシ)│
│  Node.js/Express+TS   │    │  - runbooks.html（運用手順書ページ）  │
└──────────┬────────────┘    │  - 日次バッチ(CVE/EoL突合、systemd)  │
           │                 └──────────────┬───────────────────┘
           │ Zabbix API                     │ Zabbix API
           │ (JSON-RPC 2.0)                 │ (JSON-RPC 2.0)
           ▼                                 ▼
        ┌───────────────────────────────────────────┐
        │  zabbix-server (GCP VM, asia-northeast1-a) │
        │   Zabbix 7.0.27 + PostgreSQL(自己管理)      │
        │   nginx (zabbix.atlib.jp / zabbix-admin.atlib.jp) │
        │   chisel-server（顧客Sensor Edge向けトンネル終端）│
        └──────────────────┬──────────────────────────┘
                            │ Chiselトンネル（顧客ごとにポート20001-30000）
                            │ ＋ tinyproxy(HTTP CONNECT, BasicAuth)
                            ▼
        ┌───────────────────────────────────────────┐
        │ Sensor Edge（顧客拠点、Raspberry Pi 5）       │
        │  - Zabbix Proxy 7.0.27（Active mode, PSK暗号化）│
        │  - chisel-client（アウトバウンド接続のみ）      │
        │  - tinyproxy（HTTP CONNECT、社内エンジニアの遠隔保守用）│
        └──────────────────┬──────────────────────────┘
                            │ SNMP / ICMP
                            ▼
                   顧客拠点の監視対象機器
                  （ルーター・スイッチ・AP・プリンター等、上限50台/拠点）

customers / customer_hostgroups / password_reset_tokens 等
  → Cloud SQL (msp-customer-portal-db)
Sensor Edge機器台帳・故障履歴・問い合わせ
  → Google Workspace (Sheets/Forms/Apps Script)
```

**設計時点（`msp_frontend_design.md`）からの主な変化**:
- 顧客ポータルは当初の設計どおり`msp-frontend-server`とは分離され、Cloud Run上の独立サービス`msp-customer-portal`として構築済み（2026-07時点で稼働）。
- 顧客拠点との接続は、設計書には明記のなかった**Sensor Edge（Raspberry Pi）＋Chiselトンネル＋tinyproxy**という物理ゲートウェイ方式が実装の実体になっている。
- 社内スタッフのアクセス（`topology.zabbix.atlib.jp`＝月次レポートツール、`zabbix-admin.atlib.jp`＝Zabbix管理画面）はCloud IAPで保護されている。

（根拠: `msp-frontend-server/msp_frontend_design.md`、`zabbixserver/運用手順書_デプロイ.md`、`Sensor Edge/運用手順書_顧客追加フロー.md`、`msp-customer-portal/src/server.ts`）

---

## 2. Zabbixサーバー本体

### 基本情報

| 項目 | 値 |
|---|---|
| インスタンス名 | `zabbix-server`（GCP, project: `msp-zabbix`, zone: `asia-northeast1-a`） |
| Zabbixバージョン | 7.0.27（Zabbix Proxyも同バージョン） |
| DB | PostgreSQL（GCE VM上で自己管理。Cloud SQLではない） |
| APIエンドポイント | `https://zabbix.atlib.jp/api_jsonrpc.php`（内部からの直接アクセスの場合はVM内部IP `10.146.0.3` を指定するケースもある。`api-bridge.php`は`CURLOPT_RESOLVE`で`zabbix.atlib.jp:443`を`10.146.0.3`に固定している） |
| 認証方式 | Bearer トークン（Zabbix 7.0標準）、または`user.login`によるセッショントークン |
| Zabbix管理画面 | `https://zabbix-admin.atlib.jp/`（Cloud IAP経由、Googleアカウント認証） |
| 顧客向けvhost名 | `zabbix.atlib.jp`（Sensor EdgeのChiselトンネル接続先ホスト名と同一。IAPのDNS切替時もこの名前は変更せず据え置いた） |

### ホストグループ命名規則

顧客ごとのホストグループは `MSP/{顧客名}` という階層形式（例: `MSP/atLIB株式会社様`）。当初は「1顧客1グループ」＋「プラン別サブグループ」の想定だったが、プラン別サブグループにホストを追加する仕組みが存在しなかったため、2026-07-22にサブグループ作成機能自体を廃止（`create_customer.ts`）。現在は**1顧客＝1ホストグループ**が実質の運用（DB上は`customer_hostgroups`テーブルで1対多を許容する設計のまま残しており、他用途への拡張余地は残す）。

### デプロイ方式

- リポジトリ: `atlib-msp-dev`（private, GitHub）を`/opt/atlib-msp-dev`にsparse-checkoutでクローン（`zabbixserver/`のみ取得）。
- 通常デプロイは`git pull`のみ。本番配置ファイル（`/opt/msp-batch/batch/*`、`/var/www/html/atlib_monthly_report.html`、`/var/www/html/runbooks.html`等）はすべてリポジトリへのシンボリックリンクのため、コピー・再起動作業は不要。
- SSH接続は`gcloud compute ssh msp-frontend-server --zone=asia-northeast1-a --tunnel-through-iap`（**デプロイ作業自体は`msp-frontend-server`側で行う**。`zabbixserver/`ディレクトリのコードは`msp-frontend-server`上にデプロイされ、そこから`api-bridge.php`経由・または直接Zabbix APIを叩く構成）。

### 日次バッチ（CVE/EoL突合、LLDPネイバー検知）

- `main.py`ほか（`zabbixserver/batch/`）を`msp-frontend-server`上でsystemdタイマー（`msp-security-batch.timer`）により毎日AM2:00±5分に自動実行。
- 実行のたびにGCP Secret Managerから最新の`ZABBIX_PASSWORD`を取得するため、`/etc/msp-batch/env`のパスワードが陳腐化していても正しく動作する。
- CVE／EoL の調査ロジック・`risk_level` 判定・Zabbix 書き戻すタグ・現行の設定値は「4. 社内運用側の管理ページ」の「日次セキュリティバッチ（CVE / EoL 突合）— 調査ロジック詳細」に詳述。

### ハウスキーピング設定

- ディスカバリイベント保持期間（`hk_events_discovery`）は初期値1日のままでは月次レポートの「新規検出機器の履歴」が実用にならないため、2026-07-10に**90日**へ変更済み（Zabbix側のグローバル設定、リポジトリでは管理していない）。

### ディスカバリ・アクション構成（顧客オンボーディング時に自動作成）

顧客ごとに個別のディスカバリルール方式（2026-07-09〜。以前は全顧客共通ルールだった）。オンボーディング一式（ポータル登録＋ディスカバリ設定）は2026-08-24に管理画面フォーム化済み（`/admin/onboard-customer.html`→`POST /api/admin/onboarding`が`onboardCustomer()`実行後、`setup_discovery.py`をコンテナ化したCloud Run Job「msp-discovery-setup」をCloud Run Admin API経由で起動。SSH不要）。以下が作成される点は従来と同じ。CLI（`npm run onboard` + `setup_discovery.py`手動実行）は`msp-frontend-server`からのフォールバック手段として残っている。

1. ディスカバリルール `MSP_インフラ自動検知_{customer_code}`（ICMP・SNMP・サーバー/プリンター系TCPポートの標準チェック）
2. アクション `MSP_SNMP機器登録_{code}`（SNMP応答機器を`MSP/{company_name}`グループへ自動登録）
3. アクション `MSP_ICMPフォールバック登録_{code}`（SNMP非対応機器のフォールバック登録）
4. アクション `MSP_新規機器検知通知_{code}`（新規機器検出通知。作成時は無効状態）

複製元テンプレートとして無効化状態の「テストルール」（SNMPチェック2件: sysName・sysObjectID）を常設しておく必要があり、誤って削除すると新規オンボーディングが全件失敗する（過去に実際に発生・復旧済み）。`--proxy-id`が他顧客と重複すると、Zabbix側の仕様でホストグループが誤って相乗りする顧客間データ越境事故につながるため、`setup_discovery.py`側に重複チェックを実装済み。

### 運用上の注意（実装に影響する既知の仕様）

- **アイテム無効化とトリガー固着**: アイテムを無効化してもトリガーの`value`は自動更新されず、無効化時点がPROBLEM状態だと永久にPROBLEMのまま残る。`msp-customer-portal`のトポロジー画面はこれを拾って誤表示することがあったため、`getTopologyData`側でトリガーの`status`（有効/無効）も判定条件に追加済み。
- **役割・接続情報タグの一元管理**: トポロジー図に表示する機器の役割（ルーター/スイッチ/AP/プリンター等）・上位接続先・ケーブル種別・上位ポートは、Zabbixホストタグ（`tag="role"`/`"uplink"`/`"cableType"`/`"uplinkPort"`）に保存する。書き込み元は`msp-customer-portal`のトポロジー画面に一本化されており、`atlib_monthly_report.html`側は読み取り専用。

（根拠: `zabbixserver/運用手順書_デプロイ.md`、`zabbixserver/実施手順_デプロイ.md`、`msp-customer-portal/docs/運用手順書_顧客オンボーディング統合フロー.md`、`msp-frontend-server/msp_frontend_design.md`）

---

## 3. Zabbix Proxy・顧客拠点（Sensor Edge）

### ハードウェア・OS

- 対象ハードウェア: **Raspberry Pi 5（1GB RAMモデル）**。監視対象機器上限（後述）に対して十分な余裕。
- OS: Ubuntu Server 24.04 LTS（Raspberry Pi公式イメージではない。`raspi-config`不使用）。
- 監視対象機器の上限: **1拠点あたりSNMP監視対象50台を目安の上限**とする（`setup_discovery.py`のディスカバリで実際にホスト登録される台数ベース。技術的上限は100〜300台規模だが、ターゲット顧客規模を踏まえた運用上の上限）。

### ベースイメージ方式（ゴールデンイメージ）

2026-07-13より、台ごとにOSをフルセットアップしていた運用から、事前構築済みのベースイメージ（`.img`）を複製する方式へ移行。

- **Part A（1回のみ・共通）**: 基準機にOS書き込み→`base-image-setup.sh`実行（chisel/tinyproxy/zabbix-proxyのインストール、各種ハードニング）→Win32DiskImagerで`.img`化。**overlayroot有効化・SSHホスト鍵/machine-id再生成はベースイメージ側では行わない**（Part Bで実施しないと、再起動のたびに設定投入が消える不具合が実機で判明したため）。
- **Part B（台ごと）**: `.img`をSDカードに書き込み→起動→`kitting-script.sh`で顧客固有の7変数（`NEW_HOSTNAME`/`NEW_PSK_ID`/`CHISEL_PORT`/`CHISEL_USER`/`CHISEL_PASS`/`TINYPROXY_USER`/`TINYPROXY_PASS`）を注入→SSHホスト鍵・machine-id再生成→overlayroot有効化→EEPROM設定（`BOOT_ORDER`を内蔵ストレージのみに、SDカード複製に含まれないため毎回必須）→reboot。

台ごとの手作業は「認証情報投入のみ」に削減されている。SSH鍵認証（パスワード認証無効化）・Wi-Fi/シリアルコンソール/HDMI無効化はベースイメージ側で全台共通に適用済み。

### 通信経路（GCPリレー・Chisel）

- 中継サーバー: `zabbix.atlib.jp:8080`（chisel-server待受、`0.0.0.0/0`公開のまま。顧客先の未知・動的な発信元IPを受ける必要があるため）。
- Sensor Edge側は`chisel-client.service`で`zabbix.atlib.jp:8080`へ**アウトバウンド接続**し、`R:<顧客ポート>:127.0.0.1:8888`（tinyproxy）をリバース公開。顧客環境側のファイアウォール変更は不要。
- リバースフォワードされたトンネル本体（ポート20001-30000）は、2026-07-13より送信元をCloud IAPソースレンジ（`35.235.240.0/20`）のみに制限（以前は`0.0.0.0/0`で無認証アクセス可能という脆弱性があった）。
- tinyproxy（8888、HTTP CONNECTプロキシ）には2026-07-13よりBasicAuth認証を追加（顧客ごとに個別発行）。社内エンジニアが顧客先Sensor Edgeへ遠隔アクセスする際は、IAPトンネル＋tinyproxy認証の2段階。
- Zabbix Proxy⇔Zabbix Server間はPSK（事前共有鍵、64文字16進数）で暗号化。Proxy modeは**Active**（Sensor Edge側からアウトバウンド接続）。

### 認証情報の管理

| 種別 | 保管場所 | ローテーション手順 |
|---|---|---|
| Chisel認証情報（顧客ごと） | `zabbix.atlib.jp:/etc/chisel/users.json`、台帳`/etc/chisel/customer_ledger.csv` | `Sensor Edge/運用手順書_顧客追加フロー.md`手順10（失効） |
| tinyproxy BasicAuth（顧客ごと） | Sensor Edge側`/etc/tinyproxy/tinyproxy.conf`、恒久保管は1Password「pj-infra vision」保管庫 | 同上 |
| Zabbix Proxy PSK（顧客ごと） | Sensor Edge側`/etc/zabbix/zabbix_proxy.psk`、Zabbix管理画面のProxyオブジェクト | `msp-frontend-server/運用手順書_ZabbixProxy_PSKローテーション.md` |

### 顧客追加フローの概要（詳細手順は運用手順書を参照）

1. ベースイメージをSDカードへ複製
2. GCPリレーサーバーで`add_customer.sh`により顧客用ポート・認証情報を払い出し
3. `kitting-script.sh`で顧客固有値をSensor Edgeへ投入
4. （将来対応・未実装）ディスク暗号化（Clevis+Tang）
5. Zabbix管理画面でProxyオブジェクトを新規作成（Proxy name・PSK identity・PSK valueを設定）
6. 技術者用リモートアクセスbatファイル作成
7. 発送前の最終確認
8. 封印シール貼付・機器管理システムへの記録・発送
9. 顧客側での起動・疎通確認
10. 契約終了・返却・改ざん疑い時の認証情報失効

### 機器管理システム（Sensor Edge機器台帳、GWSベース）

Sensor Edge本体（ラズパイ）の資産管理・故障履歴・問い合わせ管理を、Google Workspace（Sheets/Forms/Apps Script）上に構築（既存GCPインフラとは独立）。API経由の自動構築はOAuthスコープ制約により断念し、スプレッドシート・フォームは手動作成、Apps Scriptコードのみリポジトリ（`Sensor Edge/tools/device-management/`）で正本管理する方式。

管理用スプレッドシート「Sensor Edge 機器管理台帳」の構成:

| タブ | 内容 |
|---|---|
| 顧客マスタ | `顧客ID`（`atlse`＋6桁連番、あらかじめ50件予約登録）と`顧客名`（空欄＝未割当、記入済み＝割当済み）等 |
| 機器台帳 | シリアル番号（主キー）・製造番号・ホスト名・顧客ID・ステータス（在庫/構築済み/発送済み/稼働中/返却済み/廃棄）等。「Sensor Edge機器登録フォーム」の回答が自動整形されて追記される |
| 故障履歴 | 対象シリアル番号・症状・対応内容・ステータス等。「故障報告フォーム」経由 |
| 問い合わせ管理 | 会社名・氏名・お問合せ内容・ステータス等。顧客向け「お問い合わせフォーム」経由（顧客には直接案内せず、`msp-customer-portal`の`/inquiry.html`からサーバー間POSTで中継） |
| 顧客追加ワークシート | 顧客追加作業（Chisel払い出し〜Zabbix登録〜bat作成〜契約終了）で発生する値・コマンドを1顧客1行で自動生成する作業用タブ（30列） |

いずれのフォームも顧客・機器のキーをプルダウンで選ぶだけで顧客名等が自動補完される設計（表記ゆれ防止）。プルダウンの選択肢は日次自動同期、またはスプレッドシートのカスタムメニューから手動同期できる。

（根拠: `Sensor Edge/運用手順書_顧客追加フロー.md`、`Sensor Edge/運用手順書_ベースイメージ作成.md`、`Sensor Edge/運用手順書_機器管理システム.md`、`Sensor Edge/実施手順_顧客追加フロー.md`、`Sensor Edge/実施手順_機器管理システム.md`）

---

## 4. 社内運用側の管理ページ

### atlib_monthly_report.html

`zabbixserver/atlib_monthly_report.html`（単一の大きなHTMLファイル。CDN経由でhtml2canvas・pptxgenjs・vis-network・Chart.jsを読み込む）。社内スタッフ向けの月次健全性報告書ツール兼運用ダッシュボード。`https://topology.zabbix.atlib.jp/`のルートから301リダイレクトで表示される（Cloud IAP経由、`msp-staff@atlib.jp`グループのみアクセス可）。

主な機能（画面構成から把握できる範囲）:
- 顧客（ホストグループ）選択ドロップダウンによる複数顧客切り替え
- スライド形式のレポートビュー（表紙・SLAゲージ・KPIカード・インターフェース一覧等）とPPTXエクスポート（pptxgenjs）
- トポロジーマップ表示（`_renderTopologyMap`、vis-networkのhierarchicalレイアウト。role別カラーリング、凡例パネルは`#map-container`をflex化しグラフと横並び表示）
- 新規検出機器の履歴（ディスカバリイベントベース。旧来の「バカハブ自動検出」機能は判定精度の問題で2026-07-11に完全廃止し、こちらに一本化）
- 手動追加ホスト（Zabbix上に実体のない機器）はブラウザ`localStorage`で管理。実機の役割・上位接続先・ケーブル種別・上位ポートはZabbixホストタグから読み取り専用で参照する（書き込みは顧客ポータル側のみ）

**既存システムとの重要な差異**: このツールは`zbxCall()`でZabbix APIを直接（`api-bridge.php`経由で）叩く構成であり、`msp-customer-portal`のようなマルチテナント・グループフィルタ強制の仕組みは持たない。あくまで社内スタッフ専用（Cloud IAP保護下）のツールという位置づけ。

### 月次レポート — 画面仕様（スライド構成）

`atlib_monthly_report.html` は 16:9 の `.slide` ブロックを固定順に10枚並べた1ページの縦スクロール構成。ページ上部の管理パネル（`.admin-panel`、印刷・エクスポート時は非表示）に操作系がまとまる。

**管理パネルの入力項目**:
- 顧客（ホストグループ）選択ドロップダウン（`hostgroup.get` の結果から名前に `/` を含むものだけを日本語ソートで表示）
- デバイス選択（既定は「グループ内全ホスト一括」）
- 対象年（2025 / 2026 / 2027）・対象月（01〜12）
- WAN IF セレクタ（IN / OUT 独立）
- ボタン: `🔄 データ同期` / `📥 PPTX出力`
- ステータスバー（`⏳ 情報 / ✅ 成功 / ❌ エラー`）が処理状況を表示

黄点線セル（`contenteditable` な `.editable-cell` / `.editable-inline`）は手入力可で、`localStorage`（キー `atlib_edit_<id>`）に自動保存される。免責補完・所感などの上書きに使う。

| # | スライド見出し | 主な内容 | データソース |
|---|---|---|---|
| 1 | （表紙） | 顧客名・対象期間（`YYYY年MM月度`）・報告日（実行日） | 選択値のみ |
| 2 | 1. 月次インフラ健全性サマリー | KPIカード4枚（監視ホスト数／月間インシデント／ダウンタイム分／未知デバイス検出）＋総合可用性評価（A/B/C）＋月間SLA稼働率%＋ゲージ | インシデント集計・ホスト数・新規検出履歴 |
| 3 | 2. 月間障害インシデント実績 | 発生日時／ステータス（障害検知・復旧済・継続中）／影響機器／継続時間／アラート名 | `event.get`（trigger イベント、対象月、`limit 100`） |
| 4 | 3. デバイス監査レポート | ホスト名／管理IP／機器概要(型番)／FW／稼働時間／脆弱性／EoL（本体・FW）／外部からのアクセス経路（開放ポート）／対応要否＋所感 textarea | `host.get`＋`item.get`＋ディスカバリの開放ポート＋日次バッチの `sec_*` タグ |
| 5 | 4. リアルタイム・ネットワークトポロジーマップ | vis-network 階層レイアウト（上下）。役割別ノード色・ケーブル種別別エッジ色。凡例パネルを横並び表示 | LLDPアイテム＋ホストタグ（`role`/`uplink`/`cableType`/`uplinkPort`） |
| 6 | 5. デバイス属性 ＆ 物理接続インターフェース一覧 | 機器名／役割(階層)／上流ポート／上流接続先／接続タイプ。「階層順（自動）」「手動並べ替え（DnD）」切替。監視対象外機器の手動追加可 | 実機はタグ、監視対象外機器は `localStorage`（`m-if-*`） |
| 7 | 6. 運用対応履歴 ＆ 工数管理 | 発生日時／完了日時／対応内容／対応者／工数(分)。既定3行の手入力。バッチ生成時は `applyOpsHistoryEntries()` でポータルDBの `ops_history` を注入 | 手入力 or ポータルDB `ops_history` |
| 8 | 7. WAN インターフェース 月間トラフィックレポート | IN/OUT のピーク・月間平均（Mbps）KPI＋Chart.js 折れ線 | `trend.get`（選択 itemid、対象月、bps→Mbps 換算） |
| 9 | 8. 新規検出機器の履歴 | 検出日時／内容（IP＋ポート用途ラベル）。ディスカバリイベント `value=2`（Discovered）のみ | ディスカバリ `event.get`（`source=1, object=1`） |
| 10 | 9. 貴社の体制や方針に合わせて選べる3つのプラン | 固定文言のアップグレード提案 | 静的 |

**PPTXエクスポート**: `body.export-mode` を付与して編集枠・ボタン・管理パネルを隠したうえで、各 `.slide` を `html2canvas`（`scale: 2`）でPNG化し、`pptxgenjs`（`LAYOUT_16x9`）に1枚ずつ画像貼り付け。ファイル名は `atLIB_Monthly_Report_<顧客名>_<期間>.pptx`。

### 月次レポート — データ同期（`🔄 データ同期`）の処理順

`refreshReportData()` は選択中の顧客（ホストグループ）に対して以下を順に実行する。対象期間は「選択年月の月初 00:00:00 〜 翌月初 −1秒」。

1. `event.get`（trigger イベント）でインシデントを取得 → `_renderIncidents()`（スライド3・SLA・KPI）。
2. `_loadNewDeviceHistory()` — 顧客のディスカバリルールIDを、SNMP機器登録アクション `MSP_SNMP機器登録_*` の `opgroup`（割当先ホストグループ）から逆引き（`_resolveDruleId`、`conditiontype 18` ＝ディスカバリルール条件）。そのルール配下 dservice のイベント `event.get` で `value=2`（Discovered）のみ抽出 → スライド9・KPI「未知デバイス検出」。
3. `_fetchOpenPortsByIp()` — 同じディスカバリルール配下の `dhost.get` で `dservice.status == 0`（現在応答あり）のポートをIPごとに集約（初期健全性チェック。ログイン試行・認証情報入力は一切なし）。
4. `host.get`（`selectInventory: date_hw_expiry, vendor, model, software_full` / `selectTags: extend` / `selectTriggers: description,value` / `selectInterfaces: ip`）＋ `item.get`。
5. `_renderInventory()`（スライド4）／ `_buildTopologyData()`＋`_renderTopologyMap()`（スライド5・6）／ KPI「監視ホスト数」＝`host.get` 件数 ／ `_populateWanSelector()`＋`_fetchAndRenderTraffic()`（スライド8）。

### 月次レポート — SLA・インシデント算出（スライド2・3）

- `tSec` ＝対象期間の秒数。
- ダウンタイム `tDown` ＝ 障害（`value=1`）→ 復旧（`value=0`）ペアの継続秒の合計。月末時点で未復旧のインシデントは「月末 or 現在時刻の早い方」まで加算。
- 稼働率 ＝ `(tSec - tDown) / tSec * 100`（小数第2位）。
- 総合可用性評価（自動判定。免責調整はセル直接編集で上書き＝手入力が優先保持）:
  - `>= 99.9%` → **A**「健全（SLA適合）」
  - `99.0% 〜 99.9% 未満` → **B**「要観察」
  - `< 99.0%` → **C**「SLA未達」
  - ゲージ塗り色も同3段階（緑／橙／赤）。
- KPI: 監視ホスト数＝`host.get` 件数、月間インシデント＝`value=1` イベント数、ダウンタイム＝`round(tDown/60)` 分、未知デバイス検出＝当月のディスカバリ Discovered イベント数。

### 月次レポート — デバイス監査（スライド4）の表示ロジック

各列は「日次バッチ／Zabbixテンプレートの確定値を優先し、無ければライブ値、無ければ"未確認"」の作法で決定する。

- **FW**: `inventory.software_full`（ベンダー専用OIDアイテム由来の確定値）→ sysDescr の正規表現 `Ver(sion)? x.y` → 「未特定」。
- **稼働時間**: `net.if.uptime` 系アイテム → 任意の `uptime` アイテム。`lastvalue` 秒を「N日 H時間」に整形。
- **脆弱性列**:
  - `sec_cve_count` タグがあり `sec_cve_status == "ok"` のときのみ確定表示。`count > 0` → 赤「⚠️ CVE N件」＋（`sec_kev_count > 0` なら）「うち KEV掲載: N件」＋「確認: `sec_checked_date`」。`count == 0` → 緑「検出なし」。
  - タグが無い、または `sec_cve_status != "ok"`（検索失敗）→ Zabbix トリガー（`value=1` かつ説明に「CVE」または「脆弱性」を含む）にフォールバック。それも無ければ **グレー「未確認」**（＝確認済みクリーンと明確に区別する。所感欄の断定文言を抑止するための最重要仕様）。
- **EoL列**（本体 H/W とファームウェア S/W を2行に分離）:
  - 本体: `inventory.date_hw_expiry`（確定値）→ `sec_hw_eol_date` タグ。
  - FW: `sec_sw_eol_date` タグ。
  - `sec_*_eol_status == "unknown"` または日付なし → 「情報なし」。`fuzzy_match` の場合は日付に橙字「(要確認)」を付す。
- **外部からのアクセス経路（開放ポート）**: ディスカバリが既に収集済みの応答ポートのみ表示（追加通信なし）。
  - 顧客向けラベルに集約: `9100/515/631` → 「印刷機能」、`22` → 「リモート管理(暗号化)」、`23` → 「リモート管理(未暗号化)」、`80` → 「Web管理画面(未暗号化)」、`445` → 「ファイル共有」、`3389` → 「リモートデスクトップ」、`3493` → 「UPS監視」、`443` → 「Web管理画面(暗号化)」。同一ラベルは重複除去。
  - atLIB 自身の監視経路 **`0`（ICMP）・`161`（SNMP）・`10050`（Zabbixエージェント）** は顧客向け表示から除外（`CUSTOMER_HIDDEN_PORTS`）。
  - **`23`・`80`** を「暗号化なし管理アクセス」として赤字強調（`RISKY_OPEN_PORTS`）。ディスカバリルールに 23/80 チェックを含めているのは、この警告表示のためだけ（`setup_discovery.py` の `STANDARD_TCP_CHECKS` は全11ポート: `9100, 515, 631, 22, 23, 80, 445, 3389, 3493, 10050, 443`）。
- **対応要否バッジ**（`sec_risk` タグがあればそれを最優先、無ければ個別判定。稼働時間超過は常に独立評価）:
  - `sec_risk` あり: `critical` → 赤「要対応」／ `high` → 橙「要確認」／ `medium` → 「要監視」／ `warning` → 橙「要計画」／ `unknown` → 「未確認」。
  - `sec_risk` なし: 脆弱性あり → 「要パッチ」、EoL 日付が過去 → 赤「要交換」、1年以内（`31536000000` ミリ秒）→ 橙「要計画」。
  - 稼働時間 `>= 365日` → 橙「要再起動」。
  - 未暗号化の管理アクセスあり → 橙「要見直し」。
  - いずれも該当なし → 緑「対応不要」。
- **所感 textarea の自動下書き**（担当者が未記入のときだけ生成、記入済みなら上書きしない）:
  - 「未確認」ホストが1台でもあれば、**「異常なし」と断定する文言は絶対に生成しない**（データ欠落と安全を混同しないための設計上の最重要ガード）。未確認台数を明記し「担当エンジニアに確認のうえ編集」と促す。
  - 全ホスト確認済みかつ検出ゼロなら「緊急のご対応は必要ございません」の定型文。
  - 検出ありなら「暗号化されていない管理アクセス N台／既知の脆弱性 N台／サポート終了（EoL）N台」を列挙。

### 月次レポート — トポロジー／インターフェース一覧（スライド5・6）

- ノード＝Zabbix ホスト。役割は `role` タグ（`router` 濃紺 / `switch` 橙 / `ap` 水色 / `printer` 紫 / `other` ティール）。階層レベルは `_computeTopologyLevels()` の実接続深さ、無ければ役割ごとの既定 `level`。
- エッジ: ① LLDPアイテム（`lldp.rem...sysname` / `...port`）由来。対向がホスト未登録なら「(LLDP対向)」ノードを追加。② `uplink` タグの手動接続。ケーブル種別 `cableType`（`cat6` 緑実線 / `cat5e` 橙実線 / `wifi` 水色破線）。
- レイアウト: vis-network hierarchical、`direction: UD`、`sortMethod: directed`、`physics` 無効、エッジ `smooth` 無効（顧客ポータル `topology.html` と同一設定）。
- 実機の役割・接続情報はこのツールでは **読み取り専用**（編集は `msp-customer-portal` のトポロジー画面に一本化）。監視対象外の手動追加機器のみ `localStorage`（`m-if-role-*` 等）で保持。
- IF一覧の並べ替えモード（`hierarchy` / `manual`）は `localStorage: atlib_if_sort_mode`。

### 月次レポート — WAN トラフィック（スライド8）

- WAN IF セレクタは、`role == router` のホスト（無ければ全ホスト）のアイテムから、キー先頭一致で `net.if.in[` / `ifInOctets[` を IN、`net.if.out[` / `ifOutOctets[` を OUT として抽出。選択値は `localStorage: atlib_wan_if_in` / `atlib_wan_if_out`。
- `trend.get`（対象月）→ bps を `/ 1_000_000` で Mbps 換算。IN/OUT の時刻 union で Chart.js 折れ線。KPI はピーク（`value_max` の最大）と月間平均（`value_avg` の平均）。
- Zabbix 側でトレンド保存が無効だと「トレンドデータが見つかりません」。

---

### 日次セキュリティバッチ（CVE / EoL 突合）— 調査ロジック詳細

月次レポートのデバイス監査スライドが読む `sec_*` タグ・`inventory.date_hw_expiry` は、この日次バッチが書き込む。ここではその調査ロジックと現行の設定値を記す（コード: `zabbixserver/batch/`、エントリ `main.py`）。

**実行環境・スケジュール**
- `msp-frontend-server` VM 上の `/opt/msp-batch/batch/`（リポジトリへのシンボリックリンク）＋ venv `/opt/msp-batch/venv`。
- 起動: systemd `msp-security-batch.timer`（毎日 AM2:00、±5分のランダム遅延）→ `.service` が `zabbixserver/deploy/run.sh` を実行。
- 認証: `run.sh` が実行のたびに GCP Secret Manager（project `msp-zabbix`、`zabbix-api-password`）から `ZABBIX_PASSWORD` を取得し環境変数へ注入。`/etc/msp-batch/env` からは `ZABBIX_URL` / `ZABBIX_USER` のみ使用（同ファイルのパスワード欄が陳腐化していても影響しない）。
- `batch/config.yaml` の現行値: `writeback.enabled: true`（Zabbix へ書き戻す）、`output.dir: ./reports`、`nvd.api_key: ""`（未設定。環境変数 `NVD_API_KEY` で上書き可）。
- 出力: `reports/health_check_YYYYMMDD_HHMMSS.json`（全ホストの突合結果）＋ `lldp_snapshot.json`（次回 diff 用）。いずれも git 管理外。

**処理パイプライン（`main.py`）**
1. `[1/6]` `host.get`（`selectInventory: vendor, model, software_full`）。`inventory` が dict のホスト（インベントリ有効ホスト）のみ対象。
2. `[2/6]` `NvdClient` 初期化。起動時に CISA KEV フィード（`known_exploited_vulnerabilities.json`）を一括取得し CVE-ID の集合を保持。取得失敗時は空集合＋`kev_unavailable = True` で処理継続。
3. `[3/6]` `CpeMapper` 初期化（`cpe_overrides.json` 読み込み）。
4. `[4/6]` `EolClient` 初期化（`eol_overrides.json` 読み込み）。
5. `[5/6]` ホストごとに突合（下記）。`device_key = f"{vendor} {model}"`。
6. `writeback.enabled` かつ非 dry-run 時、ホストごとに `sec_*` タグ・`inventory` を更新（`[5/6]` と `[6/6]` の間）。
7. `[6/6]` LLDP 新規ネイバー検知。

`vendor` も `model` も空のホストは `risk_level = "unknown"`、EoL も CVE も `reason = "no_inventory"` として結果に **含める**（集計から消さず、見落としを防ぐ）。

**CPE 解決ロジック（`cpe_mapper.py`）**
1. `cpe_overrides.json` に `"Vendor Model"` キーがあれば、その CPE 2.3 文字列を使う。現行の手動マッピング:

   | デバイスキー | CPE |
   |---|---|
   | `NETGEAR WAX625` | `cpe:2.3:h:netgear:wax625:-:*:*:*:*:*:*:*` |
   | `Ubiquiti UCG-Ultra` | `cpe:2.3:h:ui:ucg-ultra:-:*:*:*:*:*:*:*` |
   | `Brother MFC-L3780CDW` | `cpe:2.3:h:brother:mfc-l3780cdw:-:*:*:*:*:*:*:*` |

2. 無ければ NVD CPE API（`/cpes/2.0`、`keywordSearch`、`resultsPerPage=5`）。**先頭ヒットを無条件採用せず**、CPE 文字列のベンダー欄（`cpe:2.3:h:<vendor>:...` の 4 番目）が入力デバイスキーの先頭トークン（ベンダー名）と部分一致する候補のみ採用。一致なしは `None`。
3. `None` の場合、CVE 検索はキーワード検索にフォールバックする。

**CVE 調査ロジック（`nvd_client.py`）**
- API: NVD CVE API v2（`/rest/json/cves/2.0`、`resultsPerPage=20`、timeout 30秒）。
- レート制御: API キーあり 0.6秒間隔、なし（現行）6.0秒間隔。
- 検索: CPE があれば `cpeName=<cpe>`（`cve_source = "cpe"`）、無ければ `keywordSearch=<device_key>`（`cve_source = "keyword"`）。
- 呼び出し失敗時は空リストではなく `NvdLookupError` を送出 → `cve_status = "lookup_failed"`（「CVE 0件」と明確に区別。`risk_level` は unknown 方向へ）。
- CVSS 抽出の優先順: `cvssMetricV31` → `cvssMetricV30` → `cvssMetricV2`（最初に見つかった配列の先頭要素の `baseScore` / `baseSeverity`）。
- `actively_exploited` ＝ その CVE-ID が起動時取得の CISA KEV 集合に含まれるか。
- 各 CVE に `cve_id` / `description`（英語）/ `cvss_score` / `severity` / `published` / `modified` / `actively_exploited` / `url` を付与。

**EoL 調査ロジック（`eol_client.py`）** — 本体（H/W）と現在搭載中のファームウェア／OS（S/W）を独立に判定する。
- 優先順:
  1. `eol_overrides.json` の手動データ → `status = "confirmed"`（人間が一次情報を確認済み）
  2. `endoflife.date` API → `status = "fuzzy_match"`（型番／バージョンの部分一致による自動判定。誤爆しうるため「要確認」扱い）
  3. `status = "unknown"`（`reason`: `no_source` / `lookup_failed` / `no_match` / `no_inventory`）
- ベンダー（小文字）→ endoflife.date スラグ対応表 `_VENDOR_SLUG_MAP`（現行）:

  | ベンダー | スラグ | kind | マッチ対象 |
  |---|---|---|---|
  | `netgear` | `netgear` | hw | `model` |
  | `cisco` | `cisco-ios` | sw | `firmware` |
  | `juniper` | `junos` | sw | `firmware` |
  | `fortinet` | `fortigate` | sw | `firmware` |
  | `paloalto` | `pan-os` | sw | `firmware` |
  | `hp` | `hpe-oneview` | sw | `firmware` |
  | `brother` / `ubiquiti` / `ui` | （なし） | — | overrides 専用（endoflife.date 未掲載） |

- `_lookup_endoflife`: `https://endoflife.date/api/<slug>.json`（timeout 10秒）を取得 → `_match_cycle`。型番／バージョン文字列を `[-_ ]` 除去・小文字化し、各 `cycle` 値と双方向部分一致（`cycle_str in value or value in cycle_str`）した最初のサイクルを採用。
- `_enrich` による正規化:
  - `eol` / `eol_date` が真偽値ならそのまま `is_eol`（`days_until_eol` は `-1` or `None`）。
  - 日付文字列（`YYYY-MM-DD`）なら `days_until_eol = (EoL日 - 今日).days`、`is_eol = days_until_eol < 0`。
  - 手動 overrides が `is_eol` を明示的な真偽値で持つ場合（`eol_date: null` でも）はそれを尊重（＝「EoL 未発表」を表現できる）。
- `eol_overrides.json` の現行値（すべて `source: manual` ＝ `confirmed`）:

  | 機器 | H/W | S/W |
  |---|---|---|
  | `NETGEAR WAX625` | `eol_date: 2026-10-31` / `is_eol: false` / `latest: 12.5.0.14` / `last_sale: 2023-11-01` | `eol_date: null` / `is_eol: false`（FW 個別サポート終了日は未確認） |
  | `Ubiquiti UCG-Ultra` | `eol_date: null` / `is_eol: false`（本体 EoL 未発表、要定期確認） | `eol_date: null` / `is_eol: false` |
  | `Brother MFC-L3780CDW` | `eol_date: null` / `is_eol: false`（本体 EoL 未発表） | `eol_date: null` / `is_eol: false` / `latest: 1.35` / `fixed_in_version: 1.20`（既知 CVE 7件は FW 1.20 で修正済、現行 1.35 は対応済） |

- `fixed_in_version` が既知かつ実機 FW が判明しているとき、`_version_at_least`（バージョン文字列から数字列を抽出しリスト比較）で `sw_eol.patched` を付記する。**これは表示用の参考情報のみで、`risk_level` の自動判定には使わない**（手動 overrides の既知 CVE 件数と NVD 検索結果が必ずしも一致しないため）。

**`risk_level` 判定（`_calc_risk`）** — 出力空間は `critical | high | medium | warning | unknown | ok`。EoL は `status ∈ {confirmed, fuzzy_match}` のときだけ「判定に足る」とみなす。上から順に評価し、最初に該当したものを返す:

1. H/W が判定可 かつ `is_eol == true` → **critical**
2. S/W が判定可 かつ `is_eol == true` → **critical**
3. `cve_status == "ok"` のとき:
   - KEV 掲載 CVE あり、または CVSS ≥ 9.0 の CVE あり → **critical**
   - CVSS 7.0 以上 9.0 未満の CVE あり → **high**
   - CVE が1件以上 → **medium**
4. H/W または S/W が判定可 かつ `days_until_eol <= 90` → **warning**
5. `cve_status != "ok"`、または H/W・S/W のいずれかが判定不能 → **unknown**（危険の確定ではなく「データが取れず要調査」。バッチのサマリー出力では critical / high と並べて一覧表示する）
6. それ以外 → **ok**

**Zabbix 書き戻し（`zabbix_client.write_back_risk`）**
- `sec_` プレフィックスのタグのみ更新し、既存の業務タグは保持する。`host.get(selectTags="extend")` が返す `automatic` フィールドは `host.update` に送り返すとエラーになるため、`tag` / `value` のみに絞って渡す（テンプレートリンクでタグが自動付与されるホストが増えて 2026-08-26 に顕在化した不具合の対策）。
- 常時セットするタグ: `sec_risk` / `sec_cve_count` / `sec_cve_status` / `sec_kev_count` / `sec_checked_date`（実行日）/ `sec_hw_eol_status` / `sec_sw_eol_status`。
- 条件付きで追加するタグ: `sec_hw_eol_date` / `sec_hw_is_eol=true` / `sec_sw_eol_date` / `sec_sw_is_eol=true`。
- `inventory.notes` に人間可読サマリー（例: `[セキュリティ] リスク:critical | CVE:3件 (KEV:1件) | HWEoS: 2026-10-31 | 確認:2026-09-07`）。`fuzzy_match` 由来の値には「(要確認)」を付す。
- `hw_eol_date` があれば `inventory.date_hw_expiry` にも書き込む（月次レポートの EoL「本体」列の第一ソース）。

**LLDP 新規ネイバー検知（`[6/6]`）**
- 監視対象ホストの `lldp.rem...sysname` アイテムから `(port, sysname)` の集合を作り、`lldp_snapshot.json`（前回実行分）との差分で新規出現を検出する（Zabbix Discovery ではカバーできない「監視対象スイッチ配下に新規接続されたが未登録の機器」を補完）。
- 検出したホストの `sec.lldp.new_neighbor` Trapper アイテムに `1`、それ以外に `0` を `history.push`。アイテム未作成のホストは静かにスキップ（`push_trapper_value` が `False` を返すだけ）。
- Zabbix 側のアイテム／トリガー／アクションは `setup_alerts.py`（一回限りの構成投入）で「Network Generic Device by SNMP」テンプレートに追加する:
  - トリガー `LLDPネイバー新規検知`（`last(/.../sec.lldp.new_neighbor)=1`、priority warning）
  - トリガー `長時間稼働（N日超過）`（`N` の既定は 365日 ＝ `--uptime-days`、式は `last(/.../<uptime item>)>=N*86400`、priority warning）
  - 上記2つを OR 条件でまとめる Action「内部運用アラート（長時間稼働・LLDPネイバー新規検知）」、通知先 Zabbix ユーザー `atladmin`、`esc_period 1h`
  - 未知の機器検知（Discovery Action）は Zabbix バージョンで条件コードが変わり誤りやすいため、このスクリプトでは自動作成せず、`setup_alerts.py` 末尾コメント「B-1」に沿って Zabbix 管理画面から手動作成する

（根拠: `zabbixserver/atlib_monthly_report.html`、`zabbixserver/batch/main.py`・`eol_client.py`・`nvd_client.py`・`cpe_mapper.py`・`zabbix_client.py`・`setup_alerts.py`・`setup_discovery.py`、`zabbixserver/batch/config.yaml`・`eol_overrides.json`・`cpe_overrides.json`、`zabbixserver/運用手順書_デプロイ.md`手順2・3）

### api-bridge.php

`msp-frontend-server`の`/var/www/html/api-bridge.php`（ローカル控え: `msp-frontend-server/backups/api-bridge.php`）。`atlib_monthly_report.html`からのZabbix API呼び出しをプロキシするCORSブリッジ。

- CORS: `Access-Control-Allow-Origin: https://topology.zabbix.atlib.jp`固定、POST/OPTIONSのみ許可。
- 認証: セッションキャッシュ（`/tmp/atlib_zbx_token.cache`、6時間有効）にトークンが無ければ、GCP Secret Manager（project: `msp-zabbix`）から`zabbix-api-user`/`zabbix-api-password`シークレットをVMメタデータサーバー経由のアクセストークンで取得し、`user.login`で再ログインする。ソースコード・設定ファイルには認証情報を一切平文で持たない（2026-07-04にSecret Manager移行済み、以前はハードコードされていた）。
- Zabbix API本体へのPOST時は`CURLOPT_RESOLVE`で`zabbix.atlib.jp:443`を内部IP`10.146.0.3`に固定（自己署名証明書のためSSL検証は無効化）。

（根拠: `zabbixserver/atlib_monthly_report.html`冒頭、`msp-frontend-server/backups/api-bridge.php`、`msp-frontend-server/msp_frontend_design.md`、`zabbixserver/運用手順書_デプロイ.md`）

---

## 5. 顧客ポータル（msp-customer-portal）

Node.js（Express + TypeScript）製。顧客・社内スタッフ双方の窓口として機能が拡張されており、当初の設計書（Phase 1〜3のみ）から大きく増築されている。

### インフラ構成

| 項目 | 値 |
|---|---|
| コンピュート | Cloud Run（`msp-customer-portal`、project: `msp-zabbix`、region: `asia-northeast1`） |
| デプロイ方式 | `gcloud run deploy --source=.`によるソースからの都度ビルド。CI/CDパイプラインなし、開発者ローカル端末から手動デプロイ |
| DB | Cloud SQL（PostgreSQL、`msp-customer-portal-db`）。自動バックアップ有効（7世代・毎日18:00・PITR7日間） |
| DBマイグレーション実行環境 | Cloud Runコンテナ内ではなく、`msp-frontend-server`（VM）にSSHして`npm run migrate`を実行する（VM上に`cloud-sql-proxy.service`が常駐し`127.0.0.1:5432`で中継） |
| Zabbix APIへの接続 | `ZABBIX_API_URL`環境変数で指定（設計時点ではVPCコネクタ経由の内部IP接続を想定していたが、実装の`setup_discovery.py`等では`https://zabbix.atlib.jp/api_jsonrpc.php`という公開ホスト名を使用している箇所が確認できる。**Cloud Runサービス自体が実際にVPCコネクタ経由の内部IP接続か、IAP保護された公開エンドポイント経由かは、Cloud Runのサービス設定・環境変数値そのものを未確認のため要確認**） |
| 死活監視 | Cloud Monitoring Uptime Check（`/healthz/`、5分間隔、失敗時`yoshihisa.hagisaka@atlib.jp`へメール通知）。**Cloud Run経由では末尾スラッシュなし`/healthz`が404になる既知の挙動があるため、Uptime Check・デプロイ確認とも`/healthz/`（末尾スラッシュ付き）を使う** |

### 認証・セッション設計

- 顧客セッション: JWT（`jsonwebtoken`、ペイロードは`{ customerId }`）。**HttpOnly Cookie**（`portal_session`、`sameSite: lax`、production時`secure: true`）に格納し、フロントエンドJSからは触れない。有効期限24時間。
- 認証ミドルウェア`requireAuth`（`src/middleware/auth.ts`）は、Cookieのトークンを検証し`req.customerId`にセットする。以降のルートハンドラは**リクエストボディ・クエリから顧客ID/ホストグループIDを一切信用してはならない**という設計規約がコード内コメントで明記されている（`req.customerId`→`customerRepo`経由でのみ解決）。
- パスワード: bcrypt（12ラウンド）でハッシュ化しDB保存。
- パスワードリセット: `crypto.randomBytes(32)`のトークンをハッシュ化してDB保存、有効期限1時間。存在しないメールアドレスでもリクエストは常に正常終了する（アカウント有無を外部に漏らさない設計）。
- 社内管理画面（`/admin/*`および`/api/admin/*`）: Google Workspace認証（`requireStaffAuth`、OAuth2 + PKCE、`src/routes/staffAuth.ts`）＋IPレート制限（15分あたり300リクエスト。原価見積ツール追加後、通常利用でも旧上限30に達するようになったため緩和済み）。2026-08-25にBasic認証（共有パスワード）から移行。
  - ログイン許可はatlib.jpドメインのGoogle Workspaceアカウント全員（IDトークンの`hd`クレームで検証）。個人メールの許可リストは廃止した。
  - 管理者ロールはDBの`admin_principals`テーブル（`/admin/settings.html`から編集可）。個人メール、またはGoogleグループ（Cloud Identity Groups API `checkTransitiveMembership`でメンバー判定、`src/services/groupMembershipService.ts`）のどちらも登録できる。設定ページ自体は管理者ロールのみアクセス可。
  - **背景**: `msp-zabbix`プロジェクトのOAuth同意画面（Google Auth Platformの「対象」）はプロジェクト全体で1つしか存在しない。当初`ppap-file-transfer`の`sso-verify-service`（外部アカウントでのSSO検証用）が同じプロジェクトの同意画面を使っていたため、本機能実装時に「内部限定」へ変更すると`sso-verify-service`の外部ログインが巻き添えで壊れる事故が2026-08-25に発生した。恒久対策として`sso-verify-service`を`atlib-sso-verify-spike`という別プロジェクトへ切り出した（同日）ため、`msp-zabbix`は現在`msp-customer-portal`・`sales-tools`の内部スタッフ認証専用。`msp-customer-portal`・`sales-tools`側のatlib.jpドメイン限定はいずれもアプリコードの`hd`クレーム検査で実現しており、同意画面の設定には依存しない。
  - `redirect_uri`は環境変数固定ではなく、リクエストの`Host`から動的に組み立てる（`portal.atlib.jp`とCloud Runのデフォルト`*.run.app`URLの両方からアクセスされるため。固定値だと別ドメインでログイン開始した場合にstate Cookieが検証できず失敗する。2026-08-25に発覚・修正）。そのためGoogle Cloud ConsoleのOAuthクライアントには実際にアクセスされる全ドメインの`/auth/callback`を承認済みリダイレクトURIとして登録しておく必要がある。
- **運用設定の管理画面化**（`/admin/settings.html`、管理者ロールのみ）: TimeRex予約リンク（`booking_url`）・顧客申込み通知先メール・Slack Webhook URLをDB（`portal_settings`テーブル、key-value）で管理し、コード変更・再デプロイなしで運用者が変更できる。未設定時は環境変数のデフォルト値にフォールバックする。

### マルチテナント設計

- `customer_hostgroups`テーブルで顧客とZabbixホストグループを1対多で管理（実質は現在1対1運用、詳細は「2. Zabbixサーバー本体」参照）。
- 全Zabbix API呼び出しは、バックエンドが`req.customerId`から`customerRepo.resolveHostgroupIds()`で顧客のホストグループID一覧を解決し、`groupids`/`hostids`フィルタを強制付与する。フロントエンドから渡されたgroupidをそのまま使うことは設計上禁止（`msp_frontend_design.md`のセキュリティ注意点、コードコメントでも踏襲）。

### 機能一覧とAPIエンドポイント

`src/server.ts`でのマウント構成に基づく（`app.use('/api/xxx', router)`）。認証必須（`requireAuth`）のルートと、スタッフ認証必須（`requireStaffAuth`、`/api/admin/*`）のルート、無認証で公開されているルートが混在する。

#### 顧客向け（要ログイン、`requireAuth`）

| マウントパス | ファイル | 主なエンドポイント | 概要 |
|---|---|---|---|
| `/api/auth` | `routes/auth.ts` | `POST /login`、`POST /logout`、`POST /password-reset/request`、`POST /password-reset/confirm`、`GET /me` | ログイン・ログアウト・パスワードリセット（`/login`はレート制限あり） |
| `/api/notifications` | `routes/notifications.ts` | `GET /`、`PUT /unknown-device-alert`、`POST /emails`、`DELETE /emails/:email`、`PUT /settings` | 通知先メール・通知レベル/スケジュール設定、未知機器検出アラートのON/OFF（Zabbix `user.update`/`action`操作） |
| `/api/maintenance` | `routes/maintenance.ts` | `GET /`、`GET /hosts`、`POST /`、`PUT /:id`、`DELETE /:id` | メンテナンス（アラート停止/監視停止）の登録・編集・削除（設計書Phase 2、実装・E2E確認済み） |
| `/api/hosts` | `routes/hosts.ts` | `GET /`、`POST /`、`PUT /:id/status`、`DELETE /:id` | 機器の追加（ICMP/SNMP）・一覧・無効化/有効化・削除（設計書Phase 3、実装・E2E確認済み） |
| `/api/topology` | `routes/topology.ts` | `GET /`、`PUT /:hostId/role`、`PUT /:hostId/connection` | リアルタイムトポロジー表示、機器の役割・上位接続先/ケーブル種別/上位ポートの設定（Zabbixホストタグへ書き込み。設計書Phase 5） |

#### 公開・無認証（未ログインでも利用可）

| マウントパス | ファイル | 概要 |
|---|---|---|
| `/api/inquiry` | `routes/inquiry.ts` | 顧客向けお問い合わせフォーム（`/inquiry.html`）の送信先。サーバー間POSTでGoogleフォーム（Sensor Edge機器管理システムの「お問い合わせフォーム」）へ中継。フィールドIDはハードコード（`entry.XXXXXX`）で、フォーム質問文言変更時は要更新 |
| `/api/customer-application` | `routes/customerApplication.ts` | 新規顧客申込みフォーム（`/apply.html`、2026-07-24〜）。会社名・連絡先・興味プラン等を受付け、DB保存・通知メール/Slack送信。レート制限5回/時間/IP。通知先メール・予約リンク・Slack Webhookは`portal_settings`から動的解決（未設定時は環境変数にフォールバック） |
| `/api/settings` | `routes/publicSettings.ts` | `GET /booking-url` | 予約リンク（TimeRex等）を返す。`apply.html`が完了画面で動的に取得する用途 |
| `/auth`、`/api/staff/session` | `routes/staffAuth.ts`、`routes/staffSession.ts` | `GET /auth/login`、`GET /auth/callback`、`GET /auth/logout`、`GET /api/staff/session` | 社内スタッフ用Google Workspaceログイン（下記「認証・セッション設計」参照）。ナビゲーション（`public/admin/js/adminNav.js`）が`/api/staff/session`でログイン状態・ロールを取得する |

#### 社内管理画面向け（`requireStaffAuth` + IPレート制限、`/api/admin/*`）

| マウントパス | ファイル | 主なエンドポイント | 概要 |
|---|---|---|---|
| `/api/admin/customer-applications` | `routes/adminCustomerApplications.ts` | `GET /`、`GET /:id`、`PATCH /:id/status` | 顧客申込みの一覧・詳細・対応ステータス管理（未対応→連絡済→ヒアリング予定→完了） |
| `/api/admin/onboarding` | `routes/adminOnboarding.ts` | `POST /` | 顧客オンボーディング（ポータル登録＋Zabbixディスカバリ設定）をワンストップ実行。2026-08-24〜、`/admin/onboard-customer.html`から利用 |
| `/api/admin/ops-history` | `routes/adminOpsHistory.ts` | `GET /customers`、`GET /`、`GET /quota-summary`、`POST /` | 運用対応履歴（VPNアカウント追加削除等の個別対応）の記録。月次レポートの工数管理欄に反映、プラン枠消費の集計 |
| `/api/admin/report-settings` | `routes/adminReportSettings.ts` | `GET /:customerCode`、`GET /:customerCode/wan-candidates`、`PUT /:customerCode` | 月次レポート生成用のWAN IN/OUTインターフェース設定 |
| `/api/admin/monthly-reports` | `routes/adminMonthlyReports.ts` | `GET /`、`GET /:id`、`GET /:id/download`、`GET /:id/preview.pdf`、`POST /:id/approve` | 月次レポート（PPTX、GCSバケット保存）の一覧・ダウンロード・プレビュー・承認ワークフロー |
| `/api/admin/settings` | `routes/adminSettings.ts` | `GET /`、`PUT /:key` | 運用設定（予約リンク・通知先メール・Slack Webhook）の編集。**管理者ロールのみ**（`requireAdminRole`） |
| `/api/admin/admin-principals` | `routes/adminPrincipals.ts` | `GET /`、`POST /`、`DELETE /:id` | 管理者ロールを付与するプリンシパル（個人メール/Googleグループ）の一覧・追加・削除。**管理者ロールのみ** |

運用対応履歴・月次レポート管理・顧客申込み管理・オンボーディング・運用設定・管理者プリンシパル管理は、いずれも`msp_frontend_design.md`のPhase 1〜5には記載のない**後発の追加機能**である。

**2026-08-23時点の追記**: 原価見積ツール（`market-rates`/`estimate-preconditions`/`estimates`/`estimates/ai-assist`）とISMS診断フォーム（`/api/isms-diagnostic`・`/api/admin/isms-diagnostic`）は、MSP監視サービスとは別サービスと判断され、`sales-tools`プロジェクト（`c:\dev\sales-tools`）へ分離済み。本書はMSP監視サービスのみを対象とするため、これらの機能仕様・APIエンドポイント・DBスキーマは記載しない。詳細は`sales-tools/docs/運用手順書_デプロイ.md`を参照。

### DB設計

`msp-customer-portal/migrations/`配下のマイグレーションで構築（PostgreSQL、UUID主キー＋`pgcrypto`、`TIMESTAMPTZ`、ENUMの代わりに`CHECK`制約という統一作法）。原価見積ツール・ISMS診断フォーム用のテーブル（旧`002_isms_diagnostic.sql`・`007_cost_estimation.sql`・`008_market_research_baseline.sql`）は2026-08-23の`sales-tools`分離に伴い対象外（分離後の状態は`sales-tools/migrations/`を参照。既存データの新DBへの移行と旧テーブルの削除は別途実施）。

| マイグレーション | テーブル | 概要 |
|---|---|---|
| `001_init.sql` | `customers` | 顧客アカウント本体（`customer_code`・`company_name`・`email`・`password_hash`・`zabbix_userid`・`zabbix_proxy_id`・`zabbix_actionid`・`status`）。設計書のスキーマをそのままPostgres方言へ翻訳したもの |
| 同上 | `customer_hostgroups` | 顧客↔Zabbixホストグループの1対多対応（`ON DELETE CASCADE`） |
| 同上 | `password_reset_tokens` | パスワードリセットトークン（`ON DELETE CASCADE`） |
| `003_ops_history.sql` | `ops_history` | 運用対応履歴。`customer_code`参照（`id`ではなく`code`参照、レポートバッチが`code`のみで呼ぶ運用のため） |
| `004_customer_report_settings.sql` | `customer_report_settings` | 月次レポート用WAN IN/OUTアイテムID設定 |
| `005_monthly_reports.sql` | `monthly_reports` | 月次レポート生成・承認ワークフロー状態（`draft`/`approved`/`sent`/`failed`、GCSパス） |
| `006_customer_applications.sql` | `customer_applications` | 顧客申込みフォームの一次受付情報（`customer_code`割当とは非連携、独立テーブル） |
| `009_portal_settings.sql` | `portal_settings` | 運用設定のkey-valueストア（予約リンク・通知先メール・Slack Webhook）。行が無いキーは環境変数のデフォルト値にフォールバック |
| `010_admin_principals.sql` | `admin_principals` | 管理者ロールを付与するプリンシパル（`principal_type`: `email`/`group`、`group_resource_name`はGoogleグループのみCloud Identity Groups APIの解決結果をキャッシュ）。初期値は`director@atlib.jp`グループ |

`customers`テーブルには当初の設計書どおり`zabbix_proxy_id`があるが、**顧客レコード作成時にしか設定できず更新用エンドポイント・スクリプトが存在しない**（`運用手順書_顧客オンボーディング統合フロー.md`に明記された制約。Sensor Edge設置→Zabbix Proxy登録を、ポータルオンボーディングスクリプトより必ず先に完了させる必要がある）。同様に、顧客の`status`（`active`/`suspended`）を更新するAPIも存在せず、契約終了時はCloud SQLへの直接SQL実行が必要。

（根拠: `msp-customer-portal/src/server.ts`、`src/routes/*.ts`各ファイル冒頭、`src/config.ts`、`src/middleware/auth.ts`・`staffAuth.ts`、`src/services/authService.ts`・`staffAuthService.ts`・`groupMembershipService.ts`、`src/domain/staffRoles.ts`、`migrations/001・003〜006・009・010_*.sql`、`msp-customer-portal/docs/運用手順書_ポータルデプロイ.md`、`msp-customer-portal/docs/運用手順書_顧客オンボーディング統合フロー.md`）

---

## 6. セキュリティ・認証管理まとめ

| 対象 | 保護方式 | 詳細手順 |
|---|---|---|
| 社内スタッフの`topology.zabbix.atlib.jp`（月次レポートツール）・`zabbix-admin.atlib.jp`（Zabbix管理画面） | Cloud IAP（HTTPS LB経由、Googleアカウント`@atlib.jp`または個別許可、`msp-staff@atlib.jp`グループ経由でアクセス許可） | `msp-frontend-server/msp_frontend_design.md`「社内スタッフアクセス制御：Cloud IAP」 |
| `api-bridge.php`が使うZabbix管理者アカウント（`atladmin`）の認証情報 | GCP Secret Manager（`zabbix-api-user`/`zabbix-api-password`）、VMメタデータサーバー経由でアクセストークン取得 | `msp-frontend-server/運用手順書_Zabbix管理者パスワードローテーション.md`（推奨頻度3〜6ヶ月） |
| zabbix-server PostgreSQLの`zabbix`ユーザーパスワード | VM上の設定ファイル2箇所（`zabbix_server.conf`・`zabbix.conf.php`）で直接管理 | `msp-frontend-server/運用手順書_zabbix-server_DBパスワードローテーション.md` |
| Zabbix Proxy PSK（顧客ごと） | Sensor Edge側`/etc/zabbix/zabbix_proxy.psk`＋Zabbix管理画面のProxyオブジェクト | `msp-frontend-server/運用手順書_ZabbixProxy_PSKローテーション.md`（推奨頻度3〜6ヶ月、または封印シール破損・契約終了時は失効） |
| Chisel認証情報・tinyproxy BasicAuth（顧客ごと） | `/etc/chisel/customer_ledger.csv`・`/etc/chisel/users.json`、1Password「pj-infra vision」保管庫 | `Sensor Edge/運用手順書_顧客追加フロー.md`手順10 |
| Sensor Edgeへのリバーストンネルポート（20001-30000） | Cloud IAPソースレンジ制限（2026-07-13〜） | `Sensor Edge/運用手順書_顧客追加フロー.md` |
| `msp-customer-portal`のシークレット一式（JWT秘密鍵・DBパスワード・Zabbix APIパスワード・SMTPパスワード・管理画面Basic認証・Anthropic APIキー） | GCP Secret Manager、Cloud Runの`--set-secrets`で環境変数注入 | `msp-customer-portal/docs/運用手順書_ポータルデプロイ.md`手順3・手順4 |
| Anthropic APIキー（原価見積AI提案機能） | Secret Manager `portal-anthropic-api-key`、30日で失効するため月次Slackリマインドで手動ローテーション | `msp-customer-portal/docs/運用手順書_ポータルデプロイ.md`手順4 |

### バックアップ・DR方針（要点）

- `msp-customer-portal-db`（Cloud SQL）: 自動バックアップ有効、7世代、毎日18:00、PITR7日間。追加対応不要と評価済み。
- `zabbix-server`（自己管理PostgreSQL）: VMディスクの自動スナップショット（毎日17:00、14日保持）のみ。**クラッシュコンシステント**（アプリレベルの整合性は保証外）で、**リストア手順自体は未検証**。
- `msp-frontend-server`: 同上のディスクスナップショット。コード資産自体はGitHub側が本体のため実害は小さい。
- `msp-customer-portal`（Cloud Run）: ソースからその都度ビルドされるため「バックアップ」概念が不要。
- 死活監視: Cloud Monitoring Uptime Check（`msp-customer-portal`・`topology.zabbix.atlib.jp`、5分間隔）を2026-07-12新設。

詳細は`msp-frontend-server/運用手順書_バックアップDR方針.md`を参照。

---

## 7. 既知の課題・未解決事項

### msp_frontend_design.mdから引き継がれている未解決事項

- アラート閾値の変更機能（「このアラートがうるさい」対応）→ v2で検討、未着手。
- Zabbixエージェント監視（Windows Server等）→ 第3の監視種別として追加予定、未着手。
- 機器の型番/FW情報とCVE/EoL情報の突合バッチ→ **実装済み**。`zabbixserver/batch/`（`main.py`）が日次で NVD CVE API・CISA KEV・endoflife.date と突合し、`risk_level` を算出して Zabbix ホストの `sec_*` タグ・`inventory.date_hw_expiry` へ書き戻す。月次レポートのデバイス監査スライドがこのタグを読む。調査ロジック・`risk_level` 判定条件・現行の設定値（`config.yaml`・`eol_overrides.json`・`cpe_overrides.json`）は「4. 社内運用側の管理ページ」の「日次セキュリティバッチ（CVE / EoL 突合）— 調査ロジック詳細」を参照。残課題は、FW を自動特定できないベンダーが多く `eol_overrides.json` / `cpe_overrides.json` の手動メンテに依存している点（現行の手動登録は 3 機種のみ）。

### 調査で判明した設計書と実装の乖離・新規事項

- **顧客拠点との接続方式**: 設計書には物理ゲートウェイ（Sensor Edge/Raspberry Pi、Chiselトンネル）の記載がなく、SNMP/ICMPでの直接到達を前提にしたような記述だったが、実装では**全顧客に対してSensor Edge設置が必須**という運用になっている（`msp-customer-portal/docs/運用手順書_顧客オンボーディング統合フロー.md`手順1に明記）。
- **後発機能の追加**: 顧客申込み受付（`/apply.html`）、オンボーディング統合フロー、月次レポート管理・承認ワークフロー、運用対応履歴管理、問い合わせ受付など、設計書のPhase 1〜5には存在しない機能が多数実装されている（詳細は「5. 顧客ポータル」の機能一覧を参照）。なお、同じく後発機能として追加された原価見積ツール（AI提案支援含む）・ISMS診断フォームは、2026-08-23にMSPとは別サービスと判断され`sales-tools`プロジェクトへ分離済み（本書の対象外）。
- **プラン別ホストサブグループ機能の廃止**: 設計書は「1顧客が複数グループを持つケース（本体＋プラン別）」を前提にしていたが、実際にはプラン別サブグループへホストを追加する仕組みが存在せず未使用の空グループしか作られなかったため、2026-07-22に当該機能を廃止（`customer_hostgroups`テーブル自体は汎用的な構造として存続）。
- **`zabbix_proxy_id`/`status`の更新手段の欠如**: DB設計上、顧客レコード作成後に`zabbix_proxy_id`を更新するAPIが無く、オンボーディング手順の順序（Sensor Edge設置→ポータル登録）を誤ると手動DB編集以外の是正手段がない。同様に契約終了時の`status`更新も直接SQL実行が必要（6-1節）。UIやCLIツールとしての整備は未着手。
- **`msp-customer-portal`のZabbix API接続経路**: 設計書はVPCコネクタ経由の内部IP接続を想定していたが、`setup_discovery.py`等の運用スクリプトは公開ホスト名`https://zabbix.atlib.jp/api_jsonrpc.php`を使っている記述が複数箇所で見られる。Cloud Runサービス本体（`msp-customer-portal`）が実際にどちらの経路でZabbix APIへ到達しているかは、Cloud Runのサービス設定・VPCコネクタの有無を直接確認できておらず**要確認**。
- **リストア訓練未実施**: zabbix-serverのディスクスナップショットからの実復旧テストが未実施（バックアップDR方針ドキュメントに明記）。
- **RTO/RPOの目標値が未設定**: 事業判断としてまだ確定していない。
- **複数メンバーでのVM共同利用に伴うファイル権限問題**: `/opt/atlib-msp-dev`がGoogleアカウントごとに異なるLinuxユーザーとして扱われるため、`git`の`dubious ownership`エラーや`Permission denied`が発生することがある（恒久対応は未実施、個別回避策のみ運用中）。

---

## 8. 関連ドキュメント一覧

本書がカバーしない詳細な作業手順（デプロイ手順・パスワードローテーション手順・顧客追加の実操作手順等）は、以下の既存ドキュメントを参照する。パスはすべて`c:\dev`を基準とした相対パス。

### Zabbixサーバー本体

- `zabbixserver\運用手順書_デプロイ.md` — デプロイ・日次バッチ・ハウスキーピング・nginx設定の詳細仕様
- `zabbixserver\実施手順_デプロイ.md` — 上記のかんたん版（非エンジニア向け）

### Sensor Edge（顧客拠点）

- `Sensor Edge\運用手順書_顧客追加フロー.md` — 顧客追加フロー全体の詳細仕様
- `Sensor Edge\実施手順_顧客追加フロー.md` — 上記のかんたん版
- `Sensor Edge\運用手順書_ベースイメージ作成.md` — ゴールデンイメージ作成・複製手順
- `Sensor Edge\運用手順書_機器管理システム.md` — GWSベース機器管理システムの構築・データ構造
- `Sensor Edge\実施手順_機器管理システム.md` — 上記の日常運用（フォーム入力等）

### msp-frontend-server（認証情報・バックアップ）

- `msp-frontend-server\運用手順書_Zabbix管理者パスワードローテーション.md`
- `msp-frontend-server\運用手順書_zabbix-server_DBパスワードローテーション.md`
- `msp-frontend-server\運用手順書_ZabbixProxy_PSKローテーション.md`
- `msp-frontend-server\運用手順書_バックアップDR方針.md`
- `msp-frontend-server\msp_frontend_design.md` — 顧客ポータルの原設計仕様書（本書の一次資料）

### msp-customer-portal（顧客ポータル）

- `msp-customer-portal\docs\運用手順書_ポータルデプロイ.md`
- `msp-customer-portal\docs\運用手順書_顧客オンボーディング統合フロー.md`
- `msp-customer-portal\docs\実施手順_顧客申込み受付.md`

### 運用手順書の統合ページ

- `zabbixserver\runbooks.html`（本番公開先: `https://topology.zabbix.atlib.jp/runbooks.html`、Cloud IAP経由）— 上記の運用手順書・実施手順書14ファイルを1つの静的HTMLにビルドしたもの。ビルド方法は`zabbixserver\運用手順書_デプロイ.md`手順6を参照

### sales-tools（MSPからは分離。参考リンクのみ）

原価見積ツール・ISMS診断フォームは2026-08-23にMSP監視サービスから分離され、独立プロジェクト`sales-tools`となった。本書はMSPを対象とするためこのプロジェクトの仕様は記載しないが、分離の経緯を追う場合の参照先として記す。

**管理画面URL**: `https://sales.atlib.jp/admin/`（2026-08-25にCloud Runカスタムドメインマッピングを追加。DNSはSquarespace管理でCNAME→`ghs.googlehosted.com.`。旧URL`https://sales-tools-fz2pwhdtkq-an.a.run.app/admin/`も引き続き有効）。見積もり一覧・ISMS診断一覧・相場マスタ等。`msp-customer-portal`とは別サービス・別Basic Auth（分離時のコードをそのまま引き継いでおり、GWS認証化はしていない）。旧URL（`msp-customer-portal`側の`/admin/estimates.html`等）は分離時に削除済みで、ブックマークが残っていると2026-08-25に混乱の原因になった。

- `sales-tools\docs\運用手順書_デプロイ.md`
- `sales-tools\docs\実施手順_デプロイ.md`
