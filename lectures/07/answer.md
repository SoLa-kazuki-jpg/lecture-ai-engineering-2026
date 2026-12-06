# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```
  # aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = (known after apply)
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./.build/chat_lambda.zip"
      + function_name                  = "simplechat-chat"
      + handler                        = "index.lambda_handler"
      + id                             = (known after apply)
      + invoke_arn                     = (known after apply)
      + last_modified                  = (known after apply)
      + memory_size                    = 128
      + package_type                   = "Zip"
      + publish                        = false
      + qualified_arn                  = (known after apply)
      + qualified_invoke_arn           = (known after apply)
      + region                         = "us-east-1"
      + reserved_concurrent_executions = -1
      + response_streaming_invoke_arn  = (known after apply)
      + role                           = (known after apply)
      + runtime                        = "python3.14"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + skip_destroy                   = false
      + source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
      + source_code_size               = (known after apply)
      + tags_all                       = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + timeout                        = 30
      + version                        = (known after apply)

      + environment {
          + variables = {
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }

```

- STEP 4 の apply の最後の行：website_bucket_name = "simplechat-web-d839ed1ffc525f564d205f7d5e"
- STEP 4 の `cloudfront_distribution_id`：EJ16M82L937ML
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```
2026-12-01T14:22:11.882000+00:00 2026/12/01/[$LATEST]f7f715a742c7418c8b6a0081cb616b2d Using model: us.amazon.nova-lite-v1:0
2026-12-01T14:22:15.799000+00:00 2026/12/01/[$LATEST]f7f715a742c7418c8b6a0081cb616b2d Bedrock response: {"output": {"message": {"content": [{"text": "申し訳ありませんが、私はテキストベースのAIアシスタントですので、物理的な場所には存在しません。世界中の様々な場所から、インターネットを通じて質問やリクエストにお答えしています。何か具体的な質問やお手伝いが必要ですか？"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 236, "outputTokens": 63, "totalTokens": 299, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-01T14:22:15.801000+00:00 2026/12/01/[$LATEST]f7f715a742c7418c8b6a0081cb616b2d REPORT RequestId: 5ea02714-7425-4d2a-9a4f-1632cb9220d2    Duration: 5872.86 ms    Billed Duration: 6264 ms Memory Size: 128 MB     Max Memory Used: 92 MB  Init Duration: 391.03 ms
2026-12-01T14:22:37.464000+00:00 2026/12/01/[$LATEST]f7f715a742c7418c8b6a0081cb616b2d Using model: us.amazon.nova-lite-v1:0
2026-12-01T14:22:38.655000+00:00 2026/12/01/[$LATEST]f7f715a742c7418c8b6a0081cb616b2d Bedrock response: {"output": {"message": {"content": [{"text": "申し訳ありませんが、具体的な場所についてはお伝えできません。私の背後にあるのは、多くのデータセンターやクラウドサービスプロバイダーのインフラストラクチャーであり、世界中の様々な場所に分散しています。これにより、様々な場所からアクセスできるようになります。\n\nもし技術的な質問や情報が必要な場合は、何でもお尋ねください。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 311, "outputTokens": 79, "totalTokens": 390, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-01T14:22:38.662000+00:00 2026/12/01/[$LATEST]f7f715a742c7418c8b6a0081cb616b2d REPORT RequestId: f528b2e4-605d-4c87-8724-44713bb08b6b    Duration: 1198.17 ms    Billed Duration: 1199 ms Memory Size: 128 MB     Max Memory Used: 92 MB
```

- 気づき・疑問：
・シンプルなチャットツールをAWS上に実装するだけであれば、一つ一つのコマンドの意味や詳しい構成は分からない初心者であっても、1時間程度で一応使える状態まで持っていける世の中になっていることに素直に感心した。
・STEP5の6と7について、どちらもcodespace（AWSの外）から操作しており、ログインに相当するコマンドがどれか分からないが、6では認証エラーになり7ではログの出力ができることが少し不思議だった。
・ログの出力結果について、オプション次第かもしれないが、出力内容は記録されるが入力内容は視認可能な形では記録されておらず、どのような入力に対して当該出力をしたのか一見しただけでは分からない形になっていた。
・bedrockの出力結果はトークン数に絞りがかけられているようで、長い回答は途中で切れてしまっていた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：実装
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

-   1.動作
-   時刻　①12/1（火）22：15、②12/1（火）22：38
-   使ったモデル：us.amazon.nova-lite-v1:0
-   トークン数：①入力236トークン、出力63トークン、②入力311トークン、出力79トークン
-   実行時間：①実行時間: 5,872.86 ms (約5.87 秒)、請求時間: 6,264 ms (約6.26 秒)、②実行時間: 1,198.17 ms (約1.20 秒)、請求時間: 1,199 ms (約1.20 秒)
-   2.公開範囲：画面の URLは共有すれば誰でもアクセス可能でサインイン画面が表示される。使用可能なgmailアカウントを指定しているので、演習STEP5_6のようにターミナルでログインせずにAPIを呼ぶと401（認証エラー）が返る。演習STEP3_2でサインアップするメールアドレス（とモデルが動作する際のAWSアカウントID？）を指定しており、URLを叩いて表示されたサインイン画面ではここで指定したメールアドレス（及びパスワード）のみ認証が通るようになっている。
-   3.構成：

|  役割 | AWS のサービス | 定義している Terraform のファイル | Terraform リソース/データソース |
|---|---|---|---|
| 画面の配信（CDN） | Amazon CloudFront | `simplechat/terraform/frontend_hosting.tf` |・aws_cloudfront_distribution.website<br> ・aws_cloudfront_origin_access_control.website<br> ・data.aws_cloudfront_cache_policy.caching_optimized<br> ・data.aws_cloudfront_response_headers_policy.security_headers  |
| 画面ファイルの保存 | Amazon S3 | `simplechat/terraform/frontend_hosting.tf`、`frontend_upload.tf` |【バケット・アクセス制御（frontend_hosting.tf）】<br> ・aws_s3_bucket.website<br> ・aws_s3_bucket_public_access_block.website<br> ・aws_s3_bucket_cors_configuration.website<br> ・aws_s3_bucket_policy.website<br> ・data.aws_iam_policy_document.website_bucket<br> 【ファイル配置（frontend_upload.tf）】<br> ・aws_s3_object.index_html<br> ・aws_s3_object.config_js<br> ・aws_s3_object.frontend["assets/index-CcxwEGk7.css"]<br> ・aws_s3_object.frontend["assets/index-Y9S7VBKr.js"]|
| 利用者の認証 | Amazon Cognito | `simplechat/terraform/cognito.tf` |・aws_cognito_user_pool.chatbot<br> ・aws_cognito_user_pool_client.chatbot<br> ・aws_cognito_user.allowed[0]|
| API の入口 | Amazon API Gateway | `simplechat/terraform/api_gateway.tf` |・aws_api_gateway_rest_api.chatbot<br> ・aws_api_gateway_resource.chat<br> ・aws_api_gateway_authorizer.cognito<br> ・aws_api_gateway_method.chat_post<br> ・aws_api_gateway_integration.chat_post<br> ・aws_api_gateway_method.options["chat"] / ["root"]<br> ・aws_api_gateway_integration.options["chat"] / ["root"]<br> ・aws_api_gateway_method_response.options["chat"] / ["root"]<br>・aws_api_gateway_integration_response.options["chat"] / ["root"]<br> ・aws_api_gateway_gateway_response.cors["DEFAULT_4XX"] / ["DEFAULT_5XX"]<br> ・aws_api_gateway_deployment.chatbot<br> ・aws_api_gateway_stage.prod<br> ・aws_lambda_permission.api_gateway|
| アプリの処理 | AWS Lambda（Python） | `simplechat/terraform/lambda.tf`、`simplechat/lambda/index.py` |・aws_lambda_function.chat<br>・data.archive_file.chat_lambda<br>・aws_iam_role.chat_lambda<br>・data.aws_iam_policy_document.lambda_assume_role<br>・aws_iam_role_policy_attachment.chat_lambda_basic<br>・aws_lambda_permission.api_gateway|
| 回答の生成 | Amazon Bedrock（Amazon Nova Lite） | `simplechat/terraform/lambda.tf`（呼び出す権限とモデル ID） |・aws_iam_role_policy.chat_lambda_bedrock<br>・data.aws_iam_policy_document.chat_lambda_bedrock|
| ログ | Amazon CloudWatch Logs | `simplechat/terraform/lambda.tf` |・aws_cloudwatch_log_group.chat_lambda|
| （共通情報取得） | AWS アカウント・リージョン情報 | versions.tf や locals.tf など（ARN 組み立て用） | ・data.aws_caller_identity.current<br>・data.aws_region.current|

-   4.月額試算：
- 1.質問数：利用者 100人 × 1日 10回 × 20日 ＝ 20,000回 / 月
- 2.①：入力 236 トークン / 出力 63 トークン<br>②：入力 311 トークン / 出力 79 トークン<br>平均（参考）：入力 273.5 トークン / 出力 71 トークン
- 3.モデルの入力・出力単価（Amazon Bedrock 米国リージョン基準）

| 項目 | 100万トークンあたり単価 | 1トークンあたり単価 |
|---|---|---|
|入力（Input）| $0.06 |	$0.00000006（$0.06 ÷ 1,000,000） |
|出力（Output）|	$0.24	| $0.00000024（$0.24 ÷ 1,000,000） |
- 4.推論の月額計算計算式：<br>
推論の月額 = 質問数 ×（入力トークン数 × 入力単価 ＋ 出力トークン数 × 出力単価）

| 試算パターン	| 入力トークン	| 出力トークン	| 1回あたりコスト | 月額推論コスト（20,000回） |	円換算目安（$1=155円） |
|---|---|---|---|---|---|
|①（初回・短め）| 236 | 63	| $0.00002928 |	$0.59（$0.5856） | 約 91円 |
|②（履歴込み）	| 311	| 79 | $0.00003762 | $0.75（$0.7524） | 約 117円 |
|①と②の平均（参考） | 273.5 | 71	| $0.00003345	| $0.67（$0.6690） | 約 104円 |
- AI ツールを使った箇所と、自分で確かめた範囲：ログの出力結果やコマンドの実行結果と宿題の回答項目をGeminiに入力し、回答のたたき台を作成させた。mdファイルに張り付けた際に形式が崩れる場所や、宿題の回答すべき事項の入力が漏れていて適切な出力が得られなかった個所については、追加でGeminiに確認したり、自分で形式を整えたりした。

- 気づき・疑問：
回答に必要な情報を適切に与えてAIツールを使えば、回答自体は瞬時に得られることが多いが、mdファイルへ適切な形式で書き込むには自分で形式を整える必要があり、最も時間を要した。形式的な面の修正もAIの方が得意ではあると思うので、慣れるまでは自分の目でも確かめつつ、書き方のお作法に慣れてきたら、AIの出力結果をそのままコピペできるように適切な形式指定も入力に含ませる必要があると感じた。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：宿題基礎の3構成に記載すべき内容をBedrockに出力させようとしたところ、回答が途中で途切れたので、lambda/index.pyのlambda_handler(event, context)について、"maxTokens"を512から2048に変更した。
- plan の差分（最後の行と、変わるリソース）：
- Plan: 0 to add, 1 to change, 0 to destroy.
- aws_lambda_function.chat
- 変更の前後の結果（同じ質問での違い）：
- 変更前出力
- 以下に、①と②の内容を紐づけた表を示します。役割とAWSサービスに関連するTerraformのファイルおよびTerraformのデータやリソースを関連付けました。

| 役割 | AWS のサービス | 定義している Terraform のファイル | Terraform データやリソース |

|---|---|---|---|

| 画面の配信（CDN） | Amazon CloudFront | simplechat/terraform/frontend_hosting.tf | aws_cloudfront_distribution.website<br>aws_cloudfront_origin_access_control.website |

| 画面ファイルの保存 | Amazon S3 | simplechat/terraform/frontend_hosting.tf、frontend_upload.tf | aws_s3_bucket.website<br>aws_s3_bucket_cors_configuration.website<br>aws_s3_bucket_policy.website<br>aws_s3_bucket_public_access_block.website<br>aws_s3_object.config_js<br>aws_s3_object.frontend["assets/index-CcxwEGk7.css"]<br>aws_s3_object.frontend["assets/index-Y9S7VBKr.js"]<br>aws_s3_object.index_html |

| 利用者の認証 | Amazon Cognito | simplechat/terraform/cognito.tf | aws_cognito_user_pool.chatbot<br>aws_cognito_user_pool_client.chatbot<br>aws_cognito_user.allowed[0]<br>aws_api_gateway_authorizer.cognito |

| API の入口 | Amazon API Gateway | simplechat/terraform/api_gateway.tf | aws_api_gateway_rest_api.chatbot<br>aws_api_gateway_stage.prod<br>aws_api_gateway_resource.chat<br>aws_api_gateway_method.chat_post<br>aws_api_gateway_integration.chat_post<br>aws_api_gateway_method.options["chat"]<br>aws_api_gateway_integration.options["chat"]<br>aws_api_gateway_method_response.options["chat"]<br>aws_api_gateway_integration_response.options["chat"]<br>aws_api_gateway_method.options["root

- 変更後出力
- 以下に、①と②の内容を紐づけてまとめた表を示します。表では、各AWSサービスの役割、それに関連するTerraformファイル、そしてAWSリソースとそのTerraformリソースタイプを整理しました。

| 役割 | AWS のサービス | 定義している Terraform のファイル | 関連 AWS リソース | Terraform リソースタイプ |

|---|---|---|---|---|

| 画面の配信（CDN） | Amazon CloudFront | simplechat/terraform/frontend_hosting.tf | aws_cloudfront_distribution.website, aws_cloudfront_origin_access_control.website | aws_cloudfront_distribution, aws_cloudfront_origin_access_control |

| 画面ファイルの保存 | Amazon S3 | simplechat/terraform/frontend_hosting.tf, frontend_upload.tf | aws_s3_bucket.website, aws_s3_bucket_cors_configuration.website, aws_s3_bucket_policy.website, aws_s3_bucket_public_access_block.website, aws_s3_object.* | aws_s3_bucket, aws_s3_bucket_cors_configuration, aws_s3_bucket_policy, aws_s3_bucket_public_access_block, aws_s3_object |

| 利用者の認証 | Amazon Cognito | simplechat/terraform/cognito.tf | aws_cognito_user_pool.chatbot, aws_cognito_user_pool_client.chatbot, aws_cognito_user.allowed[0], aws_api_gateway_authorizer.cognito | aws_cognito_user_pool, aws_cognito_user_pool_client, aws_cognito_user, aws_api_gateway_authorizer |

| API の入口 | Amazon API Gateway | simplechat/terraform/api_gateway.tf | aws_api_gateway_rest_api.chatbot, aws_api_gateway_stage.prod, aws_api_gateway_resource.chat, aws_api_gateway_method.*, aws_api_gateway_integration.*, aws_api_gateway_integration_response.*, aws_api_gateway_method_response.*, aws_api_gateway_gateway_response.* | aws_api_gateway_rest_api, aws_api_gateway_stage, aws_api_gateway_resource, aws_api_gateway_method, aws_api_gateway_integration, aws_api_gateway_integration_response, aws_api_gateway_method_response, aws_api_gateway_gateway_response |

| アプリの処理 | AWS Lambda（Python） | simplechat/terraform/lambda.tf, simplechat/lambda/index.py | aws_lambda_function.chat, aws_iam_role.chat_lambda, aws_iam_role_policy_attachment.chat_lambda_basic, aws_lambda_permission.api_gateway, aws_cloudwatch_log_group.chat_lambda | aws_lambda_function, aws_iam_role, aws_iam_role_policy_attachment, aws_lambda_permission, aws_cloudwatch_log_group |

| 回答の生成 | Amazon Bedrock（Amazon Nova Lite） | simplechat/terraform/lambda.tf（呼び出す権限とモデル ID） | なし（Lambda内で処理） | なし |

| ログ | Amazon CloudWatch Logs | simplechat/terraform/lambda.tf | aws_cloudwatch_log_group.chat_lambda | aws_cloudwatch_log_group |

この表は、Terraformで定義された各AWSリソースとその役割、関連するサービス、そしてそれらを定義するTerraformファイルの間の関係を示しています。これにより、システムの構成管理やデバッグが容易になります。

変更前ログ抜粋

"stopReason": "max_tokens", "usage": {"inputTokens": 824, "outputTokens": 512, "totalTokens": 1336
Duration: 3005.59 ms     Billed Duration: 3006 ms        Memory Size: 128 MB     Max Memory Used: 92 MB

変更後ログ抜粋

"stopReason": "end_turn", "usage": {"inputTokens": 824, "outputTokens": 905, "totalTokens": 1729
Duration: 8570.36 ms     Billed Duration: 8931 ms        Memory Size: 128 MB     Max Memory Used: 92 MB  Init Duration: 360.33 ms

- 戻し方と、戻した結果：
変更と同じように、maxtokensを変更前の値に戻し、terraform planで差分を確認した後、terraform applyを実行して再デプロイした。
再デプロイ後、変更前と同じ質問を送ったところ、回答の長さが変更前の状態に戻ったことを確認した。

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
- 2-1 Green の変更：
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示（貼り付け）：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：state に管理中のリソースはありません。
削除するには、バケット名を入力してください: 
