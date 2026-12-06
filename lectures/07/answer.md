# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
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

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：EEYGN7DKZE8RE
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T14:59:27.541000+00:00 2026/12/06/[$LATEST]3f58ba8e41884a39afdd23572997170f Using model: us.amazon.nova-lite-v1:0
2026-12-06T14:59:29.529000+00:00 2026/12/06/[$LATEST]3f58ba8e41884a39afdd23572997170f Bedrock response: {"output": {"message": {"content": [{"text": "日野市は日本の東京都に位置する都市です。…（略）…"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 10, "outputTokens": 184, "totalTokens": 194, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T14:59:29.542000+00:00 2026/12/06/[$LATEST]3f58ba8e41884a39afdd23572997170f REPORT RequestId: b309acc4-5b94-49b7-bdce-834adb0e3175    Duration: 3696.01 ms      Billed Duration: 4025 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 328.83 ms
```

- 気づき・疑問：
  - 自分のアカウントの Bedrock で動作した（共有 Bedrock への切り替えの行はなし）。1 回の質問は入力 10・出力 184 トークンで、出力が大半を占めた。
  - 初回の呼び出しはコールドスタートで Init Duration 約 0.33 秒が加わり、全体は約 3.7 秒。メモリは 128 MB 中 90 MB を使用。
  - ログインせずに API を呼ぶと 401 が返り、API Gateway の段階で Cognito 認証により止められることを確認した（Lambda のログには出ない）。
  - 「日野市はどこ？」への回答に、隣接自治体や寺社名など事実と異なる内容が含まれていた。デプロイが正しくても回答の正確さは保証されないため、評価やグラウンディングが別に必要だと感じた。
  - 最初、tfvars の allowed_emails を保存し忘れて plan が validation エラーで止まった。変数の検証で、例の値のまま適用することを防げていた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 
- やったこと：初回デプロイ後、ログ・401 応答・`terraform state list`・Terraform のファイルを確認し、動作・公開範囲・構成を整理。
- ログのトークン数と料金ページの単価から推論の月額を試算した。
- 基礎の記録：
  - 動作：2026-12-06 23:59（JST）に画面から質問し、回答を確認。ログの `Using model:` は `us.amazon.nova-lite-v1:0`（共有 Bedrock への - 切り替えなし）。`usage` は入力 10・出力 184・合計 194 トークン、`stopReason` は `end_turn`。`REPORT` は Duration 3,696 ms
  - （Billed 4,025 ms、コールドスタートの Init Duration 329 ms を含む）、メモリ 128 MB 中 90 MB 使用。
  - 公開範囲：
    - 画面の URL（CloudFront）は、URL を知っていれば誰でも開けるが、チャットの利用にはログインが必要。S3 バケットは一般公開を禁止し、
    - CloudFront（OAC）からのみ読める。
    - API（`/chat` の POST）は Cognito のトークンが必要で、ログインせずに curl で呼ぶと 401（API Gateway の Cognito オーソライザーで
    - 拒否され、Lambda は呼ばれない）。CORS のプリフライト（OPTIONS）だけは認証なし。
    - サインアップは `allow_admin_create_user_only = true` で無効。`allowed_emails` のアドレスだけを Terraform が作成し、そのアドレス- だけがログインできる。
    - ログインしないと、質問の送信（Bedrock の呼び出し）が一切できない。
  - 構成（`terraform state list` で確認。リソースは 36 個）：
    - 画面の配信：`aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website`
    - 画面ファイルの保存：`aws_s3_bucket.website`、`aws_s3_bucket_policy.website`、`aws_s3_bucket_public_access_block.website`、
    -`aws_s3_bucket_cors_configuration.website`、`aws_s3_object.frontend[...]`（ビルドしたファイルごと）・`index_html`・`config_js`
    - 利用者の認証：`aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]`
    - API の入口：`aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_resource.chat`、`aws_api_gateway_method`・`integration`
    -（POST と OPTIONS）、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_deployment.chatbot`、`aws_api_gateway_stage.
    - prod`、`aws_api_gateway_gateway_response.cors`
    - アプリの処理：`aws_lambda_function.chat`、`aws_lambda_permission.api_gateway`、`aws_iam_role.chat_lambda`
    - 回答の生成（権限）：`aws_iam_role_policy.chat_lambda_bedrock`（`bedrock:InvokeModel`・`InvokeModelWithResponseStream`、共有ロ- ールへの `sts:AssumeRole`）
    - ログ：`aws_cloudwatch_log_group.chat_lambda`、`aws_iam_role_policy_attachment.chat_lambda_basic`
  - 月額試算（推論）：
    - 前提：利用者 100 人 × 1 日 10 回 × 20 日 = 月 20,000 回。1 回あたり入力 10・出力 184 トークン（ログの実測。会話履歴なしの 1 往
    - 復）。
    - 単価：Nova Lite（us-east-1、オンデマンド）入力 0.06 ドル／100 万トークン、出力 0.24 ドル／100 万トークン（Amazon Nova の料金ページの Standard ティアの表で確認）。
    - 1 回あたり：10 × 0.06／10^6 + 184 × 0.24／10^6 ≒ 0.0000448 ドル。月額：20,000 回 × 0.0000448 ≒ 約 0.90 ドル。
    - 会話を続けると履歴が入力に加わる。平均で入力 500・出力 200 トークンと仮定すると約 1.56 ドル。出力単価が入力の 4 倍なので、費用は出力トークン数に強く依存する。
    - 推論以外（Lambda・API Gateway・CloudFront・S3・CloudWatch Logs）にも利用量に応じた料金がかかる。この利用量では推論と同程度以下と見込むが、無料利用枠の条件は- 各サービスの料金ページで別に確認する。
- AI ツールを使った箇所と、自分で確かめた範囲：手順の確認、記録の下書き・整理、試算の計算に Claude を使用。コマンドの実行と結果（plan・apply・401・ログ・state
      list）、画面での動作、料金ページの単価は自分で確認した。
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
