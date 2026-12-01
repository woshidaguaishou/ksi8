# S3 Server Access Logging 詳細設計

## 1. 基本設計からの引継ぎ

S3 Server Access Loggingの詳細設計は、「4.4 監査・ログ 基本設計書」に記載された以下の方針に基づく。

| 出典 | 基本設計の記載内容 | 詳細設計への反映 |
|---|---|---|
| 1.3 前提・制約（監査ログの取得設定） | 監査・アクセスログを取得し、規定の保存期間に従って保管する | S3サーバーアクセスログの保存期間を450日とする |
| 4.1 ログ管理の全体方針「データ利活用基盤のログ設計との差分」 | S3アクセスログは既存のアクセスログバケットを利用し、新規S3バケットにはLogging設定を追加する | 各環境の既存アクセスログバケットを継続利用し、AIエージェント基盤の対象S3バケット側にServer Access Loggingを設定する |
| 5.1 レイヤー別の取得ログ一覧「基盤共通」 | S3 Server Access Logsを取得対象とする | 各送信元S3バケットのアクセス記録を、同一アカウント・同一リージョンのアクセスログバケットへ配信する |

本対応では、既存アクセスログバケットの再構築は行わない。AIエージェント基盤で新規作成または本対応の管理対象とするS3バケットに対して、Server Access Loggingの設定を追加する。

## 2. 調査・設計対象環境

| 環境 | AWSアカウント | 用途 |
|---|---|---|
| 本番環境 | `182066453934` | 正式基盤の設計・構築対象 |
| 開発環境 | `035611741483` | 正式基盤の設計・構築対象 |
| MVP環境 | `049145893238` | 先行MVP環境。既存設定の比較参照及び本対応で追加するリソースの設計対象 |

対象リージョンは `ap-northeast-1` とする。

S3 Server Access Loggingでは、送信元バケットと保存先バケットを同一AWSアカウントかつ同一リージョンに配置する。このため、環境をまたいだアクセスログの直接配信は行わない。

## 3. 環境別設定比較

### 3.1 アクセスログ保存先

| 項目 | 本番環境 | 開発環境 | MVP環境 | 差分・判定 |
|---|---|---|---|---|
| 保存先S3バケット | `datautl-prd-gdp-apne1-s3-bucket-accesslog` | `datautl-dev-gdp-apne1-s3-bucket-accesslog` | `datautl-prd-gyoumu014-apne1-s3-bucket-accesslog` | 環境ごとに同一アカウント内の既存バケットを使用 |
| リージョン | `ap-northeast-1` | `ap-northeast-1` | `ap-northeast-1` | なし |
| Public Access Block | 全項目有効 | 全項目有効 | 全項目有効 | なし |
| デフォルト暗号化 | SSE-S3（`AES256`） | SSE-S3（`AES256`） | SSE-S3（`AES256`） | なし |
| SSE-C | 拒否 | 拒否 | 拒否 | なし |
| Object Ownership | `BucketOwnerEnforced` | `BucketOwnerEnforced` | `BucketOwnerEnforced` | なし |
| Versioning | 有効 | 有効 | 有効 | なし |
| 現行オブジェクトの保存期間 | 450日 | 450日 | 450日 | なし |
| 非現行バージョンの削除 | 1日後 | 1日後 | 1日後 | なし |
| 最小TLSバージョン | TLS 1.2 | TLS 1.2 | TLS 1.2 | なし |
| ログ配信サービス | `logging.s3.amazonaws.com` | 同左 | 同左 | なし |
| ログ配信元アカウント制限 | `182066453934` | `035611741483` | `049145893238` | 各環境の自アカウントに制限 |
| ログ読取制限 | `nsd-s3dluser` 以外の `GetObject` を拒否 | `nsd-s3dluser` 以外の `GetObject` を拒否 | Bucket Policyによる同等の明示的拒否なし | MVPのみ差分あり。既存設定を継続利用 |
| 保存先バケット自身のServer Access Logging | 無効 | 無効 | 無効 | ログの再帰出力防止のため変更なし |

### 3.2 実機調査で確認した既存配信

| 環境 | 送信元バケット例 | 保存先 | Target Prefix |
|---|---|---|---|
| 開発 | `datautl-dev-gdp-apne1-s3-bucket-vpcflowlog` | `datautl-dev-gdp-apne1-s3-bucket-accesslog` | 空文字 |
| MVP | `aws-glue-libs-049145893238-ap-northeast-1` | `datautl-prd-gyoumu014-apne1-s3-bucket-accesslog` | 空文字 |
| MVP | `datautl-prd-gyoumu014-apne1-s3-bucket-flowlog` | `datautl-prd-gyoumu014-apne1-s3-bucket-accesslog` | 空文字 |
| MVP | `datautl-prd-gyoumu014-apne1-s3-bucket-waflog` | `datautl-prd-gyoumu014-apne1-s3-bucket-accesslog` | 空文字 |

MVP環境には、アプリケーションスタックが個別に作成した専用アクセスログバケットも存在する。当該ログ経路は各アプリケーションスタック内で完結しているため、本対応では共通アクセスログバケットへの付け替えを行わない。

## 4. 設計内容

### 4.1 保存先アクセスログバケット

本番・開発・MVPの各環境では、実機調査で確認した既存アクセスログバケットを継続利用する。

以下の既存設定は変更しない。

- Public Access Block
- SSE-S3（AES256）によるデフォルト暗号化
- SSE-Cの拒否
- Object Ownership（BucketOwnerEnforced）
- Versioning
- 450日のLifecycle Expiration
- TLS 1.2未満のアクセス拒否
- `logging.s3.amazonaws.com` に対する `s3:PutObject` 許可
- `aws:SourceAccount` によるログ配信元アカウント制限
- 既存タグ

アクセスログ保存先バケットにはServer Access Loggingを設定しない。保存先自身のアクセスログを同一バケットへ出力した場合に発生するログの再帰生成を防止するためである。

### 4.2 送信元S3バケット

AIエージェント基盤のリソース一覧に記載され、本対応で新規作成または管理対象となるS3バケットについては、運用上の必要性及び構築工数を考慮したうえで、原則としてServer Access Loggingを有効化する。

設定値は以下とする。

| 項目 | 設計値 |
|---|---|
| Server Access Logging | 有効 |
| Target Bucket | 環境別の既存アクセスログバケット |
| Target Prefix | 空文字 |
| Target Grants | 設定しない |
| 保存先リージョン | 送信元と同一の `ap-northeast-1` |
| 保存先アカウント | 送信元と同一AWSアカウント |
| 設定方法 | IaC管理対象バケットはIaCへの定義を推奨する。IaC管理外の既存バケットは手動設定も可とする |

Target Prefixは、開発環境及びMVP環境で確認した既存設定を踏襲し、空文字とする。

保存先バケットは `BucketOwnerEnforced` のためACLを使用しない。ログ配信権限は既存Bucket Policyにより付与されており、同一アカウント内の送信元バケット追加に伴うBucket Policyの変更は行わない。

IaCへLogging設定を定義することにより、環境間の設定統一、設定漏れの防止、変更履歴の管理及び再構築時の再現性を確保できる。また、複数バケットへの設定を共通化することで、手動作業に要する工数の削減が期待できる。

一方、対象バケット数が少ない場合や、既存バケットがIaC管理外である場合は、GUIまたはAWS CLIによる手動設定でも実現可能である。IaC化に要する工数が効果を上回る場合は、手動設定を選択してもよい。設定方法は、対象バケットの管理方式及び作業工数を踏まえて決定する。

### 4.3 Logging設定の適用対象

以下の条件をすべて満たすS3バケットを、Server Access Loggingの原則的な適用対象とする。

1. AIエージェント基盤のリソース一覧に記載されていること
2. 本対応で新規作成する、または本対応の管理対象となること
3. `ap-northeast-1` に配置されていること
4. アクセスログ保存先バケット自身ではないこと
5. アプリケーションスタックが独自のアクセスログ経路を既に構成していないこと

主な対象は、業務データのraw/stgバケット、評価データ・エビデンスバケット、添付ファイルバケット、CI/CD Artifactバケット等とする。ただし、アカウント内のすべてのS3バケットに一律で設定するものではない。ログ取得の必要性、既存のログ経路、管理責任及び作業工数を踏まえて対象を決定する。最終的な対象バケット名は、各環境のリソース一覧及び構築方式を正とする。

### 4.4 適用対象外

以下は本対応によるLogging設定の追加対象外とする。

- 各環境のアクセスログ保存先バケット
- CDK Bootstrap Assetバケット（`cdk-hnb659fds-assets-*`）
- AWSまたはツールが管理するAssetバケット
- CloudFormationテンプレート保管用の既存共通バケット
- 本プロジェクトの正式リソース一覧に含まれない既存PoCリソース
- 専用アクセスログバケットへの配信が既にアプリケーションスタック内で構成されているS3バケット

### 4.5 環境別パラメータ

| 環境 | Target Bucket | Target Prefix | Bucket Policy変更 | KMS Key追加 |
|---|---|---|---|---|
| 本番 | `datautl-prd-gdp-apne1-s3-bucket-accesslog` | 空文字 | なし | なし |
| 開発 | `datautl-dev-gdp-apne1-s3-bucket-accesslog` | 空文字 | なし | なし |
| MVP | `datautl-prd-gyoumu014-apne1-s3-bucket-accesslog` | 空文字 | なし | なし |

### 4.6 MVP環境の扱い

MVP環境は、AIエージェント及び生成AI関連機能を先行検証するための既存環境である。本詳細設計ではMVP環境も設計対象に含めるが、既存アプリケーションスタックが構築済みの専用ログ経路は変更しない。

本対応でMVP環境に新規S3バケットを追加する場合、または既存バケットを正式に本対応の管理対象へ組み入れる場合に限り、共通アクセスログバケットへのServer Access Loggingを設定する。

## 5. 構築・変更対象

| 対象 | 対応 |
|---|---|
| 既存アクセスログバケット | 新規作成・変更なし |
| Public Access Block | 変更なし |
| Object Ownership | 変更なし |
| デフォルト暗号化 | 変更なし |
| Versioning | 変更なし |
| Lifecycle | 開発環境の非現行バージョン削除を1日後へ修正し、本番・開発・MVPの設定を統一。それ以外は変更なし |
| Bucket Policy | 変更なし |
| IAM Role／IAM User | 本対応による新規作成・変更なし |
| KMS Key | 新規作成・変更なし |
| 送信元S3バケット | 対象範囲及び工数を確認し、必要なバケットにServer Access Loggingを追加 |
| Target Prefix | 空文字 |
| IaC | IaC管理対象バケットへのLogging定義を推奨する。対象数や管理方式に応じて手動設定も可 |
| MVP既存アプリケーションスタック | 既存の専用ログ経路を継続利用し、変更なし |

## 6. 実機確認方法

### 6.1 保存先バケットの設定確認

```bash
aws sts get-caller-identity

LOG_BUCKET="<環境別アクセスログバケット名>"

aws s3api get-public-access-block --bucket "$LOG_BUCKET"
aws s3api get-bucket-encryption --bucket "$LOG_BUCKET"
aws s3api get-bucket-ownership-controls --bucket "$LOG_BUCKET"
aws s3api get-bucket-lifecycle-configuration --bucket "$LOG_BUCKET"
aws s3api get-bucket-policy --bucket "$LOG_BUCKET"
aws s3api get-bucket-versioning --bucket "$LOG_BUCKET"
aws s3api get-bucket-tagging --bucket "$LOG_BUCKET"
aws s3api get-bucket-logging --bucket "$LOG_BUCKET"
```

### 6.2 送信元バケットのLogging設定確認

```bash
SOURCE_BUCKET="<確認対象バケット名>"

aws s3api get-bucket-logging \
  --bucket "$SOURCE_BUCKET"
```

確認結果に以下が含まれることを確認する。

```json
{
  "LoggingEnabled": {
    "TargetBucket": "<環境別アクセスログバケット名>",
    "TargetPrefix": ""
  }
}
```

### 6.3 ログ配信確認

送信元バケットに対してテストアクセスを実施した後、保存先バケットにアクセスログオブジェクトが作成されることを確認する。

```bash
aws s3api list-objects-v2 \
  --bucket "$LOG_BUCKET" \
  --max-keys 20 \
  --query 'Contents[].{Key:Key,LastModified:LastModified,Size:Size}' \
  --output table
```

S3 Server Access Loggingはベストエフォート配信であり、送信元バケットへのアクセス直後にログオブジェクトが作成されない場合がある。確認時は配信遅延を考慮する。

## 7. 試験項目・正常判定

| 確認項目 | 正常判定 |
|---|---|
| 保存先バケット | 環境別に定めた同一アカウントの既存アクセスログバケットであること |
| Server Access Logging | 対象となる送信元バケットで有効であること |
| Target Prefix | 空文字であること |
| ログオブジェクト作成 | 保存先バケットにアクセスログが配信されること |
| 暗号化 | 配信されたログオブジェクトがSSE-S3で暗号化されること |
| Public Access Block | 4項目すべてが有効であること |
| Object Ownership | `BucketOwnerEnforced` であること |
| Versioning | 有効であること |
| Lifecycle | 現行ログオブジェクトが450日後にExpiration対象となること |
| ログ配信権限 | `logging.s3.amazonaws.com` からの `PutObject` が許可されること |
| アカウント制限 | `aws:SourceAccount` が各環境のアカウントIDに制限されていること |
| 保存先自身のLogging | 無効であること |

## 8. 詳細設計結論

本番・開発・MVPの3環境について、S3 Server Access Loggingの保存先となる既存アクセスログバケットの設定を確認した。

全環境において、Public Access Block、SSE-S3、BucketOwnerEnforced、Versioning、450日のLifecycle及びログ配信用Bucket Policyが設定されており、AIエージェント基盤のアクセスログ保存先として継続利用可能である。

アクセスログ保存先バケットの新規作成、暗号化・Lifecycle・Bucket Policyの変更、IAM及びKMSの追加構築は不要とする。

AIエージェント基盤で新規作成または本対応の管理対象とするS3バケットについては、ログ取得の必要性及び構築工数を考慮したうえで、同一アカウント・同一リージョンの既存アクセスログバケットを保存先とするServer Access Loggingを原則として設定する。

送信元バケットがIaC管理対象の場合は、環境間の設定統一、設定漏れの防止及び作業工数の削減の観点から、IaCへのLogging定義を推奨する。対象数が少ない場合やIaC管理外の既存バケットについては、GUIまたはAWS CLIによる手動設定も可とする。

MVP環境で既にアプリケーションスタックが構築している専用ログ経路は継続利用し、共通アクセスログバケットへの付け替えは行わない。

最終判定：既存アクセスログバケットを継続利用する。送信元S3バケットへのServer Access Loggingは、対象範囲、管理方式及び作業工数を確認したうえで必要なバケットに設定し、IaCまたは手動のうち効率的な方法を選択する。
