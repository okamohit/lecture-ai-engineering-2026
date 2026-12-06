# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）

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
- STEP 4 の `cloudfront_distribution_id`："ENYP2WBYAI19O"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T06:17:02.501000+00:00 2026/12/06/[$LATEST]eac7cc819e904eb2baf8c5fd20f44291 Using model: us.amazon.nova-lite-v1:0
2026-12-06T06:17:03.188000+00:00 2026/12/06/[$LATEST]eac7cc819e904eb2baf8c5fd20f44291 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできますか？質問があれば、何でも聞いてくださいね。楽しい一日をお過ごしください！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 35, "totalTokens": 37, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T06:17:03.190000+00:00 2026/12/06/[$LATEST]eac7cc819e904eb2baf8c5fd20f44291 REPORT RequestId: 4380e4d4-dcb4-454d-8c52-53df08e69a49    Duration: 2486.93 ms    Billed Duration: 2821 ms   Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 333.21 ms
```

- 気づき・疑問：
  - planの結果を貼り付ける際に、sedを実施することを忘れており、後から手動で修正を行った。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：実装
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：<br>
  - 動作
    - 時刻：2026-12-06/15:17:02
    - 使ったモデル：us.amazon.nova-lite-v1:0
    - トークン数："inputTokens": 2, "outputTokens": 35, "totalTokens": 37
    - 実行時間：2821ms
  - 公開範囲<br>
    - 画面のURL：誰でもアクセス可能
    - API：ログインしたユーザのみ
    - サインアップ：事前登録したユーザのみ
    - ログインしないとAPIを利用することができない。(Lambdaが呼ばれない)
  - 構成
     | 役割 | AWSのリソース | 対応するTerraformリソース | 役割の詳細 |
     | :--- | :--- | :--- | :--- |
     | 画面の配信（CDN） | Amazon CloudFront | `aws_cloudfront_distribution.website`<br>`aws_cloudfront_origin_access_control.website`<br>`data.aws_cloudfront_cache_policy.caching_optimized`<br>`data.aws_cloudfront_response_headers_policy.security_headers` | CDN配信の本体、S3への安全なアクセス制御（OAC）、キャッシュとセキュリティヘッダーの設定 |
     | 画面ファイルの保存 | Amazon S3 | `aws_s3_bucket.website`<br>`aws_s3_bucket_cors_configuration.website`<br>`aws_s3_bucket_policy.website`<br>`aws_s3_bucket_public_access_block.website`<br>`aws_s3_object.config_js`<br>`aws_s3_object.frontend["assets/index-CcxwEGk7.css"]`<br>`aws_s3_object.frontend["assets/index-Y9S7VBKr.js"]`<br>`aws_s3_object.index_html`<br>`data.aws_iam_policy_document.website_bucket` | バケット本体、パブリックアクセス遮断、CloudFrontからのみ許可するバケットポリシー、HTML/JS/CSS資産の配置 |
     | 利用者の認証 | Amazon Cognito | `aws_cognito_user_pool.chatbot`<br>`aws_cognito_user_pool_client.chatbot`<br>`aws_cognito_user.allowed[0]`<br>`aws_api_gateway_authorizer.cognito` | ユーザープール、アプリクライアント、事前登録された許可ユーザー、API Gateway側の認証連携（オーソライザー） |
     | API の入口 | Amazon API Gateway | `aws_api_gateway_rest_api.chatbot`<br>`aws_api_gateway_resource.chat`<br>`aws_api_gateway_method.chat_post`<br>`aws_api_gateway_method.options["chat"]`<br>`aws_api_gateway_method.options["root"]`<br>`aws_api_gateway_method_response.options["chat"]`<br>`aws_api_gateway_method_response.options["root"]`<br>`aws_api_gateway_integration.chat_post`<br>`aws_api_gateway_integration.options["chat"]`<br>`aws_api_gateway_integration.options["root"]`<br>`aws_api_gateway_integration_response.options["chat"]`<br>`aws_api_gateway_integration_response.options["root"]`<br>`aws_api_gateway_gateway_response.cors["DEFAULT_4XX"]`<br>`aws_api_gateway_gateway_response.cors["DEFAULT_5XX"]`<br>`aws_api_gateway_deployment.chatbot`<br>`aws_api_gateway_stage.prod`<br>`aws_lambda_permission.api_gateway` | REST API本体、`/chat` パスとPOSTメソッド、ブラウザからの通信を許可するCORS（OPTIONS）設定、エラー時のCORS対応、本番ステージ公開、Lambda呼び出し許可 |
     | アプリの処理 | AWS Lambda（Python） | `aws_lambda_function.chat`<br>`aws_iam_role.chat_lambda`<br>`data.archive_file.chat_lambda`<br>`data.aws_iam_policy_document.lambda_assume_role` | Lambda関数本体、PythonソースコードのZIP化、Lambdaの実行ロールと信頼ポリシー |
     | 回答の生成 | Amazon Bedrock（Amazon Nova Lite） | `aws_iam_role_policy.chat_lambda_bedrock`<br>`data.aws_iam_policy_document.chat_lambda_bedrock` | LambdaからBedrockのモデル（Nova Lite）を呼び出すためのIAM権限ポリシー |
     | ログ | Amazon CloudWatch Logs | `aws_cloudwatch_log_group.chat_lambda`<br>`aws_iam_role_policy_attachment.chat_lambda_basic` | Lambdaのログ保存先となるロググループ本体と、ログ書き込み権限のアタッチ |
     | （共通・環境情報） | AWSアカウント・リージョン | `data.aws_caller_identity.current`<br>`data.aws_region.current` | ポリシーやARNの組み立て時に、現在のAWSアカウントIDやリージョン名を動的に取得するための共通データ |

  - 月額試算<br>
  1か月の質問数は、利用者100人×1日10回×20日=20,000回と仮定。<br>
     - 利用モデル：Amazon Nova Lite（us.amazon.nova-lite-v1:0 / us-east-1 クロスリージョン推論）
     - 入力単価：$0.06 / 100万トークン（1トークンあたり $0.00000006）
     - 出力単価：$0.24 / 100万トークン（1トークンあたり $0.00000024）<br>
  
     1セッションあたり10回の連続会話を想定。実測ログ（新規入力 2 tokens、出力 35 tokens）に基づき、2回目以降は直前までの会話履歴（37 tokens/ターン）が入力に累積するモデル（1〜10回目の平均入力 168.5 tokens、出力 35 tokens）として算出。<br>
     - 月間総入力トークン: 20,000回 × 168.5トークン × $0.00000006 ＝ $0.2022
     - 月間総出力トークン: 20,000回 × 35トークン × $0.00000024 ＝ $0.1680
     - 月額合計：$0.3702（1ドル＝150円換算で約56円）
  
- AI ツールを使った箇所と、自分で確かめた範囲：<br>
  - AIツールを使った箇所：役割とTerraformリソースの対応付け
  - 自分で確かめた範囲：上記以外。ただし、不明点は適宜質問した。
- 気づき・疑問：
  - 機微情報を含んだファイルがgithub上で反映されないようにする方法について

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：terraform.tfvars の model_idを変更。変更管理について知見を得るため
- plan の差分（最後の行と、変わるリソース）：<br>
     ```
     # aws_lambda_function.chat will be updated in-place
     ~ resource "aws_lambda_function" "chat" {
          id                             = "simplechat-chat"
          tags                           = {}
          # (32 unchanged attributes hidden)

          ~ environment {
               ~ variables = {
               ~ "MODEL_ID"                = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"
                    # (1 unchanged element hidden)
               }
          }

          # (3 unchanged blocks hidden)
     }

     Plan: 0 to add, 1 to change, 0 to destroy.

     Changes to Outputs:
     ~ model_id                   = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"
     ```
- 変更の前後の結果（同じ質問での違い）：<br>
  変更後は応答が簡潔になり、出力トークン数が少なくなった。
  - 変更後
     ```
     2026-12-06T08:09:13.384000+00:00 2026/12/06/[$LATEST]d5d03ed8fb8f4a85a9b4697b24341ff9 Using model: us.amazon.nova-micro-v1:0
     2026-12-06T08:09:14.160000+00:00 2026/12/06/[$LATEST]d5d03ed8fb8f4a85a9b4697b24341ff9 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできますか？質問があれば何でも教えてくださいね。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 23, "totalTokens": 25, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
     2026-12-06T08:09:14.162000+00:00 2026/12/06/[$LATEST]d5d03ed8fb8f4a85a9b4697b24341ff9 REPORT RequestId: 50f6e3ad-c6e4-4fa0-ad31-f413d2064e47    Duration: 2516.12 ms    Billed Duration: 2854 ms   Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 337.85 ms
     ```
- 戻し方と、戻した結果：<br>
  terraform.tfvarsを変更し、plan実行後、applyを行った。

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
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。