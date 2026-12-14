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

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：E282YTP40BY9XQ
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-07T05:29:44.601000+00:00 2026/12/07/[$LATEST]0ed1ba7e95334986b3f49764433f119e Using model: us.amazon.nova-lite-v1:0
2026-12-07T05:29:45.492000+00:00 2026/12/07/[$LATEST]0ed1ba7e95334986b3f49764433f119e Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどのようなお手伝いができますか？何か質問や話したいことがありますか？日本についてのお話や、気になっていること、趣味のことなど、何でも気軽に話してくださいね。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 48, "totalTokens": 50, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T05:29:45.502000+00:00 2026/12/07/[$LATEST]0ed1ba7e95334986b3f49764433f119e REPORT RequestId: cc572af2-14c6-4f0c-873f-1e0f0490f33a    Duration: 2677.57 ms        Billed Duration: 3032 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 353.77 ms
```

- 気づき・疑問：
  - `terraform plan` は何も作らず、`apply` に保存した計画（`day7.tfplan`）を渡すと、確認した内容だけが作られると分かった。`terraform show` は、`day7.tfplan` があるディレクトリ（`simplechat/terraform`）で実行しないと「no such file」になった。
  - `terraform.tfvars` に `allowed_account_ids` を入れ忘れていた。入れないと、別のアカウントで誤って実行しても Terraform が止まらないので、plan の前に確認することが大事だと思った。
  - ログイン前の API は 401 になり、Lambda のログには何も出なかった。認証は Lambda の手前の API Gateway（Cognito）で行われていると分かった。
  - ログの `usage` は、入力 2 トークン・出力 48 トークンだった。`REPORT` の `Duration` は約 2.7 秒で、`Init Duration`（約 0.35 秒）が含まれていたので、初回呼び出し（コールドスタート）の値だと思う。月額試算では、会話が続くと入力が増えることを考える必要がある。
  - 疑問：Codespaces を止めても AWS の料金は止まらないので、片付け（`terraform destroy`）を忘れないようにしたい。使わない間の CloudFront や Lambda の料金が、実際にどのくらいかかるのか知りたい。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎（実装以降は未着手）
- やったこと：演習の STEP 1〜5 でチャットアプリを AWS にデプロイし、画面ログイン・回答・401・Lambda ログを確認した。そのうえで、基礎の4項目（動作・公開範囲・構成・月額試算）を記録した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

  - 動作：Lambda のログ（2026-12-07 05:29 UTC 台）で、使用モデルは `us.amazon.nova-lite-v1:0`、`stopReason` は `end_turn`、`usage` は入力 2・出力 48・合計 50 トークンだった。`REPORT` は `Duration` 2677.57 ms、`Billed Duration` 3032 ms、`Max Memory Used` 90 MB（メモリ 128 MB）、`Init Duration` 353.77 ms で、コールドスタートの呼び出しだった。ログイン前の API は 401 で、Lambda のログには出なかった。
  - 公開範囲：
    - 画面（CloudFront の URL）：HTTPS で誰でも開ける。ただし URL は公開していない。S3 バケットは `block_public_acls` などで直接の公開を禁止していて、CloudFront 経由（OAC）でだけ配信される。
    - API（`POST /chat`）：API Gateway の Cognito オーソライザー（`COGNITO_USER_POOLS`）で保護され、トークンがなければ 401 になる。認証なしなのは CORS 用の `OPTIONS` だけ。
    - サインアップ：Cognito は `allow_admin_create_user_only = true` で、画面からの登録はできない。ログインできるのは `allowed_emails` に書いたアドレス（1 人）だけ。
    - Lambda の権限：Bedrock の `InvokeModel` と `InvokeModelWithResponseStream`（と共有 Bedrock のロールを引き受ける `sts:AssumeRole`）だけ。
    - ログインしないとできないこと：チャット API の呼び出し（＝Bedrock の利用）。
  - 構成（`terraform state list` から。`data.` を除いた 36 個）：
    - 画面の配信（CDN）：`aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website`
    - 画面ファイルの保存：`aws_s3_bucket.website` と、`aws_s3_bucket_policy`・`aws_s3_bucket_public_access_block`・`aws_s3_bucket_cors_configuration`・`aws_s3_object`（`config_js`・`index_html`・`frontend`×2）
    - 利用者の認証：`aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed`
    - API の入口：`aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_resource.chat`、`aws_api_gateway_method`（`chat_post`・`options`×2）、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_integration`、`aws_api_gateway_deployment.chatbot`、`aws_api_gateway_stage.prod` ほか
    - アプリの処理：`aws_lambda_function.chat`、`aws_lambda_permission.api_gateway`、`aws_iam_role.chat_lambda`、`aws_iam_role_policy.chat_lambda_bedrock`、`aws_iam_role_policy_attachment.chat_lambda_basic`
    - 回答の生成：Bedrock のリソースは Terraform では作らない。Lambda の環境変数 `MODEL_ID` と IAM 権限で呼び出す。
    - ログ：`aws_cloudwatch_log_group.chat_lambda`
  - 月額試算（推論。無料利用枠を引く前。1 か月 20,000 回の質問を仮定。利用者 100 人 × 1 日 10 回 × 20 日）：
    - 単価（講義資料 p.95・p.98 の値。Amazon Nova Lite、米国内、Standard 従量）：入力 $0.06・出力 $0.24 / 100 万トークン。提出前に、Bedrock の料金ページで最新の値を確認する。
    - ① 実測の usage で計算：入力 2 トークン、出力 48 トークン / 回 → 入力 0.04M、出力 0.96M トークン。0.04 × 0.06 + 0.96 × 0.24 = $0.0024 + $0.2304 ≒ **$0.23 / 月**。ただし 1 回目の短い質問（`Hello`）の値なので、下限に近い。
    - ② 講義資料の仮定で計算：入力 2,000、出力 500 トークン / 回 → 入力 40M、出力 10M トークン。40 × 0.06 + 10 × 0.24 = **$4.80 / 月**。会話が続くと履歴が入力に含まれるので、実際は①と②の間か、②より大きくなりうる。
    - 推論以外（概算。単価は料金ページで未確認）：Lambda は 20,000 回 × 約 2.7 秒 × 0.125 GB ≒ 6,750 GB 秒で、1 ドル未満の見込み。API Gateway・CloudFront・S3・CloudWatch Logs・Cognito も、この規模では少額の見込み。無料利用枠の条件も別に確認する。
- AI ツールを使った箇所と、自分で確かめた範囲：Claude Code（AI ツール）に、`terraform plan` の実行、`answer.md` の下書き、公開範囲・構成の整理を手伝ってもらった。自分で確かめたのは、ログイン・回答・401 の動作と、Lambda のログの内容。月額試算の単価は講義資料の値で、公式の料金ページはこれから確認する。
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

- 片付けの状況：済（演習の1週間後の 2026-12-14 に実施。宿題の基礎まで終えたあと、片付けが遅れて1週間リソースを残していた。実装・発展1・発展2 は未着手のまま片付けた）
- `terraform destroy` の最後の行：`Destroy complete! Resources: 36 destroyed.`
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`（削除後に `head-bucket` が 404 になることも確認。あわせて Lambda・API Gateway・Cognito・CloudFront・S3・ログが 0 件であることも CLI で確認した）
