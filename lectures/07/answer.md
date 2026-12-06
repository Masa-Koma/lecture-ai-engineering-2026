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
- STEP 4 の `cloudfront_distribution_id`：`EMTZHRES26ONE`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T09:38:04.034000+00:00 2026/12/06/[$LATEST]d9a57f4090204a1b8b8ea43058bff545 Using model: us.amazon.nova-lite-v1:0
2026-12-06T09:38:05.053000+00:00 2026/12/06/[$LATEST]d9a57f4090204a1b8b8ea43058bff545 Bedrock response: {"output": {"message": {"content": [{"text": "昔、ある村に年頃の息子がいない老夫婦がいました。ある日、村人に恵まれない生活を相談され、夫婦は近くの山に祈りを捧げます。すると、山から桃が転がってきて、夫婦は中から赤ん坊を見つけ、桃太郎と名付けて育てました。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 11, "outputTokens": 81, "totalTokens": 92, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T09:38:05.055000+00:00 2026/12/06/[$LATEST]d9a57f4090204a1b8b8ea43058bff545 REPORT RequestId: 0657cb61-45d7-42a4-b575-cb8a7db4d0bc     Duration: 2839.43 ms     Billed Duration: 3177 ms        Memory Size: 128 MB     Max Memory Used: 90 MB   Init Duration: 337.28 ms
```

- 気づき・疑問：Terraform で `plan` を確認してから `apply` することで、36 個の AWS リソースを安全かつ一括で構築できた。軽量モデル（Nova Lite）では桃太郎のあらすじで「山から桃が転がってくる」など事実と異なる生成（ハルシネーション）が起きる点も確認できた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：配布されたチャットアプリを Terraform で AWS（us-east-1）に初回デプロイし、Cognito 認証・チャット応答・未認証時の 401 エラー・CloudWatch Logs・月額コスト試算を確認した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - **動作**：2026-12-06 09:38:04〜09:38:05 UTC（JST 18:38）にブラウザから「桃太郎の話を3行で教えて」と送信し、応答を確認。使用モデルは `us.amazon.nova-lite-v1:0`、トークン数は入力 11 / 出力 81（計 92）、Lambda 実行時間は `Duration: 2839.43 ms`（初回起動の `Init Duration: 337.28 ms` を含む `Billed Duration: 3177 ms`、最大メモリ使用量 `90 MB / 128 MB`）。
  - **公開範囲**：画面の URL 自体は CloudFront で公開されているが、画面上にサインアップ（Create Account）機能はなく、`terraform.tfvars` の `allowed_emails` に登録されたユーザーのみ Cognito でログインできる。未ログイン状態で API を直接呼び出すと API Gateway が Cognito トークン検証で `HTTP/2 401`（Unauthorized）を返し、Lambda は実行されない。
  - **構成**：画面配信（CDN）＝`aws_cloudfront_distribution.website`、画面ファイル保存＝`aws_s3_bucket.website`・`aws_s3_object.*`、利用者認証＝`aws_cognito_user_pool.*`・`aws_cognito_user.*`、API の入口＝`aws_api_gateway_rest_api.*`・`aws_api_gateway_authorizer.*`、アプリ処理＝`aws_lambda_function.chat`、回答生成＝Amazon Bedrock（`aws_iam_role_policy.chat_lambda_bedrock` で権限付与）、ログ＝`aws_cloudwatch_log_group.*`（および state 保存用の S3 バケット）。
  - **月額試算（推論費用）**：
    - 前提：利用者 100 人 × 1 日 10 回 × 20 日 ＝ 月 20,000 回、1 回あたり入力 11 トークン・出力 81 トークン（実測値）と仮定（月間：入力 220,000 トークン = 0.22M、出力 1,620,000 トークン = 1.62M）。
    - 単価（Amazon Nova Lite、米国・Standard 従量料金）：入力 $0.06 / 100 万トークン、出力 $0.24 / 100 万トークン。
    - 計算：$0.22 \times 0.06 + 1.62 \times 0.24 = 0.0132 + 0.3888 = \$0.402$/月（約 $0.40/月）。※実際の運用では会話履歴が蓄積して入力トークンが増えるほか、Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の利用料も別途かかる（無料利用枠を引く前の試算）。
- AI ツールを使った箇所と、自分で確かめた範囲：
  - AI ツールを使った箇所：手順の解説、エラー（コンテナ再ビルド、リージョン未設定、パスワード変更のタイムアウト等）の対処確認、月額試算と記録文の整理。
  - 自分で確かめた範囲：AWS SSO ログインとアカウント・ロール確認、Terraform の `plan`/`apply` 実行と 36 リソース作成の確認、ブラウザでのログイン・質問応答、`curl` による 401 確認、CloudWatch Logs の実測値確認。
- 気づき・疑問：API Gateway で Cognito 認証を挟むことで、未認証リクエストが Lambda に届く前に遮断され、不要な実行課金や Bedrock 呼び出しを防げる仕組みがよく分かった。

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

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済
- `terraform destroy` の最後の行：`Destroy complete! Resources: 36 destroyed.`
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット <バケット名のアカウントID部分だけ <ACCOUNT_ID> に置き換えたもの> を削除しました。`