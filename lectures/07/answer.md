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
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::801829805030:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }

```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`："E173OAQ9MLHC2H"

- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-03T01:45:57.291000+00:00 2026/12/03/[$LATEST]7c7b41b9788541148af362bed37312a7 Using model: us.amazon.nova-lite-v1:0
2026-12-03T01:45:58.347000+00:00 2026/12/03/[$LATEST]7c7b41b9788541148af362bed37312a7 Bedrock response: {"output": {"message": {"content": [{"text": "ログインできてよかったですね！何かお手伝いできることはありますか？例えば、アカウントの設定に関する質問や、特定のサービスを利用する際のヘルプなどがあれば、お気軽にお尋ねください。スムーズに進められるよう、全力でお手伝いします！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 7, "outputTokens": 70, "totalTokens": 77, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-03T01:45:58.349000+00:00 2026/12/03/[$LATEST]7c7b41b9788541148af362bed37312a7 REPORT RequestId: 24d27736-6f2c-4684-bcbc-6b5589885a77     Duration: 2937.42 ms    Billed Duration: 3283 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 344.59 ms
```

- 気づき・疑問：ログインするのに半日以上かけてしまった．仮パスワードがずっとメールに送られてくるコードだと勘違いしていた．

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 
- やったこと：動作確認
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

### 動作

- 時刻：T01:56:46
- モデル：us.amazon.nova-lite-v1:0
- トークン数：入力 = 90 , 出力 = 512 
- 実行時間：5.45 秒（`Duration: 5451.40 ms`。`Init Duration: 267.49 ms`、`Billed Duration: 5719 ms`）


### 公開範囲

- cloudfrontのURLを知っていれば誰でもログイン画面が開ける
- ログインできるのはallowed_emailに登録されたアドレスのみ
- APIのURLもインターネットから到達できるが，認証トークンが必要で，未ログインじには401になって動作しない

### 構成

- 画面の配信（CDN）

aws_cloudfront_distribution.website
aws_cloudfront_origin_access_control.website
data.aws_cloudfront_cache_policy.caching_optimized
data.aws_cloudfront_response_headers_policy.security_headers

- 画面ファイルの保存	

aws_s3_bucket.website、aws_s3_bucket_cors_configuration.website、aws_s3_bucket_policy.website、aws_s3_bucket_public_access_block.website、aws_s3_object.config.js、aws_s3_object.index_html、aws_s3_object.frontend

- 利用者の認証

aws_cognito_user_pool.chatbot、aws_cognito_user_pool_client.chatbot、aws_cognito_user.allowed[0]

- APIの入り口

aws_api_gateway_rest_api.chatbot、aws_api_gateway_resource.chat、aws_api_gateway_method.chat_post、aws_api_gateway_authorizer.cognito、aws_api_gateway_integration.chat_post、aws_api_gateway_deployment.chatbot、aws_api_gateway_stage.prod。options[...]、integration.options[...]、integration_response.options[...]、method_response.options[...]、gateway_response.cors[...] 

- アプリの処理

aws_lambda_function.chat
aws_iam_role.chat_lambda
aws_lambda_permission.api_gateway

- 回答の生成

data.aws_iam_policy_document.chat_lambda_bedrock
aws_iam_role_policy.chat_lambda_bedrock

- ログ

aws_cloudwatch_log_group.chat_lambda 
aws_iam_role_policy_attachment.chat_lambda_basic


- AI ツールを使った箇所と、自分で確かめた範囲：AIを使った箇所は構成の部分でどのリソースがどの役割あたるのかを整理した部分．自分で確かめたのは実際にログを確認してトークン数や時間を確認した点．

- 気づき・疑問：一見単純そうに見えるアプリでも調整すべき内容やリソースもたくさんあり，難しいと感じた．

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
