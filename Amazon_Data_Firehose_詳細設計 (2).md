# Amazon Data Firehose（AWS WAFログ配信）詳細設計

## 1. 基本設計からの引継ぎ

Amazon Data Firehose（以下、Firehose）の詳細設計は、「4.4 監査・ログ 基本設計書」及びリソース一覧・WBSに記載された以下の方針に基づく。

| 出典 | 基本設計・WBSの記載内容 | 詳細設計への反映 |
|---|---|---|
| 1.3 前提・制約（監査・アクセスログの取得） | AIエージェント基盤で必要となるアクセスログ及びセキュリティログを取得し、S3へ保管する | AWS WAFログはFirehoseを経由して環境別WAFログ用S3バケットへ配信する |
| 4.1 ログ管理の全体方針 | 既存のデータ利活用基盤のログ管理方式を基本とし、既存設定を利用可能な場合は継続利用する | 本番環境及びMVP環境の既存REGIONAL Web ACL向けFirehoseは、実機設定を確認したうえで継続利用する |
| 5.1 レイヤー別の取得ログ一覧 | WAFログを取得し、ログ保管用S3へ保存する | WAFログは対象Web ACLと同一アカウント・同一リージョンのFirehoseへ配信する。基本設計ではREGIONAL/CLOUDFRONTのScope別構築までは規定していない |
| MVP・開発・本番リソース一覧 | WAF、Kinesis Data Firehose、ログ保管用S3を構築対象として整理する | 実機調査に基づき、開発REGIONALを新規構築し、本番・MVPのREGIONALは既存利用とする。CloudFront Scopeは実在するMVPのみ構築対象とする |
| WBS「既存Delivery Stream・流用可否確認」 | 既存Firehoseの有無及び設定内容を確認する | `ap-northeast-1` と `us-east-1` を調査する。`us-east-1` の新規構築は、CloudFront Distribution及びGlobal Web ACLが実在するMVPだけを対象とする |

> **対象ログの区分：** 本書が対象とするのは **AWS WAFログ** である。CloudFront標準アクセスログは基本設計どおり別経路でS3へ配信し、本書のFirehose設計には含めない。

AWS WAFからFirehoseへログを送信する場合、以下のAWS仕様を設計条件とする。

- Firehoseは、ログ取得対象Web ACLと同一AWSアカウントに作成する。
- REGIONAL Web ACL用FirehoseはWeb ACLと同一リージョンに作成する。
- CloudFront用Web ACLのFirehoseは `us-east-1` に作成する。
- Delivery Stream名は `aws-waf-logs-` で開始する。
- Delivery Streamの入力方式は `DirectPut` とする。
- WAF Logging有効化時に、AWS WAFのサービスリンクロール `AWSServiceRoleForWAFV2Logging` を使用する。

設計根拠：

- [AWS WAFログをAmazon Data Firehoseへ送信する](https://docs.aws.amazon.com/waf/latest/developerguide/logging-kinesis.html)
- [FirehoseからAmazon S3へのアクセス制御](https://docs.aws.amazon.com/firehose/latest/dev/controlling-access.html)
- [FirehoseのCloudWatch Logs監視](https://docs.aws.amazon.com/firehose/latest/dev/monitoring-with-cloudwatch-logs.html)

## 2. 調査・設計対象環境

| 環境 | AWSアカウント | 用途 | 本書での扱い |
|---|---:|---|---|
| 本番環境 | `182066453934` | 正式基盤 | 既存REGIONAL経路を継続利用し、新規構築は行わない |
| 開発環境 | `035611741483` | 正式基盤の開発環境 | REGIONAL WAFログ経路を新規構築する |
| MVP環境 | `049145893238` | MVP基盤 | 既存REGIONAL経路を継続利用し、実在するCloudFront用Web ACLのログ経路を新規構築する |

対象リージョンは次のとおりとする。

| 環境・Web ACL Scope | Firehose配置リージョン | 設計対象 |
|---|---|---|
| 本番・`REGIONAL` | `ap-northeast-1` | 既存利用 |
| 開発・`REGIONAL` | `ap-northeast-1` | 新規構築 |
| MVP・`REGIONAL` | `ap-northeast-1` | 既存利用 |
| MVP・`CLOUDFRONT` | `us-east-1` | 新規構築 |

CloudFront標準アクセスログは基本設計どおりS3へ直接配信し、本書のFirehose構築対象には含めない。

## 3. 環境別の実機調査結果

### 3.1 リソース存在状況及び流用判定

| 項目 | 本番環境 | 開発環境 | MVP環境 | 判定 |
|---|---|---|---|---|
| CloudFront Distribution | なし | なし | `E31NDUOLHXYDIB` | MVPのみ既存あり |
| CLOUDFRONT Web ACL | なし | なし | `datautl-prd-gyoumu014-webacl-001` | MVPのみ既存あり |
| CLOUDFRONT WAF Logging | 対象外 | 対象外 | なし | 実在するMVPのGlobal Web ACLだけを新規設定対象とする |
| `us-east-1` Firehose | 対象外 | 対象外 | なし | MVP CloudFront WAFログ用だけを新規構築する |
| REGIONAL Web ACL | `datautl-prd-gdp-webacl-001` | なし | `datautl-prd-gyoumu014-webacl-001`、`002` | 開発は新規構築。MVPの `002` は利用先確認が必要 |
| REGIONAL WAF Logging | `001` に設定済み | なし | `001` に設定済み、`002` は未設定 | 本番・MVP `001` は継続利用。MVP `002` は対象判定後に設定する |
| `ap-northeast-1` Firehose | 1件、稼働中 | なし | 1件、稼働中 | 本番・MVPは流用可、開発は新規構築 |
| WAFログ用S3 | あり | なし | あり | 本番・MVPは流用。開発はS3詳細設計に基づき新規構築 |

### 3.2 REGIONAL Web ACL向けFirehose設定比較

| 項目 | 本番環境（既存） | 開発環境（新規設計値） | MVP環境（既存） | 差分・判定 |
|---|---|---|---|---|
| Delivery Stream名 | `aws-waf-logs-prd-gdp-data-firehose-001` | `aws-waf-logs-dev-gdp-data-firehose-001` | `aws-waf-logs-datautl-prd-gyoumu014-kinesisfirehose-001` | 環境別命名 |
| リージョン | `ap-northeast-1` | `ap-northeast-1` | `ap-northeast-1` | なし |
| ステータス | `ACTIVE` | 構築後 `ACTIVE` | `ACTIVE` | 既存は正常 |
| 入力方式 | `DirectPut` | `DirectPut` | `DirectPut` | なし |
| Delivery Stream暗号化 | 有効（カスタマーマネージドKMSキー） | 有効（`AWS_OWNED_CMK`） | 無効 | 既存経路は変更せず、新規StreamはAWS所有キーを使用する |
| 配信先S3 | `datautl-prd-gdp-apne1-s3-bucket-waflog` | `datautl-dev-gdp-apne1-s3-bucket-waflog` | `datautl-prd-gyoumu014-apne1-s3-bucket-waflog` | 環境別バケット |
| S3 Prefix | 空文字 | 空文字 | 空文字 | 既存方式に統一 |
| Error Output Prefix | 空文字 | 空文字 | 空文字 | 既存方式に統一 |
| Buffer Size | `5 MiB` | `5 MiB` | `5 MiB` | なし |
| Buffer Interval | `300秒` | `300秒` | `300秒` | なし |
| 圧縮形式 | `UNCOMPRESSED` | `UNCOMPRESSED` | `UNCOMPRESSED` | 既存ログ形式を継続 |
| S3宛先暗号化 | Firehose側の明示指定なし。S3既定暗号化でSSE-KMS | KMSキーを明示指定しSSE-KMS | KMSキーを明示指定しSSE-KMS | 新規構築は明示指定する |
| レコード変換 | 無効 | 無効 | 無効 | なし |
| データ形式変換 | 無効 | 無効 | 無効 | なし |
| S3 Backup | 無効 | 無効 | 無効 | なし |
| CloudWatchエラーログ | 有効 | 有効 | 無効 | 新規構築は有効。MVP既存経路は変更しない |
| WAF Logging Filter | なし | なし | なし | 全WAFログを対象とする |
| Redacted Fields | なし | なし | なし | 基本設計に指定がないため設定しない |

### 3.3 既存REGIONAL経路の関連付け

| 環境 | Web ACL ARN | Delivery Stream ARN | 状態 |
|---|---|---|---|
| 本番 | `arn:aws:wafv2:ap-northeast-1:182066453934:regional/webacl/datautl-prd-gdp-webacl-001/1a66f1eb-fc18-47d7-a587-e6239b2d89fc` | `arn:aws:firehose:ap-northeast-1:182066453934:deliverystream/aws-waf-logs-prd-gdp-data-firehose-001` | 設定済み、継続利用 |
| MVP | `arn:aws:wafv2:ap-northeast-1:049145893238:regional/webacl/datautl-prd-gyoumu014-webacl-001/2eb53505-89ea-4905-93f3-d4bebae6361e` | `arn:aws:firehose:ap-northeast-1:049145893238:deliverystream/aws-waf-logs-datautl-prd-gyoumu014-kinesisfirehose-001` | 設定済み、継続利用 |
| MVP | `arn:aws:wafv2:ap-northeast-1:049145893238:regional/webacl/datautl-prd-gyoumu014-webacl-002/9190d831-1058-476d-82dd-dfa6bcbad077` | 未設定 | 関連付け先リソースと本基盤での利用有無を確認する |

### 3.4 IAM及び暗号化に関する調査結果

| 環境 | Firehose IAM Role | 調査結果 | 判定 |
|---|---|---|---|
| 本番 | `KinesisFirehoseServiceRole-aws-waf--ap-northeast-1-1770084372692` | S3及びCloudWatch Logs権限は設定済み。既存マネージドポリシー内に `%FIREHOSE_POLICY_TEMPLATE_PLACEHOLDER%` が残存し、実KMSキーARNの明示許可が確認できない | 既存設定を新規環境へコピーしない。実配信及びKMS Key Policyを確認し、権限不足時のみ是正する |
| 開発 | なし | Firehose用Role未作成 | 最小権限Roleを新規作成する |
| MVP | `datautl-prd-gyoumu014-iam-role-firehose-001` | 配信先S3及び実KMSキーに限定したインラインポリシーを設定済み | 既存REGIONAL経路で継続利用する |

## 4. 手動構築パラメータ及びIaC実装値

本章は、AWSマネジメントコンソールまたはAWS CLIによる手動構築を基準として、構築担当者が画面上で直接入力する値を示す。IaCは必須とせず、使用する場合は各表の「IaC実装時の値」に記載したCloudFormation／APIプロパティへ同一の設計値を設定する。

### 4.1 構築前に確定する値

| 値 | 手動構築時の取得方法・設定値 | IaC実装時の値 |
|---|---|---|
| 開発REGIONAL Web ACL ARN | 開発環境のREGIONAL Web ACL構築後に実ARNを取得する。WAF Logging設定時に当該ARNのWeb ACLを選択する | Parameter名 `DevRegionalWebAclArn`。WAF StackのOutputまたはParameterで受け渡す |
| 開発WAFログ用KMS Key ARN | S3/KMS詳細設計に基づいて作成したKMS Keyの実ARNを取得する | Parameter名 `DevWaflogKmsKeyArn`。S3/KMS StackのOutputまたはParameterで受け渡す |
| MVP Global Web ACL ARN | `arn:aws:wafv2:us-east-1:049145893238:global/webacl/datautl-prd-gyoumu014-webacl-001/723ac685-a821-4c06-bb0e-09e29eacbd8c` | 固定値または既存リソース参照値として設定する |
| MVP WAFログ用KMS Key ARN | `arn:aws:kms:ap-northeast-1:049145893238:key/4dadadae-ad29-4a8c-8e06-6416b1ac9b10` | 固定値またはParameterで設定する |

手動構築時に `Ref`、Stack Output名または論理IDを入力しない。ARNが未確定の項目は、先行リソースの構築完了後に実ARNへ置き換える。

### 4.2 新規構築リソース一覧

| 環境 | リージョン | AWSリソース | リソース名 |
|---|---|---|---|
| 開発 | Global | AWS WAF Service-linked Role | `AWSServiceRoleForWAFV2Logging`（未作成時のみAWS WAFが作成） |
| 開発 | Global | IAM Role | `datautl-dev-gdp-iam-role-firehose-001` |
| 開発 | Global | IAM Inline Policy | `datautl-dev-gdp-iam-policy-firehose-001` |
| 開発 | `ap-northeast-1` | CloudWatch Logs Log Group | `/aws/kinesisfirehose/aws-waf-logs-dev-gdp-data-firehose-001` |
| 開発 | `ap-northeast-1` | CloudWatch Logs Log Stream | `DestinationDelivery` |
| 開発 | `ap-northeast-1` | Firehose Delivery Stream | `aws-waf-logs-dev-gdp-data-firehose-001` |
| 開発 | `ap-northeast-1` | WAF Logging Configuration | `DevRegionalWebAclArn` に設定 |
| MVP | Global | AWS WAF Service-linked Role | `AWSServiceRoleForWAFV2Logging`（既存確認、未作成時のみAWS WAFが作成） |
| MVP | Global | IAM Role | `datautl-prd-gyoumu014-iam-role-firehose-cloudfront-001` |
| MVP | Global | IAM Inline Policy | `datautl-prd-gyoumu014-iam-policy-firehose-cloudfront-001` |
| MVP | `us-east-1` | CloudWatch Logs Log Group | `/aws/kinesisfirehose/aws-waf-logs-datautl-prd-gyoumu014-cf-kinesisfirehose-001` |
| MVP | `us-east-1` | CloudWatch Logs Log Stream | `DestinationDelivery` |
| MVP | `us-east-1` | Firehose Delivery Stream | `aws-waf-logs-datautl-prd-gyoumu014-cf-kinesisfirehose-001` |
| MVP | `us-east-1` | WAF Logging Configuration | 既存Global Web ACLに設定 |

本番環境には新規構築リソースを追加しない。開発CloudFront用及び本番CloudFront用のFirehose、IAM Role、CloudWatch Logs、WAF Logging Configurationは構築対象外とする。

### 4.3 開発環境 REGIONAL WAF用Firehose（手動構築）

| 設定画面 | 入力項目 | 手動構築時の設定値 | IaC実装時のプロパティ |
|---|---|---|---|
| AWSコンソール | リージョン | `ap-northeast-1` | Stackのデプロイ先リージョン |
| Firehose作成 | Source | `Direct PUT` | `DeliveryStreamType: DirectPut` |
| Firehose作成 | Destination | `Amazon S3` | `ExtendedS3DestinationConfiguration` |
| Firehose作成 | Delivery stream name | `aws-waf-logs-dev-gdp-data-firehose-001` | `DeliveryStreamName` |
| Transform and convert records | Transform source records with AWS Lambda | 無効 | `ProcessingConfiguration.Enabled: false` |
| Transform and convert records | Convert record format | 無効 | `DataFormatConversionConfiguration.Enabled: false` |
| Destination settings | S3 bucket | `datautl-dev-gdp-apne1-s3-bucket-waflog` | `BucketARN: arn:aws:s3:::datautl-dev-gdp-apne1-s3-bucket-waflog` |
| Destination settings | New line delimiter | 無効 | 設定しない |
| Destination settings | S3 bucket prefix | 空欄 | `Prefix: ""` |
| Destination settings | S3 bucket error output prefix | 空欄 | `ErrorOutputPrefix: ""` |
| Buffer hints | Buffer size | `5 MiB` | `BufferingHints.SizeInMBs: 5` |
| Buffer hints | Buffer interval | `300 seconds` | `BufferingHints.IntervalInSeconds: 300` |
| Advanced settings | S3 compression | `Uncompressed` | `CompressionFormat: UNCOMPRESSED` |
| Advanced settings | S3 file extension | 空欄 | `FileExtension: ""` |
| Advanced settings | Dynamic partitioning | 無効 | `DynamicPartitioningConfiguration.Enabled: false` |
| Advanced settings | Multi record deaggregation | 無効 | 設定しない |
| Advanced settings | S3 backup | 無効 | `S3BackupMode: Disabled` |
| Advanced settings | S3 retry duration | `300 seconds` | `RetryOptions.DurationInSeconds: 300` |
| Advanced settings | Custom time zone | `UTC` | `CustomTimeZone: UTC` |
| Advanced settings | S3 encryption | Customer managed keyを選択し、開発WAFログ用KMS Keyの実ARNを指定 | `EncryptionConfiguration.KMSEncryptionConfig.AWSKMSKeyARN: Ref DevWaflogKmsKeyArn` |
| Advanced settings | CloudWatch error logging | 有効 | `CloudWatchLoggingOptions.Enabled: true` |
| Advanced settings | Log group | `/aws/kinesisfirehose/aws-waf-logs-dev-gdp-data-firehose-001` | `CloudWatchLoggingOptions.LogGroupName` |
| Advanced settings | Log stream | `DestinationDelivery` | `CloudWatchLoggingOptions.LogStreamName` |
| Service access | IAM role | `datautl-dev-gdp-iam-role-firehose-001` を選択 | `RoleARN: arn:aws:iam::035611741483:role/datautl-dev-gdp-iam-role-firehose-001` |
| Firehose server-side encryption | Encryption for source records | 有効、AWS owned keyを選択 | `DeliveryStreamEncryptionConfigurationInput.KeyType: AWS_OWNED_CMK` |

### 4.4 MVP環境 CloudFront WAF用Firehose（手動構築）

| 設定画面 | 入力項目 | 手動構築時の設定値 | IaC実装時のプロパティ |
|---|---|---|---|
| AWSコンソール | リージョン | `us-east-1` | Stackのデプロイ先リージョン |
| Firehose作成 | Source | `Direct PUT` | `DeliveryStreamType: DirectPut` |
| Firehose作成 | Destination | `Amazon S3` | `ExtendedS3DestinationConfiguration` |
| Firehose作成 | Delivery stream name | `aws-waf-logs-datautl-prd-gyoumu014-cf-kinesisfirehose-001` | `DeliveryStreamName` |
| Transform and convert records | Transform source records with AWS Lambda | 無効 | `ProcessingConfiguration.Enabled: false` |
| Transform and convert records | Convert record format | 無効 | `DataFormatConversionConfiguration.Enabled: false` |
| Destination settings | S3 bucket | `datautl-prd-gyoumu014-apne1-s3-bucket-waflog` | `BucketARN: arn:aws:s3:::datautl-prd-gyoumu014-apne1-s3-bucket-waflog` |
| Destination settings | New line delimiter | 無効 | 設定しない |
| Destination settings | S3 bucket prefix | 空欄 | `Prefix: ""` |
| Destination settings | S3 bucket error output prefix | 空欄 | `ErrorOutputPrefix: ""` |
| Buffer hints | Buffer size | `5 MiB` | `BufferingHints.SizeInMBs: 5` |
| Buffer hints | Buffer interval | `300 seconds` | `BufferingHints.IntervalInSeconds: 300` |
| Advanced settings | S3 compression | `Uncompressed` | `CompressionFormat: UNCOMPRESSED` |
| Advanced settings | S3 file extension | 空欄 | `FileExtension: ""` |
| Advanced settings | Dynamic partitioning | 無効 | `DynamicPartitioningConfiguration.Enabled: false` |
| Advanced settings | Multi record deaggregation | 無効 | 設定しない |
| Advanced settings | S3 backup | 無効 | `S3BackupMode: Disabled` |
| Advanced settings | S3 retry duration | `300 seconds` | `RetryOptions.DurationInSeconds: 300` |
| Advanced settings | Custom time zone | `UTC` | `CustomTimeZone: UTC` |
| Advanced settings | S3 encryption | Customer managed keyを選択し、`arn:aws:kms:ap-northeast-1:049145893238:key/4dadadae-ad29-4a8c-8e06-6416b1ac9b10` を指定 | `EncryptionConfiguration.KMSEncryptionConfig.AWSKMSKeyARN` |
| Advanced settings | CloudWatch error logging | 有効 | `CloudWatchLoggingOptions.Enabled: true` |
| Advanced settings | Log group | `/aws/kinesisfirehose/aws-waf-logs-datautl-prd-gyoumu014-cf-kinesisfirehose-001` | `CloudWatchLoggingOptions.LogGroupName` |
| Advanced settings | Log stream | `DestinationDelivery` | `CloudWatchLoggingOptions.LogStreamName` |
| Service access | IAM role | `datautl-prd-gyoumu014-iam-role-firehose-cloudfront-001` を選択 | `RoleARN: arn:aws:iam::049145893238:role/datautl-prd-gyoumu014-iam-role-firehose-cloudfront-001` |
| Firehose server-side encryption | Encryption for source records | 有効、AWS owned keyを選択 | `DeliveryStreamEncryptionConfigurationInput.KeyType: AWS_OWNED_CMK` |

MVPのDelivery Stream名はFirehoseの64文字上限を超えないようCloudFrontを `cf` と略記し、57文字とする。

> **リージョンの考え方：** CloudFront用Web ACLのWAFログ受信先であるFirehoseと、その配送エラーログを記録するCloudWatch Logsは `us-east-1` に配置する。一方、最終保存先は既存の `ap-northeast-1` WAFログ用S3バケットを継続利用する。S3オブジェクト暗号化用KMS Keyは配信先S3バケットと同一リージョンである必要があるため、既存の `ap-northeast-1` KMS Keyを指定する。

> **手動構築時の注意：** `us-east-1` のFirehose作成画面で `ap-northeast-1` の既存S3バケットを選択できない場合は、AWS CLIまたはAPIで `BucketARN` を直接指定して作成する。Firehose自体はCloudFront用Web ACLに合わせて `us-east-1` から変更しない。

### 4.5 IAM Role及びInline Policy（手動構築）

#### 4.5.1 IAM Role一覧

| 環境・用途 | 手動構築時のRole name | Path | Maximum session duration | Permissions policy | IaC実装時のリソース |
|---|---|---|---:|---|---|
| 開発REGIONAL | `datautl-dev-gdp-iam-role-firehose-001` | `/` | `3600 seconds` | Inline Policy `datautl-dev-gdp-iam-policy-firehose-001`。Managed Policyは付与しない | `AWS::IAM::Role`、`RoleName`、`Path`、`MaxSessionDuration`、`Policies` |
| MVP CloudFront | `datautl-prd-gyoumu014-iam-role-firehose-cloudfront-001` | `/` | `3600 seconds` | Inline Policy `datautl-prd-gyoumu014-iam-policy-firehose-cloudfront-001`。Managed Policyは付与しない | 同上 |

全Roleの信頼ポリシーは次の固定値とする。

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "firehose.amazonaws.com" },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

#### 4.5.2 Inline PolicyのResource値

| PolicyName | 手動構築時のS3 Bucket ARN | S3 Object ARN | S3暗号化用KMS Key ARN | CloudWatch Logs ARN | IaC実装時の値 |
|---|---|---|---|---|---|
| `datautl-dev-gdp-iam-policy-firehose-001` | `arn:aws:s3:::datautl-dev-gdp-apne1-s3-bucket-waflog` | `arn:aws:s3:::datautl-dev-gdp-apne1-s3-bucket-waflog/*` | 開発WAFログ用KMS Keyの実ARN | `arn:aws:logs:ap-northeast-1:035611741483:log-group:/aws/kinesisfirehose/aws-waf-logs-dev-gdp-data-firehose-001:log-stream:DestinationDelivery` | KMS ARNのみ `Ref DevWaflogKmsKeyArn`、その他は固定値 |
| `datautl-prd-gyoumu014-iam-policy-firehose-cloudfront-001` | `arn:aws:s3:::datautl-prd-gyoumu014-apne1-s3-bucket-waflog` | `arn:aws:s3:::datautl-prd-gyoumu014-apne1-s3-bucket-waflog/*` | `arn:aws:kms:ap-northeast-1:049145893238:key/4dadadae-ad29-4a8c-8e06-6416b1ac9b10` | `arn:aws:logs:us-east-1:049145893238:log-group:/aws/kinesisfirehose/aws-waf-logs-datautl-prd-gyoumu014-cf-kinesisfirehose-001:log-stream:DestinationDelivery` | 固定値またはParameter参照 |

| Statement | Effect | Action | Condition |
|---|---|---|---|
| S3 Bucket | `Allow` | `s3:GetBucketLocation`、`s3:ListBucket`、`s3:ListBucketMultipartUploads` | なし |
| S3 Object | `Allow` | `s3:AbortMultipartUpload`、`s3:GetObject`、`s3:PutObject` | なし |
| S3 KMS | `Allow` | `kms:GenerateDataKey`、`kms:Decrypt` | `kms:ViaService = s3.ap-northeast-1.amazonaws.com`、Encryption Contextは対象Bucket ARN及び `/*` |
| CloudWatch Logs | `Allow` | `logs:PutLogEvents` | なし |

Glue、Kafka、Lambda、Kinesis Data Streamsへの権限は付与せず、Managed Policyもアタッチしない。

KMS Key Policyがアカウント内IAMポリシーへの権限委譲を許可していない場合は、各Firehose Role ARNに対する `kms:GenerateDataKey` 及び `kms:Decrypt` の許可をKey Policyへ追加する。既に委譲されている場合はKey Policyを変更しない。

### 4.6 暗号化設計

| 暗号化対象 | 開発REGIONALの手動設定 | MVP CloudFrontの手動設定 | IaC実装時の値 |
|---|---|---|---|
| Firehose内部バッファ | 有効、AWS owned key | 有効、AWS owned key | `KeyType: AWS_OWNED_CMK`。`KeyARN`は設定しない |
| S3保存オブジェクト | 開発WAFログ用KMS Keyの実ARN | `arn:aws:kms:ap-northeast-1:049145893238:key/4dadadae-ad29-4a8c-8e06-6416b1ac9b10` | 開発は `Ref DevWaflogKmsKeyArn`、MVPは固定ARNまたはParameter |

Firehose内部バッファ用のカスタマーマネージドKMS Key及びAliasは作成しない。S3保存時のSSE-KMSは継続する。

### 4.7 CloudWatch Logs設定（手動構築）

| 環境・用途 | 手動構築リージョン | Log Group name | Log Stream name | Retention setting | KMS Key | IaC実装時のリソース・値 |
|---|---|---|---|---:|---|---|
| 開発REGIONAL | `ap-northeast-1` | `/aws/kinesisfirehose/aws-waf-logs-dev-gdp-data-firehose-001` | `DestinationDelivery` | `90 days` | 設定しない | `AWS::Logs::LogGroup`、`RetentionInDays: 90`、`AWS::Logs::LogStream` |
| MVP CloudFront | `us-east-1` | `/aws/kinesisfirehose/aws-waf-logs-datautl-prd-gyoumu014-cf-kinesisfirehose-001` | `DestinationDelivery` | `90 days` | 設定しない | 同上。Stackのデプロイ先は `us-east-1` |

CloudWatch LogsはFirehose配送エラーの調査用とする。WAFアクセスログ本体はS3で450日保持する。

### 4.8 WAF Logging Configuration（手動構築）

| 環境・Scope | 手動操作リージョン | 手動構築時に選択するWeb ACL | Logging destination | Log filter | Redacted fields | IaC実装時の値 |
|---|---|---|---|---|---|---|
| 本番REGIONAL | `ap-northeast-1` | `datautl-prd-gdp-webacl-001` | `aws-waf-logs-prd-gdp-data-firehose-001` | 設定なし | 設定なし | 既存、変更なし |
| 開発REGIONAL | `ap-northeast-1` | 構築済み開発REGIONAL Web ACL | `aws-waf-logs-dev-gdp-data-firehose-001` | 設定なし | 設定なし | `AWS::WAFv2::LoggingConfiguration`。`ResourceArn: Ref DevRegionalWebAclArn`、`LogDestinationConfigs`にFirehose ARN |
| MVP REGIONAL `001` | `ap-northeast-1` | `datautl-prd-gyoumu014-webacl-001` | `aws-waf-logs-datautl-prd-gyoumu014-kinesisfirehose-001` | 設定なし | 設定なし | 既存、変更なし |
| MVP CLOUDFRONT | `us-east-1` | `datautl-prd-gyoumu014-webacl-001`（CloudFront） | `aws-waf-logs-datautl-prd-gyoumu014-cf-kinesisfirehose-001` | 設定なし | 設定なし | `AWS::WAFv2::LoggingConfiguration`。Global Web ACL ARN及びFirehose ARNを設定 |

MVP REGIONAL Web ACL `002` は関連付け先がAIエージェント基盤であることを確認できるまで構築対象外とする。対象と判明した場合も既存REGIONAL Delivery Streamへ関連付け、2本目は作成しない。

### 4.9 新規リソースのタグ設定（手動構築）

| AWSリソース | `Name` | `System` | `Env` | `Company` | `Role` | IaC実装時の値 |
|---|---|---|---|---|---|---|
| 開発REGIONAL Firehose | `aws-waf-logs-dev-gdp-data-firehose-001` | `datautl` | `dev-gdp` | `share` | `management` | `Tags`へ同一のKey/Valueを設定 |
| 開発REGIONAL IAM Role | `datautl-dev-gdp-iam-role-firehose-001` | `datautl` | `dev-gdp` | `share` | `management` | 同上 |
| 開発REGIONAL Log Group | `/aws/kinesisfirehose/aws-waf-logs-dev-gdp-data-firehose-001` | `datautl` | `dev-gdp` | `share` | `management` | 同上 |
| MVP CloudFront Firehose | `aws-waf-logs-datautl-prd-gyoumu014-cf-kinesisfirehose-001` | `datautl` | `prd-gyoumu014` | `share` | `management` | 同上 |
| MVP CloudFront IAM Role | `datautl-prd-gyoumu014-iam-role-firehose-cloudfront-001` | `datautl` | `prd-gyoumu014` | `share` | `management` | 同上 |
| MVP CloudFront Log Group | `/aws/kinesisfirehose/aws-waf-logs-datautl-prd-gyoumu014-cf-kinesisfirehose-001` | `datautl` | `prd-gyoumu014` | `share` | `management` | 同上 |

### 4.10 既存リソースの継続利用値

| 環境 | リソース | 設定値 | 変更 |
|---|---|---|---|
| 本番 | REGIONAL Firehose | `aws-waf-logs-prd-gdp-data-firehose-001`、`ap-northeast-1`、DirectPut、5 MiB、300秒、UNCOMPRESSED | なし |
| 本番 | REGIONAL IAM Role | `KinesisFirehoseServiceRole-aws-waf--ap-northeast-1-1770084372692` | なし。実配信エラー発生時のみKMS権限を是正 |
| 本番 | WAFログ用S3 | `datautl-prd-gdp-apne1-s3-bucket-waflog`、KMS Key `c31050f8-c23a-4009-a34a-0f6cf669d12d`、保持450日 | なし |
| MVP | REGIONAL Firehose | `aws-waf-logs-datautl-prd-gyoumu014-kinesisfirehose-001`、`ap-northeast-1`、DirectPut、5 MiB、300秒、UNCOMPRESSED | なし |
| MVP | REGIONAL IAM Role | `datautl-prd-gyoumu014-iam-role-firehose-001` | なし |
| MVP | WAFログ用S3 | `datautl-prd-gyoumu014-apne1-s3-bucket-waflog`、KMS Key `4dadadae-ad29-4a8c-8e06-6416b1ac9b10`、保持450日 | なし |

## 5. 手動構築順序及びIaC依存関係

### 5.1 本番環境

新規構築は行わない。REGIONAL Web ACL、Firehose、IAM Role及びWAFログ用S3の既存経路を継続利用する。

### 5.2 開発環境

1. S3/KMS詳細設計に基づき、`datautl-dev-gdp-apne1-s3-bucket-waflog` とS3暗号化用KMS Keyを手動構築し、KMS Keyの実ARNを記録する。
2. `ap-northeast-1` に4.7記載のCloudWatch Log Group及びLog Streamを作成する。
3. IAM Role `datautl-dev-gdp-iam-role-firehose-001` を作成し、信頼ポリシー及びInline Policyを設定する。
4. KMS Key Policyが新規Firehose Roleの利用を許可していることを確認し、必要な場合のみRole ARNを追加する。
5. 4.3のパラメータに従い、`ap-northeast-1` にDelivery Stream `aws-waf-logs-dev-gdp-data-firehose-001` を作成する。
6. 開発REGIONAL Web ACLを作成または特定し、実ARNを確認する。
7. 当該Web ACLのLoggingを有効化し、作成済みDelivery Streamを選択する。
8. WAFリクエストを発生させ、Firehose経由でS3へオブジェクトが作成されることを確認する。

IaCを使用する場合は、S3/KMS側から `DevWaflogKmsKeyArn`、WAF側から `DevRegionalWebAclArn` をParameterまたはStack Outputで受け渡す。依存順序はCloudWatch Logs及びIAM Role／Policy、Firehose、WAF Logging Configurationの順とし、CloudFormationが依存関係を解決できない場合のみ `DependsOn` を明示する。

### 5.3 MVP環境

1. `us-east-1` に4.7記載のCloudWatch Log Group及びLog Streamを作成する。
2. IAM Role `datautl-prd-gyoumu014-iam-role-firehose-cloudfront-001` を作成し、信頼ポリシー及びInline Policyを設定する。
3. 既存 `ap-northeast-1` KMS KeyのKey Policyが新規Firehose Roleの利用を許可していることを確認し、必要な場合のみRole ARNを追加する。
4. 4.4のパラメータに従い、`us-east-1` にDelivery Stream `aws-waf-logs-datautl-prd-gyoumu014-cf-kinesisfirehose-001` を作成する。
5. `us-east-1` の既存Global Web ACLでLoggingを有効化し、作成済みDelivery Streamを選択する。
6. CloudFront経由のリクエストを発生させ、Firehose経由で既存S3へオブジェクトが作成されることを確認する。
7. REGIONAL Web ACL `001` の既存経路は変更しない。
8. REGIONAL Web ACL `002` は関連付け先確認が完了するまで変更しない。

IaCを使用する場合も構築値は変更せず、`us-east-1` 用StackでCloudWatch Logs、IAM Role、Firehose及びGlobal WAF Logging Configurationを作成する。配信先S3及びKMS Keyは既存ARNをParameterとして渡すか固定値として設定する。

## 6. 実機確認方法

### 6.1 本番環境（既存REGIONAL経路）

```bash
aws sts get-caller-identity

aws firehose describe-delivery-stream \
  --delivery-stream-name aws-waf-logs-prd-gdp-data-firehose-001 \
  --region ap-northeast-1

aws wafv2 list-logging-configurations \
  --scope REGIONAL \
  --region ap-northeast-1

aws s3api get-bucket-encryption \
  --bucket datautl-prd-gdp-apne1-s3-bucket-waflog
```

### 6.2 開発環境（新規REGIONAL経路）

```bash
aws sts get-caller-identity

aws firehose describe-delivery-stream \
  --delivery-stream-name aws-waf-logs-dev-gdp-data-firehose-001 \
  --region ap-northeast-1

aws wafv2 list-logging-configurations \
  --scope REGIONAL \
  --region ap-northeast-1

aws iam get-role-policy \
  --role-name datautl-dev-gdp-iam-role-firehose-001 \
  --policy-name datautl-dev-gdp-iam-policy-firehose-001

aws logs describe-log-groups \
  --log-group-name-prefix /aws/kinesisfirehose/aws-waf-logs-dev-gdp-data-firehose-001 \
  --region ap-northeast-1

aws logs describe-log-streams \
  --log-group-name /aws/kinesisfirehose/aws-waf-logs-dev-gdp-data-firehose-001 \
  --log-stream-name-prefix DestinationDelivery \
  --region ap-northeast-1

aws s3api get-bucket-encryption \
  --bucket datautl-dev-gdp-apne1-s3-bucket-waflog

aws s3api list-objects-v2 \
  --bucket datautl-dev-gdp-apne1-s3-bucket-waflog \
  --max-items 10
```

### 6.3 MVP環境（既存REGIONAL＋新規CloudFront経路）

```bash
aws sts get-caller-identity

aws firehose describe-delivery-stream \
  --delivery-stream-name aws-waf-logs-datautl-prd-gyoumu014-kinesisfirehose-001 \
  --region ap-northeast-1

aws firehose describe-delivery-stream \
  --delivery-stream-name aws-waf-logs-datautl-prd-gyoumu014-cf-kinesisfirehose-001 \
  --region us-east-1

aws wafv2 list-logging-configurations \
  --scope REGIONAL \
  --region ap-northeast-1

aws wafv2 list-logging-configurations \
  --scope CLOUDFRONT \
  --region us-east-1

aws iam get-role-policy \
  --role-name datautl-prd-gyoumu014-iam-role-firehose-cloudfront-001 \
  --policy-name datautl-prd-gyoumu014-iam-policy-firehose-cloudfront-001

aws logs describe-log-groups \
  --log-group-name-prefix /aws/kinesisfirehose/aws-waf-logs-datautl-prd-gyoumu014-cf-kinesisfirehose-001 \
  --region us-east-1

aws logs describe-log-streams \
  --log-group-name /aws/kinesisfirehose/aws-waf-logs-datautl-prd-gyoumu014-cf-kinesisfirehose-001 \
  --log-stream-name-prefix DestinationDelivery \
  --region us-east-1

aws s3api get-bucket-encryption \
  --bucket datautl-prd-gyoumu014-apne1-s3-bucket-waflog

aws s3api list-objects-v2 \
  --bucket datautl-prd-gyoumu014-apne1-s3-bucket-waflog \
  --max-items 10

aws wafv2 list-resources-for-web-acl \
  --web-acl-arn arn:aws:wafv2:ap-northeast-1:049145893238:regional/webacl/datautl-prd-gyoumu014-webacl-002/9190d831-1058-476d-82dd-dfa6bcbad077 \
  --region ap-northeast-1
```

### 6.4 正常判定基準

| 確認項目 | 正常判定 |
|---|---|
| Delivery Stream状態 | `DeliveryStreamStatus = ACTIVE` |
| 入力方式 | `DeliveryStreamType = DirectPut` |
| 新規Delivery Stream暗号化 | `DeliveryStreamEncryptionConfiguration.Status = ENABLED`、`KeyType = AWS_OWNED_CMK` |
| 配信先 | 環境別WAFログ用S3バケットARNと一致すること |
| Buffer | `SizeInMBs = 5`、`IntervalInSeconds = 300` |
| 圧縮 | `CompressionFormat = UNCOMPRESSED` |
| WAF関連付け | `LogDestinationConfigs` に対象Delivery Stream ARNが設定されていること |
| Scope・リージョン | 開発REGIONALは `ap-northeast-1`、MVP CLOUDFRONTは `us-east-1` |
| S3到達 | テストリクエスト後にWAFログオブジェクトが作成されること |
| S3暗号化 | `ServerSideEncryption = aws:kms` |
| CloudWatch Logs保持期間 | 新規Log Groupの `retentionInDays = 90` |
| IAM Role | 対象S3、S3暗号化用KMS Key及び対象Log Stream以外への権限がないこと |

### 6.5 配信試験順序

1. 開発環境のREGIONAL Web ACLを通過するテストリクエストを発生させる。
2. MVP環境のCloudFront Distributionを通過するテストリクエストを発生させる。
3. Buffer Intervalの5分を考慮して各S3バケットへの到達を確認する。
4. S3オブジェクトがSSE-KMSで暗号化されていることを確認する。
5. 各CloudWatch Log Groupに配送エラーがないことを確認する。

## 7. 詳細設計結論

基本設計はCloudFront標準アクセスログとWAFログを別経路として定義しているが、CloudFront用Web ACLのWAFログを全環境でFirehoseへ配信することまでは規定していない。

実機調査では、本番・開発環境にCloudFront Distribution及びGlobal Web ACLは存在せず、MVP環境だけにCloudFront Distribution `E31NDUOLHXYDIB` とGlobal Web ACL `datautl-prd-gyoumu014-webacl-001` が存在する。このため、CloudFront Scopeの新規FirehoseはMVPだけを構築対象とする。本番・開発のCloudFront用Firehose及び関連リソースは構築対象外とする。

本番環境及びMVP環境のREGIONAL WAFログ経路は既存Firehoseを継続利用する。開発環境にはREGIONAL WAFログ経路が存在しないため、新規構築する。

新規Delivery Streamの内部バッファ暗号化には `AWS_OWNED_CMK` を使用し、Firehose専用のカスタマーマネージドKMS Key及びAliasは作成しない。S3へ保存するWAFログは、各環境のWAFログ用S3 KMS Keyを使用してSSE-KMS暗号化する。

MVP環境のREGIONAL Web ACL `002` は利用先を確認できるまで構築対象外とする。対象と判明した場合も既存REGIONAL Firehoseへ関連付け、Delivery Streamは追加しない。

新規構築するDelivery Streamは次の2本とする。

1. 開発REGIONAL：`aws-waf-logs-dev-gdp-data-firehose-001`
2. MVP CloudFront：`aws-waf-logs-datautl-prd-gyoumu014-cf-kinesisfirehose-001`

本書では、手動構築時にAWSマネジメントコンソールへ入力する値を正式な構築パラメータとする。IaCを使用する場合も設計値は変更せず、各表の「IaC実装時の値」に示したCloudFormation／APIプロパティへ同一の値を設定する。

**最終判定：本番・MVPの既存REGIONAL経路は継続利用し、開発REGIONAL経路とMVP CloudFront経路だけを新規構築する。本番・開発のCloudFront経路及びFirehose専用カスタマーマネージドKMS Keyは構築しない。**
