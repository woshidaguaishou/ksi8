# Amazon Data Firehose（MVP環境）参考資料

## 1. 本資料の位置付け

本資料は、Amazon Data Firehose（AWS WAFログ配信）詳細設計から分離したMVP環境の実機調査結果及び旧設計値を保管するための参考資料である。

MVP環境は将来廃止予定であり、正式基盤の設計・構築対象ではない。本資料に記載した新規構築案は実施を指示するものではなく、過去の検討内容を失わないための参考情報とする。

| 項目 | 内容 |
|---|---|
| AWSアカウント | `049145893238` |
| 環境名 | `prd-gyoumu014` |
| 正式設計での扱い | 構築対象外 |
| 本資料の用途 | 既存設定の調査証跡及び旧CloudFront WAFログ設計の保管 |

## 2. 実機調査結果

| 項目 | 調査結果 | 判定 |
|---|---|---|
| CloudFront Distribution | `E31NDUOLHXYDIB` | 既存あり |
| CLOUDFRONT Web ACL | `datautl-prd-gyoumu014-webacl-001` | 既存あり |
| CLOUDFRONT WAF Logging | なし | 未設定 |
| `us-east-1` Firehose | なし | 未構築 |
| REGIONAL Web ACL | `datautl-prd-gyoumu014-webacl-001`、`002` | 既存あり |
| REGIONAL WAF Logging | `001` に設定済み、`002` は未設定 | `001` の既存経路は稼働中 |
| `ap-northeast-1` Firehose | `aws-waf-logs-datautl-prd-gyoumu014-kinesisfirehose-001` | `ACTIVE` |
| WAFログ用S3 | `datautl-prd-gyoumu014-apne1-s3-bucket-waflog` | 既存あり |
| S3暗号化用KMS Key | `arn:aws:kms:ap-northeast-1:049145893238:key/4dadadae-ad29-4a8c-8e06-6416b1ac9b10` | 既存あり |
| Firehose IAM Role | `datautl-prd-gyoumu014-iam-role-firehose-001` | 既存REGIONAL経路で利用中 |

## 3. 既存REGIONAL経路

| Web ACL | Web ACL ARN | Delivery Stream ARN | 状態 |
|---|---|---|---|
| `datautl-prd-gyoumu014-webacl-001` | `arn:aws:wafv2:ap-northeast-1:049145893238:regional/webacl/datautl-prd-gyoumu014-webacl-001/2eb53505-89ea-4905-93f3-d4bebae6361e` | `arn:aws:firehose:ap-northeast-1:049145893238:deliverystream/aws-waf-logs-datautl-prd-gyoumu014-kinesisfirehose-001` | 設定済み |
| `datautl-prd-gyoumu014-webacl-002` | `arn:aws:wafv2:ap-northeast-1:049145893238:regional/webacl/datautl-prd-gyoumu014-webacl-002/9190d831-1058-476d-82dd-dfa6bcbad077` | 未設定 | 利用先未確認 |

既存REGIONAL Delivery Streamの主な設定値は以下のとおりである。

| 項目 | 設定値 |
|---|---|
| Delivery Stream名 | `aws-waf-logs-datautl-prd-gyoumu014-kinesisfirehose-001` |
| Region | `ap-northeast-1` |
| Status | `ACTIVE` |
| Type | `DirectPut` |
| Destination S3 | `datautl-prd-gyoumu014-apne1-s3-bucket-waflog` |
| Buffer Size | `5 MiB` |
| Buffer Interval | `300秒` |
| Compression | `UNCOMPRESSED` |
| S3暗号化 | KMS Key `4dadadae-ad29-4a8c-8e06-6416b1ac9b10` |
| CloudWatch error logging | 無効 |
| S3 Backup | 無効 |

## 4. 旧CLOUDFRONT WAFログ経路設計

以下は、MVP環境を構築対象としていた時点で検討した設計値であり、現在の構築対象ではない。

### 4.1 旧新規リソース一覧

| リージョン | AWSリソース | リソース名 |
|---|---|---|
| Global | AWS WAF Service-linked Role | `AWSServiceRoleForWAFV2Logging` |
| Global | IAM Role | `datautl-prd-gyoumu014-iam-role-firehose-cloudfront-001` |
| Global | IAM Inline Policy | `datautl-prd-gyoumu014-iam-policy-firehose-cloudfront-001` |
| `us-east-1` | CloudWatch Logs Log Group | `/aws/kinesisfirehose/aws-waf-logs-datautl-prd-gyoumu014-cf-kinesisfirehose-001` |
| `us-east-1` | CloudWatch Logs Log Stream | `DestinationDelivery` |
| `us-east-1` | Firehose Delivery Stream | `aws-waf-logs-datautl-prd-gyoumu014-cf-kinesisfirehose-001` |
| `us-east-1` | WAF Logging Configuration | 既存CLOUDFRONT Web ACLに設定 |

### 4.2 Firehose旧設計値

| 設定項目 | 設定値 |
|---|---|
| Region | `us-east-1` |
| Source | `Direct PUT` |
| Destination | `Amazon S3` |
| Delivery stream name | `aws-waf-logs-datautl-prd-gyoumu014-cf-kinesisfirehose-001` |
| Transform records | 無効 |
| Data format conversion | 無効 |
| S3 bucket | `datautl-prd-gyoumu014-apne1-s3-bucket-waflog` |
| Prefix | 空欄 |
| Error output prefix | 空欄 |
| Buffer size | `5 MiB` |
| Buffer interval | `300 seconds` |
| Compression | `Uncompressed` |
| Dynamic partitioning | 無効 |
| S3 backup | 無効 |
| Retry duration | `300 seconds` |
| Custom time zone | `UTC` |
| S3 encryption | `arn:aws:kms:ap-northeast-1:049145893238:key/4dadadae-ad29-4a8c-8e06-6416b1ac9b10` |
| CloudWatch error logging | 有効 |
| Log group | `/aws/kinesisfirehose/aws-waf-logs-datautl-prd-gyoumu014-cf-kinesisfirehose-001` |
| Log stream | `DestinationDelivery` |
| IAM Role | `datautl-prd-gyoumu014-iam-role-firehose-cloudfront-001` |
| Firehose server-side encryption | 有効、`AWS_OWNED_CMK` |

### 4.3 IAM旧設計値

信頼サービスは `firehose.amazonaws.com`、最大セッション時間は `3600秒`、Managed Policyは付与しない設計としていた。

| Policy Resource | ARN |
|---|---|
| S3 Bucket | `arn:aws:s3:::datautl-prd-gyoumu014-apne1-s3-bucket-waflog` |
| S3 Object | `arn:aws:s3:::datautl-prd-gyoumu014-apne1-s3-bucket-waflog/*` |
| KMS Key | `arn:aws:kms:ap-northeast-1:049145893238:key/4dadadae-ad29-4a8c-8e06-6416b1ac9b10` |
| CloudWatch Logs | `arn:aws:logs:us-east-1:049145893238:log-group:/aws/kinesisfirehose/aws-waf-logs-datautl-prd-gyoumu014-cf-kinesisfirehose-001:log-stream:DestinationDelivery` |

権限はS3の `GetBucketLocation`、`ListBucket`、`ListBucketMultipartUploads`、`AbortMultipartUpload`、`GetObject`、`PutObject`、KMSの `GenerateDataKey`、`Decrypt`、CloudWatch Logsの `PutLogEvents` に限定する設計としていた。

### 4.4 WAF Logging旧設計値

| 項目 | 設定値 |
|---|---|
| Scope | `CLOUDFRONT` |
| Region | `us-east-1` |
| Resource ARN | `arn:aws:wafv2:us-east-1:049145893238:global/webacl/datautl-prd-gyoumu014-webacl-001/723ac685-a821-4c06-bb0e-09e29eacbd8c` |
| Log Destination | `arn:aws:firehose:us-east-1:049145893238:deliverystream/aws-waf-logs-datautl-prd-gyoumu014-cf-kinesisfirehose-001` |
| Logging Filter | 設定なし |
| Redacted Fields | 設定なし |

## 5. 取扱い結論

MVP環境の既存REGIONAL経路は実機調査時点で稼働しているが、正式基盤の設計値としては使用しない。CLOUDFRONT WAFログ経路の旧設計も実施対象ではない。

**本資料は参考保存のみとし、MVP環境向けの新規構築及び設定変更は行わない。**
