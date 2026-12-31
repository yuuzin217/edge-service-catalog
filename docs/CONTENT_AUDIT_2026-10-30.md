# 掲載本文の著作権・原典照合台帳 — Issue #10

作成日: 2026-10-30  
対象: `data/services.json` 61件の `summaryJa`・`descriptionJa`、`data/updates.json` 29件の `titleJa`・`summaryJa`。

**本台帳は一次スクリーニングであり、著作権侵害がないとの最終判断やライセンスの個別許諾確認を意味しない。** 公式資料の語順・説明構成まで対照できていない場合、判定は「一次確認」に留める。**「一次確認」を「独自要約で問題なし」や監査完了と同一視しない。**

## 今回の作業結果

- 公式の登録先URLへのアクセス結果: サービス61/61件、更新28/29件の本文ページを取得。更新1件は404（`workers-byoip-context-20261013`）。
- **詳細対照: 28件** — 公式本文の記述を見ながら日本語見出し・要約と照合。特定の専門用語、版数、変更日時といった事実のみを扱い、元資料の具体的な例示や構成を持ち込まないようチェック。
- **一次確認（未完了）: 61件** — 公式ページを取得し、短い機能・変更の説明であることを確認。完全な表現・文の構造比較と権利帰属の検証は引き続き必要。
- **要原典再確認: 1件** — 公式の参照URLが404。関連する二次情報の存在だけでは原典の検証・再利用条件の確証にはならない。
- URLを開けたことや公式情報と一致する事実が存在することは、元の創作的な文章を翻案してもよいという許諾ではない。
- 確認済みページにもURLリダイレクトがある。例: Browser Rendering→Browser Run、Page Shield→Client-side security、Cloudflare One旧Docsパス。これらは今回の著作権調査ではリンク切れ扱いにしない。製品名・URLの変更は別の根拠確認を要する。

## 判定ルール

| 判定 | 意味 | Issue #10完了判定への扱い |
| --- | --- | --- |
| 詳細対照 | 公開された公式記事の具体的な記述と、日本語の見出し・要約を個別比較し、独立の短い事実説明と暫定判断した。 | 法律上の保証ではないが、編集レビュー済みとして扱う |
| 一次確認 | 公式の指定URLから概要を取得したが、詳細の表現比較・転載/翻案条件を決定していない。 | **未完了。** 今後全文比較して再分類 |
| 要原典再確認 | 公式URLを取得できない、または根拠が欠ける。 | **未完了。** 根拠取得まで確認済みにしない |

**適用ライセンスの確認:** [Cloudflare Docsリポジトリ](https://github.com/cloudflare/cloudflare-docs)は原則CC BY 4.0、[CloudflareのWorker向け案内](https://developers.cloudflare.com/fundamentals/reference/policies-compliances/licenses/)にはCC BY-SA 4.0との記述もある。原文のコピー・翻訳・翻案を行う場合、各ページでライセンス対象・帰属表示・改変表示・継承要件を調べ、独自MITライセンスだけで上書きしない。今回のリライトは元記事の一部を転載するのではなく、**技術的な事実・実務上の注意を簡潔に記述する**方針。これは権利者の許諾を証明するものではない。

## `LICENSE`の権利者表示の確認

`LICENSE`には `Copyright (c) 2026 脱力（datsuryoku）` とある。公開`main`のGitコミット（直近7件）はGitHubユーザー `yuuzin217` に紐づく作者名 `脱力（datsuryoku）` であり、**表記の不一致は現時点では検出していない**。ただし、コミットの名義と著作権の実際の帰属・第三者素材の適用条件は別問題。元データ・UIの制作経緯、他者の寄稿・転載素材の有無は依然未確認であり、**権利者の合意なくLICENSEを書き換えない**。外部由来の原文を当リポジトリのMITに包含することはしない。

## 個別一覧（90件）

列の出典URLは監査対象JSONの記録値と一致させる。ページの取得確認は2026-10-30時点のもので、将来のHTTP 200を保証しない。

| 種類 | ID | 原典URL | 判定 | 根拠・残作業 |
| --- | --- | --- | --- | --- |
| service | `workers` | https://developers.cloudflare.com/workers/ | 一次確認 | 機能・利用目的の短い日本語説明。公式概要へアクセス済み、表現構成の詳細比較は未完了。 |
| service | `pages` | https://developers.cloudflare.com/pages/ | 一次確認 | 機能・利用目的の短い日本語説明。公式概要へアクセス済み、表現構成の詳細比較は未完了。 |
| service | `email-service` | https://developers.cloudflare.com/email-service/ | 一次確認 | 機能・利用目的の短い日本語説明。公式概要へアクセス済み、表現構成の詳細比較は未完了。 |
| service | `containers` | https://developers.cloudflare.com/containers/ | 一次確認 | 機能・利用目的の短い日本語説明。公式概要へアクセス済み、表現構成の詳細比較は未完了。 |
| service | `sandboxes` | https://developers.cloudflare.com/sandbox/ | 一次確認 | 独自の機能説明として一次確認。数値・Beta・プラン条件は細部の一次情報照合を継続（著作権判定は保留）。 |
| service | `durable-objects` | https://developers.cloudflare.com/durable-objects/ | 一次確認 | 機能・利用目的の短い日本語説明。公式概要へアクセス済み、表現構成の詳細比較は未完了。 |
| service | `workflows` | https://developers.cloudflare.com/workflows/ | 一次確認 | 機能・利用目的の短い日本語説明。公式概要へアクセス済み、表現構成の詳細比較は未完了。 |
| service | `workers-for-platforms` | https://developers.cloudflare.com/cloudflare-for-platforms/workers-for-platforms/ | 一次確認 | 機能・利用目的の短い日本語説明。公式概要へアクセス済み、表現構成の詳細比較は未完了。 |
| service | `browser-run` | https://developers.cloudflare.com/browser-rendering/ | 一次確認 | 機能・利用目的の短い日本語説明。公式概要へアクセス済み、表現構成の詳細比較は未完了。 |
| service | `workers-observability` | https://developers.cloudflare.com/workers/observability/ | 一次確認 | 機能・利用目的の短い日本語説明。公式概要へアクセス済み、表現構成の詳細比較は未完了。 |
| service | `d1` | https://developers.cloudflare.com/d1/ | 一次確認 | 機能・利用目的の短い日本語説明。公式概要へアクセス済み、表現構成の詳細比較は未完了。 |
| service | `r2` | https://developers.cloudflare.com/r2/ | 一次確認 | 機能・利用目的の短い日本語説明。公式概要へアクセス済み、表現構成の詳細比較は未完了。 |
| service | `workers-kv` | https://developers.cloudflare.com/kv/ | 一次確認 | 機能・利用目的の短い日本語説明。公式概要へアクセス済み、表現構成の詳細比較は未完了。 |
| service | `queues` | https://developers.cloudflare.com/queues/ | 一次確認 | 機能・利用目的の短い日本語説明。公式概要へアクセス済み、表現構成の詳細比較は未完了。 |
| service | `k2` | https://developers.cloudflare.com/k2/ | 一次確認 | 独自の機能説明として一次確認。数値・Beta・プラン条件は細部の一次情報照合を継続（著作権判定は保留）。 |
| service | `hyperdrive` | https://developers.cloudflare.com/hyperdrive/ | 一次確認 | 機能・利用目的の短い日本語説明。公式概要へアクセス済み、表現構成の詳細比較は未完了。 |
| service | `pipelines` | https://developers.cloudflare.com/basin-pipelines/ | 一次確認 | 独自の機能説明として一次確認。数値・Beta・プラン条件は細部の一次情報照合を継続（著作権判定は保留）。 |
| service | `basin` | https://developers.cloudflare.com/basin/ | 一次確認 | 独自の機能説明として一次確認。数値・Beta・プラン条件は細部の一次情報照合を継続（著作権判定は保留）。 |
| service | `cache-reserve` | https://developers.cloudflare.com/cache/advanced-configuration/cache-reserve/ | 一次確認 | 機能・利用目的の短い日本語説明。公式概要へアクセス済み、表現構成の詳細比較は未完了。 |
| service | `secrets-store` | https://developers.cloudflare.com/secrets-store/ | 一次確認 | 機能・利用目的の短い日本語説明。公式概要へアクセス済み、表現構成の詳細比較は未完了。 |
| service | `artifacts` | https://developers.cloudflare.com/artifacts/ | 一次確認 | 機能・利用目的の短い日本語説明。公式概要へアクセス済み、表現構成の詳細比較は未完了。 |
| service | `workers-ai` | https://developers.cloudflare.com/workers-ai/ | 一次確認 | 機能・利用目的の短い日本語説明。公式概要へアクセス済み、表現構成の詳細比較は未完了。 |
| service | `ai-gateway` | https://developers.cloudflare.com/ai-gateway/ | 一次確認 | 機能・利用目的の短い日本語説明。公式概要へアクセス済み、表現構成の詳細比較は未完了。 |
| service | `ai-search` | https://developers.cloudflare.com/ai-search/ | 一次確認 | 機能・利用目的の短い日本語説明。公式概要へアクセス済み、表現構成の詳細比較は未完了。 |
| service | `ai-crawl-control` | https://developers.cloudflare.com/ai-crawl-control/ | 一次確認 | 機能・利用目的の短い日本語説明。公式概要へアクセス済み、表現構成の詳細比較は未完了。 |
| service | `agents` | https://developers.cloudflare.com/agents/ | 一次確認 | 機能・利用目的の短い日本語説明。公式概要へアクセス済み、表現構成の詳細比較は未完了。 |
| service | `vectorize` | https://developers.cloudflare.com/vectorize/ | 一次確認 | 機能・利用目的の短い日本語説明。公式概要へアクセス済み、表現構成の詳細比較は未完了。 |
| service | `waf` | https://developers.cloudflare.com/waf/ | 一次確認 | 機能・利用目的の短い日本語説明。公式概要へアクセス済み、表現構成の詳細比較は未完了。 |
| service | `ddos-protection` | https://developers.cloudflare.com/ddos-protection/ | 一次確認 | 機能・利用目的の短い日本語説明。公式概要へアクセス済み、表現構成の詳細比較は未完了。 |
| service | `bots` | https://developers.cloudflare.com/bots/ | 一次確認 | 機能・利用目的の短い日本語説明。公式概要へアクセス済み、表現構成の詳細比較は未完了。 |
| service | `api-shield` | https://developers.cloudflare.com/api-shield/ | 一次確認 | 機能・利用目的の短い日本語説明。公式概要へアクセス済み、表現構成の詳細比較は未完了。 |
| service | `turnstile` | https://developers.cloudflare.com/turnstile/ | 一次確認 | 機能・利用目的の短い日本語説明。公式概要へアクセス済み、表現構成の詳細比較は未完了。 |
| service | `page-shield` | https://developers.cloudflare.com/page-shield/ | 一次確認 | 機能・利用目的の短い日本語説明。公式概要へアクセス済み、表現構成の詳細比較は未完了。 |
| service | `cloud-workload-security` | https://developers.cloudflare.com/cloudflare-one/cloud-workload-security/ | 一次確認 | 独自の機能説明として一次確認。数値・Beta・プラン条件は細部の一次情報照合を継続（著作権判定は保留）。 |
| service | `security-center` | https://developers.cloudflare.com/security-center/ | 一次確認 | 機能・利用目的の短い日本語説明。公式概要へアクセス済み、表現構成の詳細比較は未完了。 |
| service | `leaked-credentials` | https://developers.cloudflare.com/waf/detections/leaked-credentials/ | 一次確認 | 機能・利用目的の短い日本語説明。公式概要へアクセス済み、表現構成の詳細比較は未完了。 |
| service | `dns` | https://developers.cloudflare.com/dns/ | 一次確認 | 機能・利用目的の短い日本語説明。公式概要へアクセス済み、表現構成の詳細比較は未完了。 |
| service | `load-balancing` | https://developers.cloudflare.com/load-balancing/ | 一次確認 | 機能・利用目的の短い日本語説明。公式概要へアクセス済み、表現構成の詳細比較は未完了。 |
| service | `argo-smart-routing` | https://developers.cloudflare.com/argo-smart-routing/ | 一次確認 | 機能・利用目的の短い日本語説明。公式概要へアクセス済み、表現構成の詳細比較は未完了。 |
| service | `magic-transit` | https://developers.cloudflare.com/magic-transit/ | 一次確認 | 機能・利用目的の短い日本語説明。公式概要へアクセス済み、表現構成の詳細比較は未完了。 |
| service | `magic-wan` | https://developers.cloudflare.com/cloudflare-wan/ | 一次確認 | 機能・利用目的の短い日本語説明。公式概要へアクセス済み、表現構成の詳細比較は未完了。 |
| service | `magic-firewall` | https://developers.cloudflare.com/cloudflare-network-firewall/ | 一次確認 | 機能・利用目的の短い日本語説明。公式概要へアクセス済み、表現構成の詳細比較は未完了。 |
| service | `spectrum` | https://developers.cloudflare.com/spectrum/ | 一次確認 | 機能・利用目的の短い日本語説明。公式概要へアクセス済み、表現構成の詳細比較は未完了。 |
| service | `network-interconnect` | https://developers.cloudflare.com/network-interconnect/ | 一次確認 | 機能・利用目的の短い日本語説明。公式概要へアクセス済み、表現構成の詳細比較は未完了。 |
| service | `china-network` | https://developers.cloudflare.com/china-network/ | 一次確認 | 機能・利用目的の短い日本語説明。公式概要へアクセス済み、表現構成の詳細比較は未完了。 |
| service | `registrar` | https://developers.cloudflare.com/registrar/ | 一次確認 | 機能・利用目的の短い日本語説明。公式概要へアクセス済み、表現構成の詳細比較は未完了。 |
| service | `cloudflare-for-saas` | https://developers.cloudflare.com/cloudflare-for-saas/ | 一次確認 | 機能・利用目的の短い日本語説明。公式概要へアクセス済み、表現構成の詳細比較は未完了。 |
| service | `waiting-room` | https://developers.cloudflare.com/waiting-room/ | 一次確認 | 機能・利用目的の短い日本語説明。公式概要へアクセス済み、表現構成の詳細比較は未完了。 |
| service | `ssl-tls` | https://developers.cloudflare.com/ssl/ | 一次確認 | 機能・利用目的の短い日本語説明。公式概要へアクセス済み、表現構成の詳細比較は未完了。 |
| service | `cdn-cache` | https://developers.cloudflare.com/cache/ | 一次確認 | 機能・利用目的の短い日本語説明。公式概要へアクセス済み、表現構成の詳細比較は未完了。 |
| service | `access` | https://developers.cloudflare.com/cloudflare-one/applications/ | 一次確認 | 製品用途を技術用語で説明する短文。公式概要へアクセス済み、翻案の詳細比較は未完了。 |
| service | `gateway` | https://developers.cloudflare.com/cloudflare-one/traffic-policies/ | 一次確認 | 製品用途を技術用語で説明する短文。公式概要へアクセス済み、翻案の詳細比較は未完了。 |
| service | `cloudflare-tunnel` | https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/ | 一次確認 | 製品用途を技術用語で説明する短文。公式概要へアクセス済み、翻案の詳細比較は未完了。 |
| service | `browser-isolation` | https://developers.cloudflare.com/cloudflare-one/policies/browser-isolation/ | 一次確認 | 製品用途を技術用語で説明する短文。公式概要へアクセス済み、翻案の詳細比較は未完了。 |
| service | `casb` | https://developers.cloudflare.com/cloudflare-one/applications/scan-apps/ | 一次確認 | 製品用途を技術用語で説明する短文。公式概要へアクセス済み、翻案の詳細比較は未完了。 |
| service | `data-loss-prevention` | https://developers.cloudflare.com/cloudflare-one/data-loss-prevention/ | 一次確認 | 製品用途を技術用語で説明する短文。公式概要へアクセス済み、翻案の詳細比較は未完了。 |
| service | `digital-experience-monitoring` | https://developers.cloudflare.com/cloudflare-one/insights/dex/ | 一次確認 | 製品用途を技術用語で説明する短文。公式概要へアクセス済み、翻案の詳細比較は未完了。 |
| service | `warp-client` | https://developers.cloudflare.com/cloudflare-one/connections/connect-devices/warp/ | 一次確認 | 製品用途を技術用語で説明する短文。公式概要へアクセス済み、翻案の詳細比較は未完了。 |
| service | `images` | https://developers.cloudflare.com/images/ | 一次確認 | 機能・利用目的の短い日本語説明。公式概要へアクセス済み、表現構成の詳細比較は未完了。 |
| service | `stream` | https://developers.cloudflare.com/stream/ | 一次確認 | 機能・利用目的の短い日本語説明。公式概要へアクセス済み、表現構成の詳細比較は未完了。 |
| service | `realtime` | https://developers.cloudflare.com/realtime/ | 一次確認 | 機能・利用目的の短い日本語説明。公式概要へアクセス済み、表現構成の詳細比較は未完了。 |
| update | `basin-sql-ip-hash-functions-20261231` | https://developers.cloudflare.com/changelog/post/2026-12-31-ip-address-and-hash-functions/ | 詳細対照 | IP関数6種（CIDR判定・プライベート判定・正規化・バージョン取得・IPv4／IPv6検証）と64ビット非暗号学的ハッシュxxh3、文字列として保存したアドレスが対象である点を原典本文と照合。SQLコード例は転載しない。 |
| update | `access-post-quantum-jwt-signing-20261230` | https://developers.cloudflare.com/changelog/post/2026-12-30-access-post-quantum-jwt-signing/ | 詳細対照 | ベータ明記、ML-DSA-44による署名とアプリケーションごとの任意有効化を原典本文と照合。原典が短文のため要約も短い事実のみに留めた。 |
| update | `workers-grpc-20261223` | https://developers.cloudflare.com/changelog/post/2026-12-23-grpc-on-workers/ | 詳細対照 | fetch()でのメソッド実装、コンテナやSpectrumなしでの提供、4メソッド型と双方向ストリーミング、ゾーンでの有効化とcf.grpcWeb変換を原典本文と照合。コード例は転載しない。 |
| update | `cdn-cache-origin-range-200gb-20261222` | https://developers.cloudflare.com/changelog/post/2026-12-22-origin-range-requests-200-gb/ | 詳細対照 | Enterprise対象、上限5 GBから200 GBへの変更と対象外リクエストの扱い、全体サイズでの判定、Cache Reserve非対応、個別上限の優先を原典本文と照合。設定例は転載しない。 |
| update | `durable-objects-sqlite-export-20261222` | https://developers.cloudflare.com/changelog/post/2026-12-22-durable-objects-export/ | 詳細対照 | オブジェクトを起動しない書き出し、過去30日の時点指定、直近書き込みが欠ける場合とincomplete確認、Editor権限と監査ログを原典本文と照合。コマンド例は転載しない。 |
| update | `workers-observability-faster-queries-20261222` | https://developers.cloudflare.com/changelog/post/2026-12-22-faster-observability-queries/ | 詳細対照 | p99最大2.1倍、タイムアウト80%減、ゾーン絞り最大13.5倍、取り込み中央値12秒と設定変更不要を原典本文の表と照合。表・画面画像は転載しない。公開日は原典のPublished表示2026-12-22を採用。 |
| update | `workers-vpc-tls-connect-20261222` | https://developers.cloudflare.com/changelog/post/2026-12-22-tls-connect/ | 詳細対照 | secureTransport onの指定、VPC Services側のTLS設定適用とVPC Networksでの公開CA検証、平文フォールバックなしとstarttls未対応を原典本文と照合。コード例は転載しない。 |
| update | `agents-pi-111-20261222` | https://developers.cloudflare.com/changelog/post/2026-12-22-pi-harness-pi-1-11/ | 詳細対照 | SDK v0.38.0とPi 1.11、abort()がキュー入力を返す点、コードモードの記録、アップグレード時のパッケージ要件とabort戻り値・モデルIDの注意点を原典本文と照合。コード例は転載しない。 |
| update | `warp-macos-beta-20261221` | https://developers.cloudflare.com/changelog/post/2026-12-21-warp-macos-beta/ | 詳細対照 | ベータ明記と版数、耐量子鍵交換とML-DSA対応、地域化、no_auth_no_internet、診断拡充とUSBセキュリティキーを原典本文と照合。 |
| update | `warp-windows-beta-20261221` | https://developers.cloudflare.com/changelog/post/2026-12-21-warp-windows-beta/ | 詳細対照 | ベータ明記と版数、耐量子鍵交換とML-DSA対応、地域化、診断拡充と大きなhostsファイルに関する既知の問題を原典本文と照合。 |
| update | `cloud-workload-security-proxy-040-20261218` | https://developers.cloudflare.com/changelog/post/2026-12-18-cws-proxy-0-4-0/ | 詳細対照 | 版数0.4.0、Nebius対応、ACLの最も具体的な項目優先と同程度ならBlock、機微ヘッダーの扱いと新フィルタ項目を使う際の全プロキシ更新要件を原典本文と照合。 |
| update | `waf-emergency-20261218` | https://developers.cloudflare.com/changelog/post/2026-12-18-emergency-waf-release/ | 詳細対照 | Node.jsのCVE-2026-143945向け新規検知がManaged RulesetへBlockで追加された事実を原典のルール表と照合。表は転載しない。 |
| update | `realtime-turn-keys-20261218` | https://developers.cloudflare.com/changelog/post/2026-12-18-turn-credential-keys/ | 詳細対照 | k1始まりの秘密と署名による直接検証、Cookie再利用による参照省略、customIdentifierの64文字上限と旧キーの継続利用を原典本文と照合。curl例は転載しない。 |
| update | `gateway-regional-certificates-20261218` | https://developers.cloudflare.com/changelog/post/2026-12-18-regional-gateway-certificates/ | 詳細対照 | 処理地域の自己切り替え、地域別証明書の用意とGeo Key Managerによる秘密鍵の地域制限を原典本文と照合。 |
| update | `access-hostname-targets-20261218` | https://developers.cloudflare.com/changelog/post/2026-12-18-hostname-targets/ | 詳細対照 | ベータ明記、ホスト名対象の仕組みとホスト名ルートの要件、既存アプリの選択方法が不変である点を原典本文と照合。 |
| update | `cloudflare-tunnel-exact-hostname-routes-20261218` | https://developers.cloudflare.com/changelog/post/2026-12-18-exact-hostname-routes/ | 詳細対照 | exactとsuffixの2方式、優先順位とmatch_typeでの指定を原典本文と照合。利用例は転載しない。 |
| update | `access-service-token-limit-20261218` | https://developers.cloudflare.com/changelog/post/2026-12-18-service-token-limit-increase/ | 詳細対照 | 既定上限が50から1,000へ上がった事実と、個別上限がある場合は維持される点を原典本文と照合。原典が短文のため要約も短い事実のみに留めた。 |
| update | `access-oauth-device-flow-20261218` | https://developers.cloudflare.com/changelog/post/2026-12-18-access-oauth-device-flow/ | 詳細対照 | デバイス認可グラントの手順、RFC 8628準拠、ポリシー確認が承認側の端末とネットワークに対して行われる点を原典本文と照合。 |
| update | `ai-gateway-scoped-tokens-20261218` | https://developers.cloudflare.com/changelog/post/2026-12-18-gateway-scoped-tokens/ | 詳細対照 | 3権限が重ならない点、内部IDへの結び付けと再作成で引き継がれない点、REST APIがRunトークンを受け付ける条件を原典本文と照合。権限表は転載しない。 |
| update | `bots-precursor-interstitial-charts-20261218` | https://developers.cloudflare.com/changelog/post/2026-12-18-precursor-interstitial-analytics/ | 詳細対照 | 3チャートの内訳、全プラン対象と直近7日の範囲を原典本文と照合。画面画像は転載しない。 |
| update | `access-infrastructure-ssh-actions-20261218` | https://developers.cloudflare.com/changelog/post/2026-12-18-infrastructure-ssh-allowed-actions/ | 詳細対照 | ベータ明記と全Zero Trustプラン対象、許可できる4操作、新規ポリシーの既定と既存ポリシーの扱いを原典本文と照合。画面画像は転載しない。 |
| update | `browser-run-crawl-owned-zones-20261218` | https://developers.cloudflare.com/changelog/post/2026-12-18-crawl-owned-zones/ | 詳細対照 | ownedZoneCrawl指定時の同時取得上限、減速・停止条件とrobots.txt規則の継続適用を原典本文と照合。JSON例は転載しない。 |
| update | `bots-anomaly-detection-retired-20261218` | https://developers.cloudflare.com/changelog/post/2026-12-18-anomaly-detection-retired/ | 詳細対照 | 旧エンジン廃止の対象、破壊的変更がない点、自動更新オフのゾーンで必要な対応とスコア変化の可能性を原典本文と照合。 |
| update | `containers-default-limits-doubled-20261217` | https://developers.cloudflare.com/changelog/post/2026-12-17-double-default-instance-limits/ | 詳細対照 | vCPU・メモリ・ディスクの新旧上限（いずれも2倍）、カスタムタイプ設定範囲とイメージサイズの連動を原典本文の表と照合。表は転載しない。公開日は原典のPublished表示2026-12-17を採用し、RSS配信日2026-12-21とは異なることを確認。 |
| update | `agents-tracing-20261217` | https://developers.cloudflare.com/changelog/post/2026-12-17-agent-tracing/ | 詳細対照 | 対象フレームワーク、内容の既定記録とcontent: falseの切替、既存利用者に必要な移行手順を原典本文と照合。コード例や画面画像は転載しない。 |
| update | `realtime-sip-dial-in-20261217` | https://developers.cloudflare.com/changelog/post/2026-12-16-sip-dial-in/ | 詳細対照 | ベータ明記、SFUとRealtimeKitの2経路、enable_sipでの有効化と事業者経由の接続形態を原典本文と照合。公開日は原典のPublished表示2026-12-17を採用し、URLスラッグの日付とは異なることを確認。 |
| update | `waf-emergency-20261217` | https://developers.cloudflare.com/changelog/post/2026-12-17-emergency-waf-release/ | 詳細対照 | PHPのCVE-2026-150728向け新規検知が両ルールセットへBlockで追加された事実を原典のルール表と照合。表は転載しない。 |
| update | `artifacts-sdk-20261217` | https://developers.cloudflare.com/changelog/post/2026-12-17-artifacts-sdk/ | 詳細対照 | SDKとKumoコンポーネントの提供、listRefs／readTreeの読み取りAPIとCORS対応/contentルートを原典本文と照合。画面画像は転載しない。 |
| update | `magic-wan-automatic-return-routing-20261217` | https://developers.cloudflare.com/changelog/post/2026-12-17-arr-wan-to-wan/ | 詳細対照 | 送信元IP変換と応答の戻し先、宛先側に必要な経路、既存利用者はアカウントチームへの連絡が要る点を原典本文と照合。 |
| update | `cloudflare-tunnel-pq-mldsa-20261217` | https://developers.cloudflare.com/changelog/post/2026-12-17-pq-mldsa-certificates/ | 詳細対照 | ベータ明記、cloudflared 2026.12.2と--pqでの有効化、古典フォールバックなしの必須化とWebPKI依存の残存を原典本文と照合。コマンド例は転載しない。 |
| update | `waf-custom-response-headers-20261216` | https://developers.cloudflare.com/changelog/post/2026-12-22-custom-response-headers/ | 詳細対照 | 対象ルール種別、固定値／式での指定、最大30件と付与順、API利用可否を原典本文と照合。JSON例は転載しない。公開日は原典のPublished表示2026-12-16を採用し、URLスラッグ・RSS配信日2026-12-22とは異なることを確認。 |
| update | `workers-metrics-page-20261216` | https://developers.cloudflare.com/changelog/post/2026-12-16-new-workers-metrics-page/ | 詳細対照 | 実行時指標の追加項目、拠点別の切り分け、SQLでのグラフ化とカスタムビューの保存範囲を原典本文と照合。画面画像は転載しない。 |
| update | `gateway-websocket-upgrade-filtering-20261216` | https://developers.cloudflare.com/changelog/post/2026-12-16-websocket-upgrade-filtering/ | 詳細対照 | ws.upgradeセレクターの一致範囲、拒否時の403、ログとGraphQLでの確認項目、メッセージ内容を検査しない点を原典本文と照合。式の例は転載しない。 |
| update | `workers-federated-credential-bindings-20261216` | https://developers.cloudflare.com/changelog/post/2026-12-16-federated-credential-bindings/ | 詳細対照 | ベータ明記、対象4提供元、トークンをWorkerへ渡さない仕組みとoidc_tokensとの分離を原典本文と照合。設定例や図は転載しない。 |
| update | `cache-reserve-pricing-2027-20261216` | https://developers.cloudflare.com/changelog/post/2026-12-16-cache-reserve-storage-pricing/ | 詳細対照 | 保存料金の新旧額と契約種別ごとの適用時期、読み書き料金とSmart Shield Advancedが不変である点を原典の表と照合。表は転載せず金額と日付の事実のみ記述。 |
| update | `workers-inbound-udp-20261216` | https://developers.cloudflare.com/changelog/post/2026-12-16-inbound-udp/ | 詳細対照 | Public Betaの明記、フロー単位のconnect()呼び出しとパケット単位の読み書き、互換性日付とゾーンあたりの上限条件を原典本文と照合。コード例や図は転載しない。 |
| update | `durable-objects-sync-storage-spans-20261215` | https://developers.cloudflare.com/changelog/post/2026-12-15-sync-durable-object-storage-spans/ | 詳細対照 | 対象メソッドのスパンと属性の記録停止、非同期呼び出しとアラームが不変である点、カスタムスパンでの代替を原典本文と照合。コード例は転載しない。 |
| update | `ai-gateway-custom-domains-rest-api-20261215` | https://developers.cloudflare.com/changelog/post/2026-12-15-custom-domains-rest-api/ | 詳細対照 | カスタムドメインで呼べる4エンドポイント、従来の対象範囲、アカウントIDとゲートウェイヘッダーが不要な点を原典本文と照合。コード例は転載しない。 |
| update | `basin-sql-automatic-statistics-20261215` | https://developers.cloudflare.com/changelog/post/2026-12-15-automatic-statistics/ | 詳細対照 | 自動統計の目的と有効化のSET文を原典本文と照合。ベンチマーク表は転載せず、効果の一般的な説明に留めた。 |
| update | `waf-release-20261215` | https://developers.cloudflare.com/changelog/post/2026-12-15-waf-release/ | 詳細対照 | Managedへの新規検知（Log）と既存2件の名称・メタデータ更新（アクション不変）を原典のルール表と照合。表は転載しない。 |
| update | `workers-tls-key-exchange-group-20261215` | https://developers.cloudflare.com/changelog/post/2026-12-15-tls-client-key-exchange-group/ | 詳細対照 | プロパティの値と意味、RulesとLogpushでも使える点、クライアントとCloudflare間の情報であり接続を引き上げられない注意を原典本文と照合。コード例は転載しない。 |
| update | `browser-isolation-screen-watermarking-20261214` | https://developers.cloudflare.com/changelog/post/2026-12-14-screen-watermarking/ | 詳細対照 | ベータ明記、透かしの敷き詰めと固定、変数や調整項目、読み込めない場合のブロックと印刷時の扱いを原典本文と照合。画面画像は転載しない。 |
| update | `browser-run-lab-webgl-20261214` | https://developers.cloudflare.com/changelog/post/2026-12-14-lab-webgl/ | 詳細対照 | Chrome 159、通常セッションとQuick ActionsではWebGL不可、ラボでの対応範囲と実験的段階・ソフトウェア描画の制約を原典本文と照合。コード例は転載しない。 |
| update | `k2-consume-read-throughput-20261214` | https://developers.cloudflare.com/changelog/post/2026-12-14-consume-read-throughput/ | 詳細対照 | 全体のp99が19%低下した事実、読み取り計画のp99前後値、対象範囲と利用者側変更不要を原典本文と照合。グラフ画像は転載しない。 |
| update | `workers-ai-deepseek-v41-flash-1214-20261214` | https://developers.cloudflare.com/changelog/post/2026-12-14-deepseek-v4.1-flash-1214-workers-ai/ | 詳細対照 | モデル構成と文脈長、推論の既定、料金が1017と同額である点と利用条件、2026-12-28のエイリアス切替を原典本文と照合。ベンチマーク表は転載しない。 |
| update | `workers-ai-clef-2-20261211` | https://developers.cloudflare.com/changelog/post/2026-12-11-clef-2-workers-ai/ | 詳細対照 | 第2世代モデル名、画像上限が4枚から32枚へ増えた事実、応答速度と料金が従来と同じ範囲である点を原典本文と照合。ベンチマーク表やコード例は転載しない。 |
| update | `ai-search-search-for-agents-api-20261211` | https://developers.cloudflare.com/changelog/post/2026-12-11-search-for-agents-api/ | 詳細対照 | ゾーン設定の有効化とインスタンス側フィールドで結び付ける手順、名前空間の扱いとnullでの解除を原典本文と照合。curl例やゾーンIDの値は転載しない。 |
| update | `stream-fast-preview-20261211` | https://developers.cloudflare.com/changelog/post/2026-12-11-fast-preview/ | 詳細対照 | previewFirst指定で先行再生できる事実、20〜30%の高速化、任意指定である点と対象条件を原典本文と照合。コマンド例や変換例は転載しない。 |
| update | `stream-one-generated-caption-20261211` | https://developers.cloudflare.com/changelog/post/2026-12-11-one-generated-caption-per-video/ | 詳細対照 | 生成字幕が動画ごとに1件までとなり追加生成が409になる事実、翻訳ではない点と差し替え・失敗時の扱いを原典本文と照合。 |
| update | `waf-emergency-20261211` | https://developers.cloudflare.com/changelog/post/2026-12-11-emergency-waf-release/ | 詳細対照 | CVE-2026-105519向け新規検知がManagedとFreeの両ルールセットへBlockで追加された事実を原典のルール表と照合。表は転載しない。 |
| update | `ai-gateway-policy-spend-alerts-20261210` | https://developers.cloudflare.com/changelog/post/2026-12-10-policy-spend-alerts/ | 詳細対照 | 上限に対する割合しきい値が最大5件まで設定できる事実と、メール・ウェブフック通知、設定場所を原典本文と照合。JSON例は転載しない。 |
| update | `artifacts-ga-20261210` | https://developers.cloudflare.com/changelog/post/2026-12-10-artifacts-ga/ | 詳細対照 | 一般提供とWorkers Freeへの含有、無料枠の操作・保存量、ローカル開発のイベント購読と浅いフォークを原典本文と照合。料金表は転載せず事実のみ記述。あわせてservices.jsonのartifactsの提供状況を一般提供へ更新（要約文は変更なし）。 |
| update | `cloud-workload-security-proxy-030-20261210` | https://developers.cloudflare.com/changelog/post/2026-12-10-cws-proxy-0-3-0/ | 詳細対照 | 版数0.3.0、SigV4A対応、転送ヘッダー付与、ログのタグ形式変更とRegoフィールドの非推奨化を原典本文と照合。 |
| update | `access-public-path-overrides-20261209` | https://developers.cloudflare.com/changelog/post/2026-12-09-access-public-path-overrides/ | 詳細対照 | 公開パスの上書きで一部パスだけ認証を飛ばせる事実、別アプリ不要である点とパスの指定方法を原典本文と照合。画面画像は転載しない。 |
| update | `agents-createai-clef-decisions-20261209` | https://developers.cloudflare.com/changelog/post/2026-12-09-createai-clef-decisions/ | 詳細対照 | ai.decision()の追加、対象モデルと3形式の質問、実験的である点と必要版数を原典本文と照合。コード例は転載しない。 |
| update | `browser-run-quick-actions-validation-20261209` | https://developers.cloudflare.com/changelog/post/2026-12-09-br-quick-actions-validation/ | 詳細対照 | 成立しない待機指定とビューポート値が400になる事実、/scrapeと/linksで指定が効くようになった点を原典本文と照合。 |
| update | `gateway-traffic-profiles-20261209` | https://developers.cloudflare.com/changelog/post/2026-12-09-traffic-profiles/ | 詳細対照 | 条件の組を名前付きで再利用できる事実、1区分のみで構成される点と一括反映・切り離しを原典本文と照合。 |
| update | `security-center-terraform-20261209` | https://developers.cloudflare.com/changelog/post/2026-12-09-security-center-terraform/ | 詳細対照 | security.txtとスキャン設定をTerraformの2リソースで管理できる事実を原典本文と照合。設定例は転載しない。 |
| update | `waf-emergency-20261209` | https://developers.cloudflare.com/changelog/post/2026-12-09-emergency-waf-release/ | 詳細対照 | CVE-2026-145705とCVE-2026-142748向け新規検知の追加と既存検知の改名（内容不変）を原典のルール表と照合。表は転載しない。 |
| update | `waf-release-20261209` | https://developers.cloudflare.com/changelog/post/2026-12-09-waf-release/ | 詳細対照 | CVE-2026-131914の検知がLogからBlockへ移った事実と、CVE-2026-21589のベータ版ルールの統合を原典のルール表と照合。表は転載しない。 |
| update | `workers-ai-clairic-faster-20261209` | https://developers.cloudflare.com/changelog/post/2026-12-09-clairic-faster-more-images/ | 詳細対照 | 遅延改善の範囲、画像・ページ上限が4から32への増加、精度不変と割引終了後の料金を原典本文と照合。表やコード例は転載しない。 |
| update | `agents-pi18-opencode24-20261208` | https://developers.cloudflare.com/changelog/post/2026-12-08-pi-harness-pi-1-8/ | 詳細対照 | SDK v0.35.1でのPi 1.8とOpenCode 2.4対応、保存形式変更により旧版へ戻せない注意とoperationIdの制約を原典本文と照合。 |
| update | `artifacts-shallow-fork-20261208` | https://developers.cloudflare.com/changelog/post/2026-12-08-shallow-fork/ | 詳細対照 | 1コミットのファイルだけを写し履歴や他ブランチを持ち込まない事実を原典本文と照合。API例は転載しない。 |
| update | `containers-manage-snapshots-20261208` | https://developers.cloudflare.com/changelog/post/2026-12-08-manage-snapshots/ | 詳細対照 | スナップショットの一覧・取得・削除がCLIとAPIで可能になった事実と、削除の制約を原典本文と照合。コマンド例は転載しない。 |
| update | `containers-shell-without-ssh-keys-20261208` | https://developers.cloudflare.com/changelog/post/2026-12-08-shell-without-ssh-keys/ | 詳細対照 | キーなし接続の対象ポリシーと、対象外の場合やポート転送ではOpenSSHを使う点を原典本文と照合。 |
| update | `gateway-device-attributes-20261208` | https://developers.cloudflare.com/changelog/post/2026-12-08-device-attribute-selectors/ | 詳細対照 | 端末属性を姿勢チェックなしで条件にできる事実、セレクターの種類とポリシー種別ごとの対象を原典本文と照合。式の例は転載しない。 |
| update | `r2-pricing-2027-20261208` | https://developers.cloudflare.com/changelog/post/2026-12-08-r2-pricing-update/ | 詳細対照 | Standard保存料金の新旧額と契約種別ごとの適用時期、その他料金と外向き転送無料が不変である点を原典の表と照合。表は転載せず金額と日付の事実のみ記述。 |
| update | `waf-ai-security-prompt-injection-20261208` | https://developers.cloudflare.com/changelog/post/2026-12-08-ai-security-for-apps-prompt-injection-detection/ | 詳細対照 | 検知モデルの更新と、検知スコアの観測値が変わり得る点を原典本文と照合。原典が短文のため要約も短い事実のみに留めた。 |
| update | `waf-emergency-20261208` | https://developers.cloudflare.com/changelog/post/2026-12-08-emergency-waf-release/ | 詳細対照 | 両ルールセットへの緊急更新と異常URLパスの検知追加を原典のルール表と照合。原典に脆弱性の個別説明がないため、要約でも推測を加えていない。表は転載しない。 |
| update | `api-shield-schema-analytics-beta-20261207` | https://developers.cloudflare.com/changelog/post/2026-12-07-learned-schema-analytics/ | 詳細対照 | ベータ提供である明記、違反の内訳やサンプルを確認できる範囲、読み取り専用で推定値である注意を原典本文と照合。 |
| update | `basin-sql-query-latency-20261207` | https://developers.cloudflare.com/changelog/post/2026-12-07-basin-sql-query-latency-improvements/ | 詳細対照 | メタデータ取得の3つの改善と遅延の改善率、キャッシュ時も最新確認を行う点を原典本文と照合。表は転載しない。 |
| update | `r2-legacy-custom-domain-deprecated-20261207` | https://developers.cloudflare.com/changelog/post/2026-12-07-r2-legacy-custom-domain-routes-deprecated/ | 詳細対照 | 旧パスの非推奨化と2027-06-30の終了、後継パスの機能と移行時に必要な項目を原典本文と照合。curl例は転載しない。 |
| update | `ai-gateway-policies-20261204` | https://developers.cloudflare.com/changelog/post/2026-12-04-policies/ | 詳細対照 | ポリシーで利用者・グループ単位にモデルや提供元を許可・拒否できる事実、支出上限のリセット周期と従来の支出制限の非推奨化を原典本文と照合。ポリシー例のJSONは転載しない。 |
| update | `browser-run-kitesurf-updates-20261204` | https://developers.cloudflare.com/changelog/post/2026-12-04-kitesurf-updates/ | 詳細対照 | KitesurfのWebMCP追随、カスタム要素と描画の改善、メモリ削減とPDF検索対応を原典本文と照合。WPTの数値は転載せず事実のみ記述。 |
| update | `k2-consume-latency-20261204` | https://developers.cloudflare.com/changelog/post/2026-12-04-consume-latency/ | 詳細対照 | Consumeの中央値遅延の前後値と改善率、未読が多い場合の効果、利用者側の変更不要を原典の表と照合。表は転載しない。 |
| update | `basin-catalog-object-rbac-20261203` | https://developers.cloudflare.com/changelog/post/2026-12-03-basin-catalog-object-rbac/ | 詳細対照 | オブジェクト単位のロールと範囲指定、メタデータ操作のみを認める範囲とR2権限が別途必要な条件を原典本文と照合。 |
| update | `basin-sql-json-documents-20261203` | https://developers.cloudflare.com/changelog/post/2026-12-03-json-document-size-limit-increase/ | 詳細対照 | JSON文書の上限が2,000バイトから16 MiBへ上がった事実と対象関数の範囲を原典本文と照合。関数名の一覧は転載しない。 |
| update | `stream-queues-event-subscriptions-20261203` | https://developers.cloudflare.com/changelog/post/2026-12-03-event-subscriptions/ | 詳細対照 | Queues購読で受けられる14種類のイベントとキューごとの振り分け、ウェブフックとの違いを原典本文と照合。コマンド例は転載しない。 |
| update | `cloudflare-tunnel-disconnect-replicas-20261203` | https://developers.cloudflare.com/changelog/post/2026-12-03-disconnect-replicas-dashboard/ | 詳細対照 | ダッシュボードからの一括・個別切断と、トークンローテーション時に接続中レプリカも切断できる事実を原典本文と照合。 |
| update | `workers-workerd-clustering-20261203` | https://developers.cloudflare.com/changelog/post/2026-12-03-workerd-self-hosted-durable-objects/ | 詳細対照 | workerdクラスタの実験的提供、バケット保存と条件付き書き込みによる担当決定、引き継ぎ時の扱いを原典本文と照合。設定例や資格情報は転載しない。 |
| update | `ai-gateway-multi-provider-routing-20261202` | https://developers.cloudflare.com/changelog/post/2026-12-02-multi-provider-routing/ | 詳細対照 | 提供元横断の振り分け、2026-12-09以降の新規分の既定有効化、順序指定と価格順を原典本文と照合。コード例は転載しない。 |
| update | `cloud-workload-security-google-cloud-20261202` | https://developers.cloudflare.com/changelog/post/2026-12-02-google-cloud-support/ | 詳細対照 | Google Cloud対応、プロジェクトや場所での絞り込み、プロキシ0.2.0以上の要件を原典本文と照合。フィルタ式は転載しない。 |
| update | `static-route-redistribution-bgp-20261202` | https://developers.cloudflare.com/changelog/post/2026-12-02-static-route-redistribution/ | 詳細対照 | 静的経路の再配布を切り替えられる事実、既定有効と無効時の広告範囲、セッションをリセットしない反映を原典本文と照合。 |
| update | `stream-binding-clips-captions-tokens-20261202` | https://developers.cloudflare.com/changelog/post/2026-12-02-stream-binding-clips-captions-tokens/ | 詳細対照 | バインディングでの切り抜き、制限付きトークン生成、字幕のWebVTT取得を原典本文と照合。コード例は転載しない。 |
| update | `turnstile-china-20261202` | https://developers.cloudflare.com/changelog/post/2026-12-02-turnstile-in-china/ | 詳細対照 | 中国本土内の接続先で処理する提供形態、Enterprise対象、作成時に地域を選ぶ制約を原典本文と照合。スクリプトや秘密情報は転載しない。 |
| update | `warp-windows-ga-20261201` | https://developers.cloudflare.com/changelog/post/2026-12-01-warp-windows-ga/ | 詳細対照 | Windows GA版2026.9.4083.0がホットフィックスである事実と、キャプティブポータルのログイン画面が出ない不具合の対象版を原典本文と照合。 |
| update | `magic-firewall-unified-routing-rate-limiting-20261201` | https://developers.cloudflare.com/changelog/post/2026-12-01-unified-routing-rate-limiting/ | 詳細対照 | Unified Routingでのレート制限対応と対象サブスクリプションの要件を原典本文と照合。原典が短文のため要約も短い事実のみに留めた。 |
| update | `r2-bandwidth-limit-20261201` | https://developers.cloudflare.com/changelog/post/2026-12-01-r2-bandwidth-limit/ | 詳細対照 | 上り下り各100 Gbpsの既定上限、超過時の429と確認場所を原典本文と照合。 |
| update | `waf-release-20261201` | https://developers.cloudflare.com/changelog/post/2026-12-01-waf-release/ | 詳細対照 | 新規検知の追加、廃止と統合されるルール、ルールごとのアクション差を原典のルール表と照合。表は転載しない。 |
| update | `workers-temporal-api-20261201` | https://developers.cloudflare.com/changelog/post/2026-12-01-temporal-api/ | 詳細対照 | Temporal対応、互換性日付2026-12-01以降での有効化とフラグでの有効化を原典本文と照合。コード例は転載しない。 |
| update | `warp-linux-ga-20261130` | https://developers.cloudflare.com/changelog/post/2026-11-30-warp-linux-ga/ | 詳細対照 | Linux GA版2026.9.3927.0の主な追加（接続先自動選択、Diagnostics、低MTUバナー）とMTU処理の見直しを原典の変更一覧と照合。 |
| update | `warp-windows-ga-20261130` | https://developers.cloudflare.com/changelog/post/2026-11-30-warp-windows-ga/ | 詳細対照 | Windows GA版2026.9.3927.0の主な追加（接続先自動選択、アンインストール防止、Diagnostics）とMTU処理の見直しを原典の変更一覧と照合。 |
| update | `warp-macos-ga-20261130` | https://developers.cloudflare.com/changelog/post/2026-11-30-warp-macos-ga/ | 詳細対照 | macOS GA版2026.9.3927.0の最低対応OS 15.0と14非対応、主な追加を原典の変更一覧と照合。 |
| update | `ai-gateway-custom-metadata-limit-20261130` | https://developers.cloudflare.com/changelog/post/2026-11-30-custom-metadata-limit/ | 詳細対照 | カスタムメタデータの上限が5件から10件へ増えた事実、自動付与項目の数え方と12 KB上限を原典本文と照合。ヘッダー例は転載しない。 |
| update | `load-balancing-cmb-eu-analytics-20261130` | https://developers.cloudflare.com/changelog/post/2026-11-30-cmb-eu-analytics/ | 詳細対照 | EU境界アカウントでの分析提供、EU内保存と変更前期間の注意、対象外アカウントへの影響なしを原典本文と照合。データセット名は転載しない。 |
| update | `spectrum-alpn-20261124` | https://developers.cloudflare.com/changelog/post/2026-11-24-edge-alpn/ | 詳細対照 | エッジ終端のSpectrumでALPNプロトコルを優先順に設定できる事実、提示しないクライアントの拒否と未設定時の動作不変を原典本文と照合。設定例は転載しない。2026-11-30回で取りこぼした分の回収。 |
| update | `workers-fetch-redirect-error-20261128` | https://developers.cloudflare.com/changelog/post/2026-11-28-fetch-redirect-error/ | 詳細対照 | redirect: "error"の追加で3モードがそろった事実、リダイレクト時のTypeError拒否と304の扱いを原典本文と照合。コード例は転載せず事実のみを独自要約。 |
| update | `ai-search-search-for-agents-20261125` | https://developers.cloudflare.com/changelog/post/2026-11-25-search-for-agents/ | 詳細対照 | 有効化でAI Searchが自動作成され検索エンドポイントが公開される事実、Markdown結果と全プラン提供・AI Search料金適用を原典本文と照合。curl例は転載しない。 |
| update | `pipelines-sink-credentials-update-20261125` | https://developers.cloudflare.com/changelog/post/2026-11-25-update-sink-credentials-and-pipelines/ | 詳細対照 | シンク資格情報を再作成なしで更新できる事実、失敗パイプラインの自動再起動と編集権限の要件を原典本文と照合。curl例や資格情報の値は転載しない。 |
| update | `d1-insights-index-recommendations-20261125` | https://developers.cloudflare.com/changelog/post/2026-11-25-d1-index-recommendations/ | 詳細対照 | 提案に作成文・対象クエリ・利用指標が含まれる事実と確認場所を原典本文と照合。コマンド例は転載せず事実のみ記述。 |
| update | `images-workers-url-transformations-20261125` | https://developers.cloudflare.com/changelog/post/2026-11-25-worker-scoped-url-transformations/ | 詳細対照 | workers.devとローカル開発でのURL変換対応、Worker単位設定がゾーン設定より優先される事実を原典本文と照合。設定例は転載しない。 |
| update | `workers-for-platforms-dispatch-namespace-naming-20261125` | https://developers.cloudflare.com/changelog/post/2026-11-25-dispatch-namespace-naming-rules/ | 詳細対照 | 命名規則の文字種・先頭・256文字上限とエラーコード100120、既存名前空間は対象外の事実を原典本文と照合。 |
| update | `cache-range-requests-accept-encoding-20261124` | https://developers.cloudflare.com/changelog/post/2026-11-24-range-requests-content-encoding/ | 詳細対照 | 符号化済みキャッシュのレンジ扱いと未対応時の200応答、非キャッシュ時にクライアントのAccept-Encodingを転送する変更を原典本文と照合。RFCへの引用文は転載しない。 |
| update | `email-service-sending-workers-free-20261124` | https://developers.cloudflare.com/changelog/post/2026-11-24-email-sending-workers-free/ | 詳細対照 | Freeプランでは確認済み宛先への送信が無料で枠に数えられない事実、任意宛先にはPaidが必要な条件を原典本文と照合。コード例は転載しない。 |
| update | `images-polish-avif-20261124` | https://developers.cloudflare.com/changelog/post/2026-11-24-avif-in-polish/ | 詳細対照 | AVIF変換の対象形式、WebP併用時の優先順位と配信条件を原典本文と照合。設定コマンド例は転載せず事実のみ記述。 |
| update | `waf-ai-security-prompt-logging-20261124` | https://developers.cloudflare.com/changelog/post/2026-11-24-ai-security-prompt-logging/ | 詳細対照 | ペイロード記録とプロンプト用フィールド参照のカスタムルールを組み合わせる新手順、抽出できない場合の本文記録を原典本文と照合。 |
| update | `waf-emergency-release-20261124` | https://developers.cloudflare.com/changelog/post/2026-11-24-emergency-waf-release/ | 詳細対照 | Free Rulesetへの新規検知2件はいずれもBlockという事実を原典のルール表と照合。表は転載しない。 |
| update | `images-metadata-preservation-20261123` | https://developers.cloudflare.com/changelog/post/2026-11-23-expanded-metadata-preservation/ | 詳細対照 | XMP保持の追加、EXIF保持の拡大、JPEGからのIPTC-IIM保持と形式ごとの差を原典本文と照合。対応表は転載せず要点のみ記述。 |
| update | `k2-metrics-dashboard-graphql-20261123` | https://developers.cloudflare.com/changelog/post/2026-11-23-k2-metrics/ | 詳細対照 | ダッシュボード3か所の指標表示とGraphQLのベータ版データセット4種、遅れ確認時の範囲の注意を原典本文と照合。クエリ例は転載しない。 |
| update | `workers-for-platforms-namespace-scoped-roles-20261123` | https://developers.cloudflare.com/changelog/post/2026-11-23-namespace-scoped-roles/ | 詳細対照 | 名前空間単位で付与できる4段階ロールの範囲と、対象外のWorkersへ権限が及ばない事実を原典本文と照合。手順は逐語転載しない。 |
| update | `workers-durable-objects-previews-profiling-20261123` | https://developers.cloudflare.com/changelog/post/2026-11-23-previews-profiling/ | 詳細対照 | PreviewsのデプロイでCPU・ヒープのプロファイルが取れる事実とデプロイIDとの対応を原典本文と照合。コマンド例や画面画像は転載しない。 |
| update | `dns-foundation-dns-boolean-removed-20261123` | https://developers.cloudflare.com/changelog/post/2026-11-23-remove-foundation-dns-boolean/ | 詳細対照 | foundation_dnsの返却・受付終了、nameserversのtypeへの移行、7日間の展開と契約不変の事実を原典本文と照合。JSON例は転載しない。 |
| update | `agents-pi-16-tools-wait-20261120` | https://developers.cloudflare.com/changelog/post/2026-11-20-pi-harness-pi-1-6/ | 詳細対照 | SDK v0.34.0とPi 1.6、待機できるツールと既存履歴からのセッション開始、1.5へ戻せない注意を原典本文と照合。コード例は転載せず事実のみを独自要約。 |
| update | `browser-run-script-endpoint-20261120` | https://developers.cloudflare.com/changelog/post/2026-11-20-script-endpoint/ | 詳細対照 | /scriptの2エンドポイント、Worker不要の実行方式とセッションが自動で閉じない注意を原典本文と照合。curl例は転載しない。 |
| update | `images-hosted-delivery-analytics-20261120` | https://developers.cloudflare.com/changelog/post/2026-11-20-hosted-image-delivery-analytics/ | 詳細対照 | 最大30日の配信データ、絞り込み軸とSQL APIのデータセットを原典本文と照合。クエリ例は転載せず事実のみ記述。 |
| update | `workers-for-platforms-dispatch-rename-removed-20261120` | https://developers.cloudflare.com/changelog/post/2026-11-20-dispatch-namespace-rename-removed/ | 詳細対照 | 改名拒否のエラーコード100413と移行手順の要点を原典本文と照合。手順の逐語転載はせず事実のみを独自要約。 |
| update | `browser-run-snapshot-formats-20261119` | https://developers.cloudflare.com/changelog/post/2026-11-19-snapshot-all-formats/ | 詳細対照 | 追加4形式、最低2形式の条件、json形式のWorkers AI利用と全体失敗の扱いを原典本文と照合。コード例は転載しない。 |
| update | `durable-objects-runtime-update-reliability-20261119` | https://developers.cloudflare.com/changelog/post/2026-11-19-durable-objects-runtime-update-reliability/ | 詳細対照 | 再起動時の合意グループ離脱によるリセット低減、全地域有効と再接続が依然必要な注意を原典本文と照合。 |
| update | `images-gaussian-sharpening-20261119` | https://developers.cloudflare.com/changelog/post/2026-11-19-configurable-sharpening/ | 詳細対照 | ガウシアン方式の追加とamount・sigma・thresholdの範囲を原典本文と照合。設定例は転載せず数値の事実のみ記述。 |
| update | `r2-operations-requests-per-second-20261119` | https://developers.cloudflare.com/changelog/post/2026-11-19-r2-requests-per-second/ | 詳細対照 | Class A/B操作のRPS表示切り替えを原典本文と照合。画面画像は転載しない。 |
| update | `spectrum-dashboard-redesign-20261119` | https://developers.cloudflare.com/changelog/post/2026-11-19-redesigned-dashboard/ | 詳細対照 | 画面刷新の内容と新規TCP/UDPアプリでIP Access Rulesが既定オフになる変更、既存設定不変を原典本文と照合。 |
| update | `stream-ll-hls-b-frame-warning-20261119` | https://developers.cloudflare.com/changelog/post/2026-11-19-ll-hls-b-frame-warning/ | 詳細対照 | 警告コードと通知先、対処の選択肢を原典本文と照合。事実のみを独自要約。 |
| update | `waf-emergency-ruby-php-20261119` | https://developers.cloudflare.com/changelog/post/2026-11-19-emergency-waf-release/ | 詳細対照 | Ruby新規検知のBlock、PHP既存検知の更新、Managed向け追加検知のLog/Blockを原典のルール表と照合。表は転載しない。 |
| update | `workers-containers-inbound-tcp-grpc-20261119` | https://developers.cloudflare.com/changelog/post/2026-11-19-inbound-tcp/ | 詳細対照 | Public Betaの明記、Spectrum経由の接続経路とPro/Businessの上限条件を原典本文と照合。図やコード例は転載しない。 |
| update | `workers-pages-version-retention-20261119` | https://developers.cloudflare.com/changelog/post/2026-11-19-workers-pages-version-retention/ | 詳細対照 | 30日保持と直近100件・デプロイ中の例外、削除後のURL無効を原典本文と照合。 |
| update | `access-saml-idp-certificate-discovery-20261118` | https://developers.cloudflare.com/changelog/post/2026-11-18-saml-idp-certificate-discovery/ | 詳細対照 | メタデータ取得の要件とキャッシュの注意（即時失効にならない）を原典本文と照合。設定JSON例は転載しない。 |
| update | `hyperdrive-planetscale-startup-program-20261118` | https://developers.cloudflare.com/changelog/post/2026-11-18-hyperdrive-planetscale-startup-program/ | 詳細対照 | Startup Program向け提供とティア別のクレジット上限額を原典本文と照合。表は転載せず金額の事実のみ記述。 |
| update | `hyperdrive-vpc-custom-ca-mtls-20261118` | https://developers.cloudflare.com/changelog/post/2026-11-18-hyperdrive-vpc-custom-ca-mtls/ | 詳細対照 | 独自CAとmTLSの対象、必要なツール版数とダッシュボード未対応を原典本文と照合。コマンド例は転載しない。 |
| update | `images-consistent-interfaces-20261118` | https://developers.cloudflare.com/changelog/post/2026-11-18-consistent-optimization-interfaces/ | 詳細対照 | パラメーター構造の統一、従来記法の継続、border/drawのURL対応を原典本文と照合。図や設定例は転載しない。 |
| update | `waf-emergency-java4shell-20261118` | https://developers.cloudflare.com/changelog/post/2026-11-18-emergency-waf-release/ | 詳細対照 | Java4Shell向け新規検知6件の対象とLog既定を原典のルール表と照合。表は転載しない。 |
| update | `ai-search-file-summaries-20261117` | https://developers.cloudflare.com/changelog/post/2026-11-17-file-summaries/ | 詳細対照 | 3チャンク以上の条件、既定オフと再索引、LLM費用が別請求になる注意を原典本文と照合。 |
| update | `images-tiff-input-20261117` | https://developers.cloudflare.com/changelog/post/2026-11-17-tiff-input-support/ | 詳細対照 | TIFF入力対応と複数ページは先頭のみという制限を原典本文と照合。事実のみを独自要約。 |
| update | `artifacts-local-development-20261116` | https://developers.cloudflare.com/changelog/post/2026-11-16-local-artifacts-development/ | 詳細対照 | ローカルリポジトリの分離、イベント発生、WranglerとGitの要件を原典本文と照合。設定例は転載しない。 |
| update | `browser-run-quick-actions-local-20261113` | https://developers.cloudflare.com/changelog/post/2026-11-13-quick-actions-local-dev/ | 詳細対照 | ローカル実行でquickActionが動く事実、jsonの仮データとKitesurf未対応の制限を原典本文と照合。コード例は転載せず事実のみを独自要約。 |
| update | `ai-search-terraform-namespaces-20261113` | https://developers.cloudflare.com/changelog/post/2026-11-13-terraform-namespaces/ | 詳細対照 | v5.29.0のnamespace引数、import IDへの名前空間追加、データソースの必須化を原典本文と照合。設定例は転載しない。 |
| update | `workers-durable-objects-spend-limits-20261113` | https://developers.cloudflare.com/changelog/post/2026-11-13-spend-management/ | 詳細対照 | WorkersとDurable Objectsの上限・通知設定、上限到達時の利用停止と反映遅延の注意を原典本文と照合。画面画像や図は転載しない。 |
| update | `ai-search-d1-data-source-20261112` | https://developers.cloudflare.com/changelog/post/2026-11-12-d1-data-source/ | 詳細対照 | Beta表記、読み取り専用クエリによる行単位の索引化と定期同期を原典本文と照合。API例は転載せず事実のみ記述。 |
| update | `browser-run-kitesurf-open-source-20261112` | https://developers.cloudflare.com/changelog/post/2026-11-12-kitesurf-open-source/ | 詳細対照 | Apache 2.0での公開、Workers上で動く仕組みとCDP対応、実験的段階とDynamic Workers要件を原典本文と照合。事実のみを独自要約。 |
| update | `d1-export-virtual-tables-20261112` | https://developers.cloudflare.com/changelog/post/2026-11-12-d1-export-virtual-tables/ | 詳細対照 | 仮想テーブルを含むDBのエクスポート対応、sqlite3_cli_only指定、D1へ戻せない制限を原典本文と照合。コマンド例は転載しない。 |
| update | `realtime-realtimekit-token-validity-20261112` | https://developers.cloudflare.com/changelog/post/2026-11-12-realtimekit-auth-token-validity/ | 詳細対照 | 有効期間の指定項目、従来100日固定からの変更、単一トークン失効と課金対象外の扱いを原典本文と照合。API例は転載しない。 |
| update | `realtime-realtimekit-noise-cancellation-20261112` | https://developers.cloudflare.com/changelog/post/2026-11-12-realtimekit-noise-cancellation/ | 詳細対照 | 専用パッケージ名、ブラウザ側で送信前に除去する仕組み、対応範囲とモバイルSDK未対応を原典本文と照合。コード例は転載しない。 |
| update | `tunnel-url-normalization-matrix-20261112` | https://developers.cloudflare.com/changelog/post/2026-11-12-cloudflared-matrix-path-parameters/ | 詳細対照 | 2026.11.0でのセミコロン区切りパス対応、既定有効化の2027-02-08への延期、対象外の範囲を原典本文と照合。事実のみを独自要約。 |
| update | `waf-ai-security-terraform-20261112` | https://developers.cloudflare.com/changelog/post/2026-11-12-ai-security-for-apps-terraform/ | 詳細対照 | プロバイダーv5.29.0の2リソース名と役割を原典本文と照合。Terraform設定例は転載せず事実のみ記述。 |
| update | `workers-ai-embeddinggemma-2-20261112` | https://developers.cloudflare.com/changelog/post/2026-11-12-embeddinggemma-2-workers-ai/ | 詳細対照 | モデル名、768次元と多モーダル対応、次元縮小の選択肢と文脈長を原典本文と照合。コード例は転載しない。 |
| update | `workers-ai-inkling-2-small-20261112` | https://developers.cloudflare.com/changelog/post/2026-11-12-inkling-2-small-workers-ai/ | 詳細対照 | モデル名、MoE構成と文脈長、利用条件とレート上限の違いを原典本文と照合。宣伝表現は使わず事実のみ記述。 |
| update | `waf-payload-logging-custom-rules-20261112` | https://developers.cloudflare.com/changelog/post/2026-11-12-custom-rules-payload-logging/ | 詳細対照 | カスタムルールへの対象拡大、Enterprise限定、公開鍵暗号化とゾーン優先、レート制限除外を原典本文と照合。 |
| update | `access-leaked-service-token-20261111` | https://developers.cloudflare.com/changelog/post/2026-11-11-leaked-service-token-recovery/ | 詳細対照 | GitHub検出時の無効化と管理者通知、交換時の猶予なし、対象となる秘密形式の開始日を原典本文と照合。正規表現は転載しない。 |
| update | `api-shield-web-assets-metric-views-20261111` | https://developers.cloudflare.com/changelog/post/2026-11-11-web-assets-metric-views/ | 詳細対照 | 指標別ビューの種類とサーバー側ソート対応を原典本文と照合。事実のみを独自の短文で記述。 |
| update | `durable-objects-request-routing-20261111` | https://developers.cloudflare.com/changelog/post/2026-11-11-durable-objects-request-routing/ | 詳細対照 | 中継接続を省く手順変更とp99遅延改善の可能性、変更不要の点を原典本文と照合。事実のみを独自要約。 |
| update | `hyperdrive-raised-limits-20261111` | https://developers.cloudflare.com/changelog/post/2026-11-11-hyperdrive-raised-limits/ | 詳細対照 | 設定上限25から100、接続上限100から1,500への引き上げと対象プランを原典本文と照合。数値は事実として記述。 |
| update | `realtime-realtimekit-whiteboard-20261111` | https://developers.cloudflare.com/changelog/post/2026-11-11-realtimekit-whiteboard-plugin/ | 詳細対照 | Cloudflareホスト型プラグイン、ボードの保持と参加者限定のアクセスを原典本文と照合。コード例は転載しない。 |
| update | `warp-windows-beta-20261110` | https://developers.cloudflare.com/changelog/post/2026-11-10-warp-windows-beta/ | 詳細対照 | 版数2026.9.2663.1、接続先自動選択、アンインストール防止、DiagnosticsとMTU改善の要点を原典本文と照合。詳細な変更一覧は転載しない。 |
| update | `warp-macos-beta-20261110` | https://developers.cloudflare.com/changelog/post/2026-11-10-warp-macos-beta/ | 詳細対照 | 版数2026.9.2663.1、macOS 15.0最低要件と14非対応、接続先自動選択やDiagnostics追加を原典本文と照合。詳細な変更一覧は転載しない。 |
| update | `warp-windows-ga-20261110` | https://developers.cloudflare.com/changelog/post/2026-11-10-warp-windows-ga/ | 詳細対照 | GA版2026.4.1391.0と証明書チェーンのホットフィックスであることを原典本文と照合。事実のみを独自要約。 |
| update | `warp-linux-ga-20261110` | https://developers.cloudflare.com/changelog/post/2026-11-10-warp-linux-ga/ | 詳細対照 | GA版2026.4.1391.0と証明書チェーンのホットフィックスであることを原典本文と照合。事実のみを独自要約。 |
| update | `warp-macos-ga-20261110` | https://developers.cloudflare.com/changelog/post/2026-11-10-warp-macos-ga/ | 詳細対照 | GA版2026.4.1391.0と証明書チェーンのホットフィックスであることを原典本文と照合。事実のみを独自要約。 |
| update | `stream-faster-mp4-downloads-20261110` | https://developers.cloudflare.com/changelog/post/2026-11-10-faster-mp4-downloads/ | 詳細対照 | 生成が最大40%高速化、変更不要、1分超の動画で効果が大きい点を原典本文と照合。レスポンス例は転載しない。 |
| update | `workers-pages-github-repositories-20261110` | https://developers.cloudflare.com/changelog/post/2026-11-10-user-scoped-github-repositories/ | 詳細対照 | 選択一覧が自分のGitHubアカウント基準になる変更、他者アカウントの扱い、接続済みへの影響なしを原典本文と照合。画面画像は転載しない。 |
| update | `workflows-concurrency-limit-20261110` | https://developers.cloudflare.com/changelog/post/2026-11-10-per-workflow-concurrency-limits/ | 詳細対照 | 上限の指定方法、超過分の待機、アカウント上限と下げた場合の扱い、毎回デプロイ時の注意と必要版数を原典本文と照合。設定例は転載しない。 |
| update | `warp-linux-ga-20261109` | https://developers.cloudflare.com/changelog/post/2026-11-09-warp-linux-ga/ | 詳細対照 | GA版2026.6.906.0と証明書チェーンのホットフィックスであることを原典本文と照合。事実のみを独自要約。 |
| update | `warp-windows-ga-20261109` | https://developers.cloudflare.com/changelog/post/2026-11-09-warp-windows-ga/ | 詳細対照 | GA版2026.6.906.0と証明書チェーンのホットフィックスであることを原典本文と照合。事実のみを独自要約。 |
| update | `warp-macos-ga-20261109` | https://developers.cloudflare.com/changelog/post/2026-11-09-warp-macos-ga/ | 詳細対照 | GA版2026.6.906.0と証明書チェーンのホットフィックスであることを原典本文と照合。事実のみを独自要約。 |
| update | `bots-partitioned-cookie-20261109` | https://developers.cloudflare.com/changelog/post/2026-11-09-partitioned-bm-cookie/ | 詳細対照 | Partitioned付与の条件、iframe内での保持と継続判定への効果を原典本文と照合。事実のみを独自要約。 |
| update | `durable-objects-startup-placement-20261109` | https://developers.cloudflare.com/changelog/post/2026-11-09-durable-objects-reactivation-placement/ | 詳細対照 | 最終実行マシンでの再起動、データ再読込の軽減、全リージョン有効で対応不要の点を原典本文と照合。事実のみを独自要約。 |
| update | `ai-gateway-provider-key-activity-20261106` | https://developers.cloudflare.com/changelog/post/2026-11-06-provider-key-security/ | 詳細対照 | プロバイダーキーの最終利用・更新日と90日超の表示、2026年11月からの記録開始を原典本文と照合。事実のみを独自の短文で記述し、公式表現は転載しない。 |
| update | `access-passkeys-20261106` | https://developers.cloudflare.com/changelog/post/2026-11-06-access-passkeys/ | 詳細対照 | パスキーでのログイン対応、登録時の本人確認、管理者による許可と削除を原典本文と照合。画面画像は転載せず事実のみを独自要約。 |
| update | `workers-ai-model-deprecations-20261105` | https://developers.cloudflare.com/changelog/post/2026-11-05-planned-model-deprecations/ | 詳細対照 | 2026-11-20の廃止日、当初の11-15からの延期、廃止後の410とエラーコード5028を原典本文と照合。モデル一覧は転載せず影響の要旨のみ記述。 |
| update | `durable-objects-automatic-retries-20261105` | https://developers.cloudflare.com/changelog/post/2026-11-05-durable-objects-automatic-retries/ | 詳細対照 | 自動再試行の既定回数と時間上限、対象外のエラー、二重実行回避と必要バージョンを原典本文と照合。コード例は転載しない。 |
| update | `ai-gateway-model-aliases-20261104` | https://developers.cloudflare.com/changelog/post/2026-11-04-model-aliases/ | 詳細対照 | エイリアスの順次フォールバックとスマートルーティング、再デプロイ不要、ゲートウェイ単位の範囲を原典本文と照合。API例は転載しない。 |
| update | `personal-agent-policies-20261104` | https://developers.cloudflare.com/changelog/post/2026-11-04-personal-agent-policies/ | 詳細対照 | 設定名の変更と主要Personal Agentsの個別設定を原典本文と照合。事実のみを独自要約し、画面画像は転載しない。 |
| update | `browser-isolation-keyboard-readonly-20261104` | https://developers.cloudflare.com/changelog/post/2026-11-04-granular-keyboard-controls/ | 詳細対照 | Betaの読み取り専用キー操作、残せる操作と他設定との組み合わせ、API指定値を原典本文と照合。事実のみを独自要約。 |
| update | `magic-firewall-cve-2026-98432-rule-20261104` | https://developers.cloudflare.com/changelog/post/2026-11-04-cve-2026-98432-managed-rule/ | 詳細対照 | CVE番号、新規管理ルール、既定無効とLogからBlockへの手順を原典本文と照合。ルールID等の表記は事実として扱い独自要約。 |
| update | `load-balancing-private-session-affinity-20261104` | https://developers.cloudflare.com/changelog/post/2026-11-04-private-lb-session-affinity/ | 詳細対照 | Hash指定とip_cookieによる固定、One Clientでは端末識別になる点を原典本文と照合。図は転載せず事実のみ記述。 |
| update | `warp-linux-client-20261103` | https://developers.cloudflare.com/changelog/post/2026-11-03-warp-linux-ga/ | 詳細対照 | Linux版GAの版数2026.7.1385.0と証明書チェーンのホットフィックスを原典本文と照合。事実のみを独自要約。 |
| update | `agents-pi15-20261103` | https://developers.cloudflare.com/changelog/post/2026-11-03-pi-harness-pi-1-5/ | 詳細対照 | Pi 1.5化による保存・処理の改善、APIの置換と廃止、旧版で読めない注意を原典本文と照合。コード例は転載しない。 |
| update | `ai-gateway-required-authentication-20261103` | https://developers.cloudflare.com/changelog/post/2026-11-03-required-authentication/ | 詳細対照 | 新規ゲートウェイの認証必須、無効化不可と400応答、既存分の扱いを原典本文と照合。設定例は転載せず事実のみ記述。 |
| update | `browser-run-crawl-diagnostics-20261103` | https://developers.cloudflare.com/changelog/post/2026-11-03-crawl-result-diagnostics/ | 詳細対照 | URLごとのoutcomeと最大50オリジンのrobots.txt診断を原典本文と照合。JSON例は転載せず事実のみを独自要約。 |
| update | `r2-request-metrics-breakdown-20261103` | https://developers.cloudflare.com/changelog/post/2026-11-03-r2-request-error-breakdowns/ | 詳細対照 | 地域別の活動比較とステータスコード別のエラー確認、絞り込み条件を原典本文と照合。画面画像は転載しない。 |
| update | `ai-search-billing-sync-20261102` | https://developers.cloudflare.com/changelog/post/2026-11-02-billing-postponed-default-sync-interval/ | 詳細対照 | 課金開始の2026-12-01への延期と既定同期間隔の24時間化を原典本文と照合。料金自体の転載はせず事実のみ記述。 |
| update | `access-service-token-tags-20261102` | https://developers.cloudflare.com/changelog/post/2026-11-02-service-token-tags/ | 詳細対照 | タグの上限5件、検索・絞り込み、タグ条件での認可を原典本文と照合。ポリシー例は転載せず事実のみを独自要約。 |
| update | `workers-module-registry-default-20261102` | https://developers.cloudflare.com/changelog/post/2026-11-02-module-registry-default/ | 詳細対照 | 2026-11-17以降の互換性日付での既定化、requireの条件と従来動作を保つフラグを原典本文と照合。コード例は転載しない。 |
| update | `workers-request-signal-default-20261102` | https://developers.cloudflare.com/changelog/post/2026-11-02-request-signal-default/ | 詳細対照 | 2026-11-17以降の互換性日付での既定有効化、オプトアウト方法と対象外の動作を原典本文と照合。コード例は転載しない。 |
| update | `browser-run-chrome-152-20261030` | https://developers.cloudflare.com/changelog/post/2026-10-30-chrome-152/ | 詳細対照 | Chrome 152への更新と既定User-Agentの変更、Quick Actions改善を原典本文と照合。事実のみを独自の短文で記述し、公式表現は転載しない。 |
| update | `d1-query-result-50mb-20261030` | https://developers.cloudflare.com/changelog/post/2026-10-30-query-result-size-limit/ | 詳細対照 | 2026-11-04適用の50MB上限、対象外のImport/Export、分割取得の必要性を原典本文と照合。エラーメッセージ等の原文は転載しない。 |
| update | `durable-objects-deferred-code-updates-20261030` | https://developers.cloudflare.com/changelog/post/2026-10-30-durable-objects-deferred-code-updates/ | 詳細対照 | 既定の遅延適用、最大5分の保持、即時適用の選択肢とベストエフォートの注意を原典本文と照合。設定コード例は転載しない。 |
| update | `waf-nuxt-ipx-emergency-20261030` | https://developers.cloudflare.com/changelog/post/2026-10-30-emergency-waf-release/ | 詳細対照 | Nuxt Image／IPX向け新規検知ルール、既定無効、部分的カバーと修正推奨を原典のルール表と照合。表は転載しない。 |
| update | `magic-wan-regional-gateway-20261030` | https://developers.cloudflare.com/changelog/post/2026-10-30-cloudflare-wan-regional-processing/ | 詳細対照 | WAN向けGateway処理リージョン、対象外の処理、アカウントチーム依頼の前提を原典本文と照合。事実のみを独自要約。 |
| update | `dns-records-experience-default-20261030` | https://developers.cloudflare.com/changelog/post/2026-10-30-classic-dns-records-page-retired/ | 詳細対照 | 新画面の全プラン既定化、旧画面の終了、レコード種類変更の対応を原典本文と照合。事実のみを独自要約。 |
| update | `workers-byoip-context-20261030` | https://developers.cloudflare.com/changelog/post/2026-10-30-byoip-workers-subrequest-context/ | 詳細対照 | 2026-10-30の一次確認で旧URL（2026-10-13版）の404を確認済みだった記事について、2026-11-02に同題の公式再公開記事を取得し、CF-Worker等の保持事実と別ゾーン時のCF-Connecting-IPの扱いを照合したため再評価。旧行は本行に置き換える。 |
| update | `agents-skills-files-20261029` | https://developers.cloudflare.com/changelog/post/2026-10-29-agent-skills-from-files/ | 詳細対照 | Skillsのファイル化、読み込み元、破壊的変更と必要バージョンを原典本文と照合。コード例は転載せず事実のみ記述。 |
| update | `agents-internal-hostnames-20261028` | https://developers.cloudflare.com/changelog/post/2026-10-28-browser-internal-hostnames/ | 詳細対照 | 内部ホスト名による開発サーバープレビュー、対象の選択方法、必要バージョンを原典本文と照合。コード例は転載しない。 |
| update | `china-network-native-challenge-20261028` | https://developers.cloudflare.com/changelog/post/2026-10-28-china-native-challenge-pages/ | 詳細対照 | 本土ホストのTurnstileへの切替、自動適用で操作不要である点を原典本文と照合。事実のみを独自要約。 |
| update | `workers-static-assets-base-path-20261028` | https://developers.cloudflare.com/changelog/post/2026-11-11-static-assets-base-path/ | 詳細対照 | 2026-10-28版の原典URLが404になったことを2026-11-16に実ブラウザで確認。同じbase_path機能（Wrangler 4.148.0以降）を公式が2026-11-11に再公開し、cf側の設定（worker.assets.basePath、cf 1.0.0-beta.13以降）が加わったため、既存行の出典・公開日・要約を再公開記事に合わせて再評価した。設定コード例は転載しない。 |
| update | `workers-vpc-virtual-network-20261028` | https://developers.cloudflare.com/changelog/post/2026-10-28-virtual-network-bindings/ | 詳細対照 | バインディングごとの仮想ネットワーク指定と既定指定の継続を原典本文と照合。設定コード例は転載しない。 |
| update | `access-custom-pages-20261027` | https://developers.cloudflare.com/changelog/post/2026-10-27-access-custom-pages/ | 詳細対照 | 対象4ページのテンプレート対応と割り当て方法を原典本文と照合。事実のみを独自要約し、画面画像は転載しない。 |
| update | `workflows-jurisdiction-20261027` | https://developers.cloudflare.com/changelog/post/2026-10-27-workflow-jurisdictions/ | 詳細対照 | 対応する管轄地域、作成時決定で変更不可、必要バージョンを原典本文と照合。設定コード例は転載しない。 |
| update | `agents-computer-recovery-20261026` | https://developers.cloudflare.com/changelog/post/2026-10-26-computer-durable-javascript/ | 詳細対照 | v0.7.0の中断後再開と承認待ち、再開時に呼び出しが繰り返され得る注意を原典本文と照合。コード例は転載しない。 |
| update | `waf-brotli-nextjs-emergency-20261025` | https://developers.cloudflare.com/changelog/post/2026-10-25-emergency-waf-release/ | 詳細対照 | CVE番号、Log既定、既存Block上書きの影響を原典本文と照合。具体的なリスクを事実中心に編集。 |
| update | `d1-undelete-seven-days-20261023` | https://developers.cloudflare.com/changelog/post/2026-10-23-undelete-seven-day-window/ | 詳細対照 | 7日制限の条件と削除後の復元可否を原典本文と照合。機能変更の事実のみ記述。 |
| update | `workers-builds-package-manager-20261023` | https://developers.cloudflare.com/changelog/post/2026-10-23-workers-builds-pin-npm-version/ | 詳細対照 | packageManagerによるnpm固定と対象パッケージマネージャーを記事本文で照合。コード例は転載せず簡潔化。 |
| update | `warp-windows-beta-20261022` | https://developers.cloudflare.com/changelog/post/2026-10-22-warp-windows-beta/ | 詳細対照 | Betaバージョン・Global Acceleration・アンインストール保護・MTU改善を公式の変更一覧と照合。 |
| update | `warp-macos-beta-20261022` | https://developers.cloudflare.com/changelog/post/2026-10-22-warp-macos-beta/ | 詳細対照 | macOS 15.0最低要件と14非対応・接続関連の改善を原典のBetaリリースノートと照合。 |
| update | `agents-mcp-sse-retirement-20261022` | https://developers.cloudflare.com/changelog/post/2026-10-22-cloudflare-mcp-servers-retire-sse/ | 詳細対照 | MCPサーバーの/mcp対応・/sse廃止とHTTP 410を記事の明示事項で照合。 |
| update | `agents-pi14-20261022` | https://developers.cloudflare.com/changelog/post/2026-10-22-pi-harness-pi-1-4/ | 詳細対照 | Pi 1.4／SDK 0.30.0、復旧改善、ストレージ互換性の注意を原典本文と照合。 |
| update | `sandboxes-emudhra-ca-20261022` | https://developers.cloudflare.com/changelog/post/2026-10-22-emudhra-certificates/ | 詳細対照 | SDK 0.x／1.x別の必要対応を原典本文と照合。詳細な手順は転載せず利用者が実施すべき要旨を簡略化。 |
| update | `tunnel-path-normalization-20261022` | https://developers.cloudflare.com/changelog/post/2026-10-22-cloudflared-path-normalization/ | 詳細対照 | 2026.10.0と2027-01-25の切替予定およびAccess条件を原典本文と照合。 |
| update | `tunnel-read-monitor-ga-20261022` | https://developers.cloudflare.com/changelog/post/2026-10-22-granular-read-and-monitor-ga/ | 詳細対照 | Tunnel単位のRead And Monitorロール、ログのストリーミング、GAを記事で照合。 |
| update | `agents-createai-20261021` | https://developers.cloudflare.com/changelog/post/2026-10-21-createai/ | 詳細対照 | createAI追加と旧2プロバイダーの非推奨を記事本文と照合。サンプルコードや比喩は転記しない。 |
| update | `basin-sql-offset-20261021` | https://developers.cloudflare.com/changelog/post/2026-10-21-basin-sql-offset/ | 詳細対照 | OFFSETとLIMITの役割を記事と照合。原典のSQLコード例は転載しない。 |
| update | `waf-managed-emergency-20261021` | https://developers.cloudflare.com/changelog/post/2026-10-21-emergency-waf-release-cfmr/ | 詳細対照 | Managed Rulesetへの異常実行検知7ルールとBlock動作を原典のルール表と照合。 |
| update | `waf-free-emergency-20261021` | https://developers.cloudflare.com/changelog/post/2026-10-21-emergency-waf-release-free/ | 詳細対照 | Free Rulesetの7ルールとBlock動作を原典のルール表と照合。表は転載しない。 |
| update | `warp-windows-client-2026-10-20` | https://developers.cloudflare.com/changelog/post/2026-10-20-warp-windows-ga/ | 詳細対照 | Windows GA版のバージョンと証明書チェーン修正を原典本文と照合。 |
| update | `warp-macos-client-2026-10-20` | https://developers.cloudflare.com/changelog/post/2026-10-20-warp-macos-ga/ | 詳細対照 | macOS GA版のバージョンと証明書チェーン修正を原典本文と照合。 |
| update | `warp-linux-client-2026-10-20` | https://developers.cloudflare.com/changelog/post/2026-10-20-warp-linux-ga/ | 詳細対照 | Linux GA版のバージョンと証明書チェーン修正を原典本文と照合。 |
| update | `agents-mcp-step-up-2026-10-19` | https://developers.cloudflare.com/changelog/post/2026-10-19-cloudflare-mcp-step-up/ | 詳細対照 | MCP Step-up認可による追加権限の要求タイミングを原典本文で照合。 |
| update | `bots-precursor-monitor-mode-2026-10-19` | https://developers.cloudflare.com/changelog/post/2026-10-19-precursor-monitor-mode/ | 詳細対照 | Precursor Monitorでボットスコア・Challenge結果へ影響させず検知を確認できる点を照合。 |
| update | `cloud-workload-security-beta-20261019` | https://developers.cloudflare.com/changelog/post/2026-10-19-cloud-workload-security-beta/ | 詳細対照 | CWSのBeta提供・APIポリシーとZero Trust Freeの利用条件を原典本文と照合。 |
| update | `workers-ai-clairic-preview-2026-10-19` | https://developers.cloudflare.com/changelog/post/2026-10-19-clairic-workers-ai/ | 詳細対照 | ClairicのPreview・型付き値抽出を原典と照合。公式の具体的な入力例は使わない。 |
| update | `workers-ai-deepseek-v41-flash-2026-10-19` | https://developers.cloudflare.com/changelog/post/2026-10-19-deepseek-v4.1-flash-workers-ai/ | 詳細対照 | モデル提供開始・モデル名称を原典本文と照合。マーケティング用表現は使用しない。 |
| update | `workers-cron-local-explorer-2026-10-17` | https://developers.cloudflare.com/changelog/post/2026-10-17-local-explorer-cron-triggers/ | 詳細対照 | Local Explorerでscheduled()を手動実行可能になった機能を原典本文と照合。 |
| update | `ai-search-cjk-keyword-search-2026-10-16` | https://developers.cloudflare.com/changelog/post/2026-10-16-cjk-keyword-search/ | 詳細対照 | trigram・CJK検索のサポート事実を原典本文と照合。公式例文は転載しない。 |
| update | `tunnels-platforms-50000-routes-2026-10-16` | https://developers.cloudflare.com/changelog/post/2026-10-16-tunnels-for-platforms-and-50k-routes/ | 詳細対照 | デフォルト5万ルートとTunnels for Platformsを原典と照合。料金・上限の別数値は転載しない。 |
| update | `gateway-workers-public-beta-20261015` | https://developers.cloudflare.com/changelog/post/2026-10-15-gateway-workers-public-beta/ | 詳細対照 | Gateway HTTPポリシーからWorkersへのForward連携および全Zero Trustプラン対象を原典と照合。 |
| update | `workers-build-tooling-20261014` | https://developers.cloudflare.com/changelog/post/2026-10-14-workers-builds-default-tooling/ | 詳細対照 | 既定ツールチェーンのバージョン更新、個別指定による上書きを原典の表と照合。表は転載しない。 |
| update | `workers-runtime-grace-period-20261012` | https://developers.cloudflare.com/changelog/post/2026-10-12-longer-runtime-update-grace-period/ | 詳細対照 | 最大20分の猶予およびWebSocketが途中切断され得る注意書きを原典本文と照合。 |

## 今後の実務

1. **一次確認61件**: 公式原文の文章・段落構成（英語の逐語翻訳、比喩、具体的なユースケースの順番を含む）とJSONの個別フィールドを詳細に対照。必要なら記述をさらに短い独自の事実説明に書き換え、台帳の判定と根拠を更新する。
2. **404の1件**: Cloudflare公式の元記事または同等の一次記録を見つけてURLと日付・内容を検証。見つからなければ、無理に公式リンクを別のページで代用しない。記事を残すか非掲載にするかは根拠に基づき判断する。
3. **LICENSE著作権者**: Git履歴以外に第三者の寄稿・外部素材の取り込みがあるか、所有者に確認する。外部コードや文章があるなら個別のライセンスを保全する。
4. **公開確認**: 詳細表示から各サービスの公式Docs、各Changelogへのリンクを確認する。404記事のリンクを「正常」と判定しない。
5. **レビューゲート**: 90件がすべて詳細対照済みになり、要原典再確認0件、権利者確認が揃うまでIssue #10は閉じない。新しい掲載文を追加・更新した場合は台帳の判定を再評価する。

