# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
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

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`EDEUR6KCWGMQE`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-07 07:28:47 UTC Using model: us.amazon.nova-lite-v1:0
2026-12-07 07:28:49 UTC Bedrock response: usage inputTokens=6, outputTokens=348, totalTokens=354
2026-12-07 07:28:49 UTC REPORT Duration: 4128.29 ms, Billed Duration: 4452 ms, Memory Size: 128 MB, Max Memory Used: 90 MB
```

## 宿題

- どこまで進んだか：基礎
- やったこと：Student ロールで接続し、Bedrock の応答、Terraform の plan・apply、未認証 API の 401、画面からの質問と応答を確認。
- 基礎の記録：
  - 動作：Bedrock への直接問い合わせは成功。未認証の API 呼び出しは 401。2026-12-07 07:28 UTC のアプリ経由の質問では Nova Lite が応答し、入力 6・出力 348 トークン、実行時間 4128.29 ms をログで確認。
  - 公開範囲：画面は URL を知っていれば開ける。API のチャットには Cognito の認証が必要で、サインアップは無効。許可されたメールアドレスのみログインできる。
  - 構成：CloudFront `aws_cloudfront_distribution.website` で画面配信、S3 `aws_s3_bucket.website` に画面を保存、Cognito `aws_cognito_user_pool.chatbot` で認証、API Gateway `aws_api_gateway_rest_api.chatbot` が入口、Lambda `aws_lambda_function.chat` が処理、Bedrock Nova Lite が回答生成、CloudWatch Logs `aws_cloudwatch_log_group.chat_lambda` がログを記録。state は別の S3 バケットに保存。
  - 月額試算：100 人が 1 日 10 回、月 20 日質問する計 20,000 回を仮定。1 回あたり入力 6・出力 348 トークン、Nova Lite の米国東部のオンデマンド料金を入力 100 万トークンあたり $0.06、出力 $0.24 とすると、推論は 20,000 × (6 × 0.06 + 348 × 0.24) / 1,000,000 = 約 $1.68/月。無料枠を引く前の推論料金のみで、Lambda・API Gateway・CloudFront・S3・CloudWatch Logs は別途必要。会話履歴が増えると入力トークンも増える。単価参考：[AWS 公開価格に基づく集計](https://bertrande.com/en/ai/aws-bedrock/nova-lite/)。
- AI ツールを使った箇所と、自分で確かめた範囲：AI が環境準備、plan・apply、未認証 API とログの確認、月額試算と記録を支援。本人が画面から質問した。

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

- 片付けの状況：Terraform 管理のリソースと state 用バケットを削除済み。
- 削除計画：`Plan: 0 to add, 0 to change, 36 to destroy.`
- 削除結果：`Apply complete! Resources: 0 added, 0 changed, 36 destroyed.`（削除計画を apply）
- state 用バケット：管理対象が残っていないことを確認後、`simplechat-tfstate-<ACCOUNT_ID>-us-east-1` を削除。
- 残存確認：AWS CLI で CloudFront、S3、Lambda、API Gateway、Cognito、CloudWatch Logs を確認し、演習に該当するリソースがないことを確認。
