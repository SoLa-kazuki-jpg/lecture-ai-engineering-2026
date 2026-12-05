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

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装 / 発展1 / 発展2
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
- ・動作
- ・公開範囲
- ・構成
- ・月額試算
- AI ツールを使った箇所と、自分で確かめた範囲：
- 気づき・疑問：

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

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

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
