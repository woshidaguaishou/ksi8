# Amazon Data Firehose（AWS WAFログ配信）詳細設計

## 1. 基本設計からの引継ぎ

Amazon Data Firehose（以下、Firehose）の詳細設計は、「4.4 監査・ログ 基本設計書」及びリソース一覧・WBSに記載された以下の方針に基づく。

| 出典 | 基本設計・WBSの記載内容 | 詳細設計への反映 |
|---|---|---|
| 1.3 前提・制約（監査・アクセスログの取得） | AIエージェント基盤で必要となるアクセスログ及びセキュリティログを取得し、S3へ保管する | AWS WAFログはFirehoseを経由して環境別WAFログ用S3バケットへ配信する |
| 4.1 ログ管理の全体方針 | 既存のデータ利活用基盤のログ管理方式を基本とし、既存設定を利用可能な場合は継続利用する | 本番環境の既存REGIONAL経路は継続利用する。正式基盤のCloudFront経路は本番・開発とも新規設計する |
| 5.1 レイヤー別の取得ログ一覧 | WAFログを取得し、ログ保管用S3へ保存する | REGIONAL Web ACLとCLOUDFRONT Web ACLの用途を分け、実際に利用するScopeだけにFirehoseを構築する |
| 本番・開発リソース一覧 | WAF、Kinesis Data Firehose、ログ保管用S3を構築対象として整理する | 本番・開発のCLOUDFRONT Web ACL向けログ経路を構築対象とする。開発REGIONAL経路はTableau Serverがないため対象外とする |
| WBS「既存Delivery Stream・流用可否確認」 | 既存Firehoseの有無及び設定内容を確認する | `ap-northeast-1` と `us-east-1` の実機状態を確認し、現状と正式基盤の最終構成を分けて判定する |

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

本書の正式な設計・構築対象は本番環境及び開発環境とする。MVP環境は将来廃止予定のため本書の対象外とし、調査済みの設定値は別紙「Amazon Data Firehose（MVP環境）参考資料」に保管する。

| 環境 | AWSアカウント | 現状 | 正式基盤の設計方針 |
|---|---:|---|---|
| 本番環境 | `182066453934` | REGIONAL Web ACL及びFirehoseは存在する。CloudFront Distribution及びCLOUDFRONT Web ACLは未作成 | 既存REGIONAL経路を継続利用する。正式リリース時に作成されるCLOUDFRONT Web ACL向けFirehoseを新規構築する |
| 開発環境 | `035611741483` | REGIONAL／CLOUDFRONTのWeb ACL及びFirehoseは未作成 | 正式リリース前に作成されるCLOUDFRONT Web ACL向けFirehoseを新規構築する。Tableau Serverが存在しないためREGIONAL経路は構築しない |

本番・開発環境にCloudFront Distribution及びCLOUDFRONT ScopeのWeb ACLが現時点で存在しないのは、実機調査時点ではMVP環境だけがリリース済みであり、正式基盤の本番・開発環境が未構築であるためと判断する。したがって、現時点のリソース不在を理由にCLOUDFRONT WAFログ経路を設計対象外とはしない。

開発環境にREGIONAL Web ACL及びREGIONAL WAFログ経路が存在しないのは、REGIONAL Web ACLの主な保護対象であるTableau Serverが開発環境に存在しないためと判断する。本書では開発REGIONAL経路を構築対象外とし、将来Tableau Serverまたは他のREGIONAL保護対象を追加する場合に改めて構築要否を判定する。

| 環境・Web ACL Scope | Firehose配置リージョン | 設計判定 |
|---|---|---|
| 本番・`REGIONAL` | `ap-northeast-1` | 既存経路を継続利用 |
| 本番・`CLOUDFRONT` | `us-east-1` | 新規構築 |
| 開発・`REGIONAL` | `ap-northeast-1` | Tableau Serverがないため構築対象外 |
| 開発・`CLOUDFRONT` | `us-east-1` | 新規構築 |

CloudFront標準アクセスログは基本設計どおりS3へ直接配信し、本書のFirehose構築対象には含めない。

## 3. 環境別の実機調査結果

### 3.1 リソース存在状況及び設計判定

| 項目 | 本番環境 | 開発環境 | 判定 |
|---|---|---|---|
| CloudFront Distribution | なし | なし | 実機調査時点では正式基盤未リリースのため未作成。両環境とも将来構築される前提で設計する |
| CLOUDFRONT Web ACL | なし | なし | 現状不在でも両環境の正式構成に必要。Web ACL構築後にWAF Loggingを設定する |
| CLOUDFRONT WAF Logging | なし | なし | 両環境とも新規設定する |
| `us-east-1` Firehose | なし | なし | 両環境ともCloudFront WAFログ用に新規構築する |
| REGIONAL Web ACL | `datautl-prd-gdp-webacl-001` | なし | 本番は既存利用。開発はTableau Serverがないため不要 |
| REGIONAL WAF Logging | 設定済み | なし | 本番は継続利用。開発は構築しない |
| `ap-northeast-1` Firehose | 1件、稼働中 | なし | 本番は継続利用。開発はREGIONAL用途のStreamを作成しない |
| WAFログ用S3 | あり | なし | 本番は既存利用。開発はS3詳細設計に基づき新規構築し、CLOUDFRONT WAFログの保存先にも利用する |

### 3.2 REGIONAL Web ACL向け経路の判定

| 項目 | 本番環境 | 開発環境 | 差分・判定 |
|---|---|---|---|
| 保護対象 | 既存REGIONALリソース | Tableau Serverなし | 開発にはREGIONAL経路を構築しない |
| Web ACL | `datautl-prd-gdp-webacl-001` | なし | 本番のみ既存利用 |
| Delivery Stream | `aws-waf-logs-prd-gdp-data-firehose-001` | なし | 本番のみ既存利用 |
| WAF Logging | 設定済み | なし | 本番は変更なし。開発は設定不要 |
| 配信先S3 | `datautl-prd-gdp-apne1-s3-bucket-waflog` | 対象外 | 本番既存経路を継続利用 |

本番REGIONAL経路の既存関連付けは以下のとおりである。

| Web ACL ARN | Delivery Stream ARN | 状態 |
|---|---|---|
| `arn:aws:wafv2:ap-northeast-1:182066453934:regional/webacl/datautl-prd-gdp-webacl-001/1a66f1eb-fc18-47d7-a587-e6239b2d89fc` | `arn:aws:firehose:ap-northeast-1:182066453934:deliverystream/aws-waf-logs-prd-gdp-data-firehose-001` | 設定済み、継続利用 |

### 3.3 CLOUDFRONT Web ACL向け新規設計値

| 項目 | 本番環境 | 開発環境 | 差分・判定 |
|---|---|---|---|
| Delivery Stream名 | `aws-waf-logs-prd-gdp-cf-data-firehose-001` | `aws-waf-logs-dev-gdp-cf-data-firehose-001` | 環境識別子のみ差分 |
| リージョン | `us-east-1` | `us-east-1` | CloudFront用WAFのAWS仕様に合わせる |
| 入力方式 | `DirectPut` | `DirectPut` | なし |
| Delivery Stream暗号化 | `AWS_OWNED_CMK` | `AWS_OWNED_CMK` | Firehose内部バッファ用の専用KMS Keyは作成しない |
| 配信先S3 | `datautl-prd-gdp-apne1-s3-bucket-waflog` | `datautl-dev-gdp-apne1-s3-bucket-waflog` | 環境別バケット |
| S3 Prefix | 空文字 | 空文字 | 既存REGIONAL方式に統一 |
| Error Output Prefix | 空文字 | 空文字 | 既存REGIONAL方式に統一 |
| Buffer Size | `5 MiB` | `5 MiB` | なし |
| Buffer Interval | `300秒` | `300秒` | なし |
| 圧縮形式 | `UNCOMPRESSED` | `UNCOMPRESSED` | 既存ログ形式を継続 |
| S3宛先暗号化 | 既存本番WAFログ用KMS Keyを指定 | 開発WAFログ用KMS Keyを指定 | 配信先S3と同じ `ap-northeast-1` のKMS Keyを使用 |
| レコード変換 | 無効 | 無効 | なし |
| データ形式変換 | 無効 | 無効 | なし |
| Dynamic Partitioning | 無効 | 無効 | なし |
| S3 Backup | 無効 | 無効 | なし |
| CloudWatchエラーログ | 有効 | 有効 | なし |
| WAF Logging Filter | なし | なし | 全WAFログを対象とする |
| Redacted Fields | なし | なし | 基本設計に指定がないため設定しない |

### 3.4 IAM及び暗号化に関する調査・設計判定

| 環境 | 既存Firehose IAM Role | 判定 |
|---|---|---|
| 本番 | REGIONAL用 `KinesisFirehoseServiceRole-aws-waf--ap-northeast-1-1770084372692` | 既存REGIONAL経路専用として継続利用する。新規CLOUDFRONT経路には流用せず、最小権限Roleを新規作成する |
| 開発 | なし | CLOUDFRONT経路用の最小権限Roleを新規作成する |

## 4. 手動構築パラメータ及びIaC実装値

本章は、AWSマネジメントコンソールまたはAWS CLIによる手動構築を基準として、構築担当者が直接入力する値を示す。IaCは必須とせず、使用する場合は各表の「IaC実装時の値」に記載したCloudFormation／APIプロパティへ同一の設計値を設定する。

### 4.1 構築前に確定する値

| 値 | 本番環境 | 開発環境 | IaC実装時の値 |
|---|---|---|---|
| CLOUDFRONT Web ACL ARN | Web ACL構築後に実ARNを取得 | Web ACL構築後に実ARNを取得 | `PrdCloudFrontWebAclArn`／`DevCloudFrontWebAclArn` をParameterまたはStack Outputで受け渡す |
| WAFログ用KMS Key ARN | `arn:aws:kms:ap-northeast-1:182066453934:key/c31050f8-c23a-4009-a34a-0f6cf669d12d` | S3/KMS詳細設計に基づいて作成したKMS Keyの実ARN | `PrdWaflogKmsKeyArn`／`DevWaflogKmsKeyArn` を設定する |

手動構築時に `Ref`、Stack Output名または論理IDを入力しない。ARNが未確定の項目は、先行リソースの構築完了後に実ARNへ置き換える。

### 4.2 新規構築リソース一覧

| 環境 | リージョン | AWSリソース | リソース名 |
|---|---|---|---|
| 本番 | Global | AWS WAF Service-linked Role | `AWSServiceRoleForWAFV2Logging`（未作成時のみAWS WAFが作成） |
| 本番 | Global | IAM Role | `datautl-prd-gdp-iam-role-firehose-cloudfront-001` |
| 本番 | Global | IAM Inline Policy | `datautl-prd-gdp-iam-policy-firehose-cloudfront-001` |
| 本番 | `us-east-1` | CloudWatch Logs Log Group | `/aws/kinesisfirehose/aws-waf-logs-prd-gdp-cf-data-firehose-001` |
| 本番 | `us-east-1` | CloudWatch Logs Log Stream | `DestinationDelivery` |
| 本番 | `us-east-1` | Firehose Delivery Stream | `aws-waf-logs-prd-gdp-cf-data-firehose-001` |
| 本番 | `us-east-1` | WAF Logging Configuration | 本番CLOUDFRONT Web ACLに設定 |
| 開発 | Global | AWS WAF Service-linked Role | `AWSServiceRoleForWAFV2Logging`（未作成時のみAWS WAFが作成） |
| 開発 | Global | IAM Role | `datautl-dev-gdp-iam-role-firehose-cloudfront-001` |
| 開発 | Global | IAM Inline Policy | `datautl-dev-gdp-iam-policy-firehose-cloudfront-001` |
| 開発 | `us-east-1` | CloudWatch Logs Log Group | `/aws/kinesisfirehose/aws-waf-logs-dev-gdp-cf-data-firehose-001` |
| 開発 | `us-east-1` | CloudWatch Logs Log Stream | `DestinationDelivery` |
| 開発 | `us-east-1` | Firehose Delivery Stream | `aws-waf-logs-dev-gdp-cf-data-firehose-001` |
| 開発 | `us-east-1` | WAF Logging Configuration | 開発CLOUDFRONT Web ACLに設定 |

開発REGIONAL用Firehose、IAM Role、CloudWatch Logs及びWAF Logging Configurationは構築しない。

### 4.3 本番環境 CLOUDFRONT WAF用Firehose（手動構築）

| 設定画面 | 入力項目 | 手動構築時の設定値 | IaC実装時のプロパティ |
|---|---|---|---|
| AWSコンソール | リージョン | `us-east-1` | Stackのデプロイ先リージョン |
| Firehose作成 | Source | `Direct PUT` | `DeliveryStreamType: DirectPut` |
| Firehose作成 | Destination | `Amazon S3` | `ExtendedS3DestinationConfiguration` |
| Firehose作成 | Delivery stream name | `aws-waf-logs-prd-gdp-cf-data-firehose-001` | `DeliveryStreamName` |
| Transform and convert records | Transform source records with AWS Lambda | 無効 | `ProcessingConfiguration.Enabled: false` |
| Transform and convert records | Convert record format | 無効 | `DataFormatConversionConfiguration.Enabled: false` |
| Destination settings | S3 bucket | `datautl-prd-gdp-apne1-s3-bucket-waflog` | `BucketARN: arn:aws:s3:::datautl-prd-gdp-apne1-s3-bucket-waflog` |
| Destination settings | New line delimiter | 無効 | 設定しない |
| Destination settings | S3 bucket prefix | 空欄 | `Prefix: ""` |
| Destination settings | S3 bucket error output prefix | 空欄 | `ErrorOutputPrefix: ""` |
| Buffer hints | Buffer size | `5 MiB` | `BufferingHints.SizeInMBs: 5` |
| Buffer hints | Buffer interval | `300 seconds` | `BufferingHints.IntervalInSeconds: 300` |
| Advanced settings | S3 compression | `Uncompressed` | `CompressionFormat: UNCOMPRESSED` |
| Advanced settings | S3 file extension | 空欄 | `FileExtension: ""` |
| Advanced settings | Dynamic partitioning | 無効 | `DynamicPartitioningConfiguration.Enabled: false` |
| Advanced settings | S3 backup | 無効 | `S3BackupMode: Disabled` |
| Advanced settings | S3 retry duration | `300 seconds` | `RetryOptions.DurationInSeconds: 300` |
| Advanced settings | Custom time zone | `UTC` | `CustomTimeZone: UTC` |
| Advanced settings | S3 encryption | Customer managed keyを選択し、`arn:aws:kms:ap-northeast-1:182066453934:key/c31050f8-c23a-4009-a34a-0f6cf669d12d` を指定 | `EncryptionConfiguration.KMSEncryptionConfig.AWSKMSKeyARN: Ref PrdWaflogKmsKeyArn` |
| Advanced settings | CloudWatch error logging | 有効 | `CloudWatchLoggingOptions.Enabled: true` |
| Advanced settings | Log group | `/aws/kinesisfirehose/aws-waf-logs-prd-gdp-cf-data-firehose-001` | `CloudWatchLoggingOptions.LogGroupName` |
| Advanced settings | Log stream | `DestinationDelivery` | `CloudWatchLoggingOptions.LogStreamName` |
| Service access | IAM role | `datautl-prd-gdp-iam-role-firehose-cloudfront-001` を選択 | `RoleARN: arn:aws:iam::182066453934:role/datautl-prd-gdp-iam-role-firehose-cloudfront-001` |
| Firehose server-side encryption | Encryption for source records | 有効、AWS owned keyを選択 | `DeliveryStreamEncryptionConfigurationInput.KeyType: AWS_OWNED_CMK` |

### 4.4 開発環境 CLOUDFRONT WAF用Firehose（手動構築）

| 設定画面 | 入力項目 | 手動構築時の設定値 | IaC実装時のプロパティ |
|---|---|---|---|
| AWSコンソール | リージョン | `us-east-1` | Stackのデプロイ先リージョン |
| Firehose作成 | Source | `Direct PUT` | `DeliveryStreamType: DirectPut` |
| Firehose作成 | Destination | `Amazon S3` | `ExtendedS3DestinationConfiguration` |
| Firehose作成 | Delivery stream name | `aws-waf-logs-dev-gdp-cf-data-firehose-001` | `DeliveryStreamName` |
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
| Advanced settings | S3 backup | 無効 | `S3BackupMode: Disabled` |
| Advanced settings | S3 retry duration | `300 seconds` | `RetryOptions.DurationInSeconds: 300` |
| Advanced settings | Custom time zone | `UTC` | `CustomTimeZone: UTC` |
| Advanced settings | S3 encryption | Customer managed keyを選択し、開発WAFログ用KMS Keyの実ARNを指定 | `EncryptionConfiguration.KMSEncryptionConfig.AWSKMSKeyARN: Ref DevWaflogKmsKeyArn` |
| Advanced settings | CloudWatch error logging | 有効 | `CloudWatchLoggingOptions.Enabled: true` |
| Advanced settings | Log group | `/aws/kinesisfirehose/aws-waf-logs-dev-gdp-cf-data-firehose-001` | `CloudWatchLoggingOptions.LogGroupName` |
| Advanced settings | Log stream | `DestinationDelivery` | `CloudWatchLoggingOptions.LogStreamName` |
| Service access | IAM role | `datautl-dev-gdp-iam-role-firehose-cloudfront-001` を選択 | `RoleARN: arn:aws:iam::035611741483:role/datautl-dev-gdp-iam-role-firehose-cloudfront-001` |
| Firehose server-side encryption | Encryption for source records | 有効、AWS owned keyを選択 | `DeliveryStreamEncryptionConfigurationInput.KeyType: AWS_OWNED_CMK` |

> **リージョンの考え方：** CloudFront用Web ACLのFirehose及び配送エラー用CloudWatch Logsは `us-east-1` に配置する。最終保存先は各環境の `ap-northeast-1` WAFログ用S3バケットとし、S3オブジェクト暗号化用KMS Keyも配信先S3と同じ `ap-northeast-1` のKeyを指定する。

> **手動構築時の注意：** `us-east-1` のFirehose作成画面で `ap-northeast-1` のS3バケットを選択できない場合は、AWS CLIまたはAPIで `BucketARN` を直接指定する。Firehose自体は `us-east-1` から変更しない。

### 4.5 IAM Role及びInline Policy（手動構築）

#### 4.5.1 IAM Role一覧

| 環境 | Role name | Path | Maximum session duration | Permissions policy | IaC実装時のリソース |
|---|---|---|---:|---|---|
| 本番 | `datautl-prd-gdp-iam-role-firehose-cloudfront-001` | `/` | `3600 seconds` | Inline Policy `datautl-prd-gdp-iam-policy-firehose-cloudfront-001`。Managed Policyは付与しない | `AWS::IAM::Role` |
| 開発 | `datautl-dev-gdp-iam-role-firehose-cloudfront-001` | `/` | `3600 seconds` | Inline Policy `datautl-dev-gdp-iam-policy-firehose-cloudfront-001`。Managed Policyは付与しない | `AWS::IAM::Role` |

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

| PolicyName | S3 Bucket ARN | S3 Object ARN | S3暗号化用KMS Key ARN | CloudWatch Logs ARN |
|---|---|---|---|---|
| `datautl-prd-gdp-iam-policy-firehose-cloudfront-001` | `arn:aws:s3:::datautl-prd-gdp-apne1-s3-bucket-waflog` | `arn:aws:s3:::datautl-prd-gdp-apne1-s3-bucket-waflog/*` | `arn:aws:kms:ap-northeast-1:182066453934:key/c31050f8-c23a-4009-a34a-0f6cf669d12d` | `arn:aws:logs:us-east-1:182066453934:log-group:/aws/kinesisfirehose/aws-waf-logs-prd-gdp-cf-data-firehose-001:log-stream:DestinationDelivery` |
| `datautl-dev-gdp-iam-policy-firehose-cloudfront-001` | `arn:aws:s3:::datautl-dev-gdp-apne1-s3-bucket-waflog` | `arn:aws:s3:::datautl-dev-gdp-apne1-s3-bucket-waflog/*` | 開発WAFログ用KMS Keyの実ARN | `arn:aws:logs:us-east-1:035611741483:log-group:/aws/kinesisfirehose/aws-waf-logs-dev-gdp-cf-data-firehose-001:log-stream:DestinationDelivery` |

| Statement | Effect | Action | Condition |
|---|---|---|---|
| S3 Bucket | `Allow` | `s3:GetBucketLocation`、`s3:ListBucket`、`s3:ListBucketMultipartUploads` | なし |
| S3 Object | `Allow` | `s3:AbortMultipartUpload`、`s3:GetObject`、`s3:PutObject` | なし |
| S3 KMS | `Allow` | `kms:GenerateDataKey`、`kms:Decrypt` | `kms:ViaService = s3.ap-northeast-1.amazonaws.com`、Encryption Contextは対象Bucket ARN及び `/*` |
| CloudWatch Logs | `Allow` | `logs:PutLogEvents` | なし |

Glue、Kafka、Lambda、Kinesis Data Streamsへの権限は付与せず、Managed Policyもアタッチしない。

KMS Key Policyがアカウント内IAMポリシーへの権限委譲を許可していない場合は、各Firehose Role ARNに対する `kms:GenerateDataKey` 及び `kms:Decrypt` の許可をKey Policyへ追加する。既に委譲されている場合はKey Policyを変更しない。

### 4.6 暗号化設計

| 暗号化対象 | 本番CLOUDFRONT | 開発CLOUDFRONT | IaC実装時の値 |
|---|---|---|---|
| Firehose内部バッファ | 有効、AWS owned key | 有効、AWS owned key | `KeyType: AWS_OWNED_CMK`。`KeyARN`は設定しない |
| S3保存オブジェクト | 本番WAFログ用KMS Key | 開発WAFログ用KMS Key | `PrdWaflogKmsKeyArn`／`DevWaflogKmsKeyArn` |

Firehose内部バッファ用のカスタマーマネージドKMS Key及びAliasは作成しない。S3保存時のSSE-KMSは継続する。

### 4.7 CloudWatch Logs設定（手動構築）

| 環境 | Region | Log Group name | Log Stream name | Retention setting | KMS Key | IaC実装時のリソース |
|---|---|---|---|---:|---|---|
| 本番 | `us-east-1` | `/aws/kinesisfirehose/aws-waf-logs-prd-gdp-cf-data-firehose-001` | `DestinationDelivery` | `90 days` | 設定しない | `AWS::Logs::LogGroup`、`AWS::Logs::LogStream` |
| 開発 | `us-east-1` | `/aws/kinesisfirehose/aws-waf-logs-dev-gdp-cf-data-firehose-001` | `DestinationDelivery` | `90 days` | 設定しない | 同上 |

CloudWatch LogsはFirehose配送エラーの調査用とする。WAFアクセスログ本体はS3で450日保持する。

### 4.8 WAF Logging Configuration（手動構築）

| 環境・Scope | Region | 選択するWeb ACL | Logging destination | Log filter | Redacted fields | IaC実装時の値 |
|---|---|---|---|---|---|---|
| 本番REGIONAL | `ap-northeast-1` | `datautl-prd-gdp-webacl-001` | `aws-waf-logs-prd-gdp-data-firehose-001` | 設定なし | 設定なし | 既存、変更なし |
| 本番CLOUDFRONT | `us-east-1` | 構築済み本番CLOUDFRONT Web ACL | `aws-waf-logs-prd-gdp-cf-data-firehose-001` | 設定なし | 設定なし | `AWS::WAFv2::LoggingConfiguration`。Web ACL ARN及びFirehose ARNを設定 |
| 開発CLOUDFRONT | `us-east-1` | 構築済み開発CLOUDFRONT Web ACL | `aws-waf-logs-dev-gdp-cf-data-firehose-001` | 設定なし | 設定なし | 同上 |

### 4.9 新規リソースのタグ設定（手動構築）

| 環境 | AWSリソース | `Name` | `System` | `Env` | `Company` | `Role` |
|---|---|---|---|---|---|---|
| 本番 | Firehose | `aws-waf-logs-prd-gdp-cf-data-firehose-001` | `datautl` | `prd-gdp` | `share` | `management` |
| 本番 | IAM Role | `datautl-prd-gdp-iam-role-firehose-cloudfront-001` | `datautl` | `prd-gdp` | `share` | `management` |
| 本番 | Log Group | `/aws/kinesisfirehose/aws-waf-logs-prd-gdp-cf-data-firehose-001` | `datautl` | `prd-gdp` | `share` | `management` |
| 開発 | Firehose | `aws-waf-logs-dev-gdp-cf-data-firehose-001` | `datautl` | `dev-gdp` | `share` | `management` |
| 開発 | IAM Role | `datautl-dev-gdp-iam-role-firehose-cloudfront-001` | `datautl` | `dev-gdp` | `share` | `management` |
| 開発 | Log Group | `/aws/kinesisfirehose/aws-waf-logs-dev-gdp-cf-data-firehose-001` | `datautl` | `dev-gdp` | `share` | `management` |

IaCを使用する場合は、各リソースの `Tags` に同一のKey／Valueを設定する。

### 4.10 既存リソースの継続利用値

| 環境 | リソース | 設定値 | 変更 |
|---|---|---|---|
| 本番 | REGIONAL Firehose | `aws-waf-logs-prd-gdp-data-firehose-001`、`ap-northeast-1`、DirectPut、5 MiB、300秒、UNCOMPRESSED | なし |
| 本番 | REGIONAL IAM Role | `KinesisFirehoseServiceRole-aws-waf--ap-northeast-1-1770084372692` | なし。実配信エラー発生時のみKMS権限を是正 |
| 本番 | WAFログ用S3 | `datautl-prd-gdp-apne1-s3-bucket-waflog`、KMS Key `c31050f8-c23a-4009-a34a-0f6cf669d12d`、保持450日 | なし |

## 5. 手動構築順序及びIaC依存関係

### 5.1 本番環境

1. 既存REGIONAL Web ACL、Firehose、IAM Role及びWAFログ用S3の経路は変更しない。
2. 本番CLOUDFRONT Web ACL及びCloudFront Distributionの構築計画とARNを確認する。
3. `us-east-1` に4.7記載のCloudWatch Log Group及びLog Streamを作成する。
4. IAM Role `datautl-prd-gdp-iam-role-firehose-cloudfront-001` を作成し、信頼ポリシー及びInline Policyを設定する。
5. 既存本番WAFログ用KMS Key Policyが新規Firehose Roleの利用を許可していることを確認し、必要な場合のみRole ARNを追加する。
6. 4.3のパラメータに従い、`us-east-1` にDelivery Streamを作成する。
7. 本番CLOUDFRONT Web ACLのLoggingを有効化し、作成済みDelivery Streamを選択する。
8. CloudFront経由のテストリクエストを発生させ、S3へのログ配信を確認する。

### 5.2 開発環境

1. S3/KMS詳細設計に基づき、`datautl-dev-gdp-apne1-s3-bucket-waflog` とS3暗号化用KMS Keyを構築し、KMS Keyの実ARNを記録する。
2. 開発CLOUDFRONT Web ACL及びCloudFront Distributionの構築計画とARNを確認する。
3. `us-east-1` に4.7記載のCloudWatch Log Group及びLog Streamを作成する。
4. IAM Role `datautl-dev-gdp-iam-role-firehose-cloudfront-001` を作成し、信頼ポリシー及びInline Policyを設定する。
5. 開発WAFログ用KMS Key Policyが新規Firehose Roleの利用を許可していることを確認し、必要な場合のみRole ARNを追加する。
6. 4.4のパラメータに従い、`us-east-1` にDelivery Streamを作成する。
7. 開発CLOUDFRONT Web ACLのLoggingを有効化し、作成済みDelivery Streamを選択する。
8. CloudFront経由のテストリクエストを発生させ、S3へのログ配信を確認する。
9. REGIONAL Web ACL及びREGIONAL用Firehoseは構築しない。

IaCを使用する場合は、S3/KMS側から各環境のKMS Key ARN、WAF側から各環境のCLOUDFRONT Web ACL ARNをParameterまたはStack Outputで受け渡す。依存順序はCloudWatch Logs及びIAM Role／Policy、Firehose、WAF Logging Configurationの順とする。

## 6. 実機確認方法

### 6.1 本番環境

```bash
aws sts get-caller-identity

# 既存REGIONAL経路
aws firehose describe-delivery-stream \
  --delivery-stream-name aws-waf-logs-prd-gdp-data-firehose-001 \
  --region ap-northeast-1

aws wafv2 list-logging-configurations \
  --scope REGIONAL \
  --region ap-northeast-1

# 新規CLOUDFRONT経路
aws firehose describe-delivery-stream \
  --delivery-stream-name aws-waf-logs-prd-gdp-cf-data-firehose-001 \
  --region us-east-1

aws wafv2 list-logging-configurations \
  --scope CLOUDFRONT \
  --region us-east-1

aws logs describe-log-groups \
  --log-group-name-prefix /aws/kinesisfirehose/aws-waf-logs-prd-gdp-cf-data-firehose-001 \
  --region us-east-1
```

### 6.2 開発環境

```bash
aws sts get-caller-identity

aws firehose describe-delivery-stream \
  --delivery-stream-name aws-waf-logs-dev-gdp-cf-data-firehose-001 \
  --region us-east-1

aws wafv2 list-logging-configurations \
  --scope CLOUDFRONT \
  --region us-east-1

aws logs describe-log-groups \
  --log-group-name-prefix /aws/kinesisfirehose/aws-waf-logs-dev-gdp-cf-data-firehose-001 \
  --region us-east-1

# REGIONAL経路が未構築であることを確認
aws wafv2 list-web-acls \
  --scope REGIONAL \
  --region ap-northeast-1

aws firehose list-delivery-streams \
  --region ap-northeast-1
```

### 6.3 正常判定基準

| 確認項目 | 正常判定 |
|---|---|
| Delivery Stream Status | 新規Streamが `ACTIVE` |
| Delivery Stream Type | `DirectPut` |
| CLOUDFRONT Firehose Region | `us-east-1` |
| 配信先S3 | 各環境のWAFログ用S3バケット |
| Buffering | `SizeInMBs = 5`、`IntervalInSeconds = 300` |
| Compression | `UNCOMPRESSED` |
| Firehose暗号化 | `KeyType = AWS_OWNED_CMK`、`Status = ENABLED` |
| WAF Logging | 対象CLOUDFRONT Web ACLの `LogDestinationConfigs` が設計したFirehose ARNと一致 |
| S3暗号化 | 配信オブジェクトが `aws:kms` で暗号化されること |
| CloudWatch Logs | Retentionが90日であり、継続的な配送エラーがないこと |
| 開発REGIONAL経路 | Tableau Serverがない間はWeb ACL、WAF Logging及びFirehoseが未構築であること |

### 6.4 配信試験順序

1. 本番及び開発のCloudFront Distributionを通過するテストリクエストを発生させる。
2. Buffer Intervalの5分を考慮して各S3バケットへの到達を確認する。
3. S3オブジェクトがSSE-KMSで暗号化されていることを確認する。
4. 各CloudWatch Log Groupに継続的な配送エラーがないことを確認する。
5. 本番既存REGIONAL経路について、既存の配信が継続していることを確認する。

## 7. 詳細設計結論

実機調査時点では本番・開発環境にCloudFront Distribution及びCLOUDFRONT Web ACLは存在しないが、これはMVP環境だけが先行リリースされ、正式基盤が未構築であるためである。正式基盤の最終構成では本番・開発の両環境にCLOUDFRONT Web ACLが作成される前提とし、それぞれに `us-east-1` のFirehose、CloudWatch Logs、IAM Role及びWAF Logging Configurationを新規構築する。

本番環境のREGIONAL WAFログ経路は既存設定を継続利用する。開発環境にはTableau Serverが存在せず、REGIONAL Web ACLの保護対象がないため、REGIONAL Web ACL、Firehose及びWAF Logging Configurationは構築しない。将来Tableau Serverまたは他のREGIONAL保護対象を追加する場合に、REGIONAL経路の構築要否を再判定する。

MVP環境は将来廃止予定であるため、本書の設計・構築対象から除外する。調査済みのMVP設定及び旧設計値は別紙「Amazon Data Firehose（MVP環境）参考資料」に保管する。

新規構築するDelivery Streamは次の2本とする。

1. 本番CLOUDFRONT：`aws-waf-logs-prd-gdp-cf-data-firehose-001`
2. 開発CLOUDFRONT：`aws-waf-logs-dev-gdp-cf-data-firehose-001`

本書では、手動構築時にAWSマネジメントコンソールまたはAWS CLIへ入力する値を正式な構築パラメータとする。IaCを使用する場合も設計値は変更せず、各表に示したCloudFormation／APIプロパティへ同一の値を設定する。

**最終判定：本番・開発のCLOUDFRONT WAFログ経路を新規構築し、本番の既存REGIONAL経路は継続利用する。開発REGIONAL経路及びMVP環境は本書の構築対象外とする。**
