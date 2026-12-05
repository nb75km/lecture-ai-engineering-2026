# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行： `Plan: 36 to add, 0 to change, 0 to destroy.`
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

- STEP 4 の apply の最後の行： `Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`： `E2WPWOLCY3ZJ2O`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）： `HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-05T23:15:15.381000+00:00 2026/12/05/[$LATEST]e3e0a76a8ed64e67b7a56757970d26bc Using model: us.amazon.nova-lite-v1:0
2026-12-05T23:15:16.128000+00:00 2026/12/05/[$LATEST]e3e0a76a8ed64e67b7a56757970d26bc Bedrock response: {"output": {"message": {"content": [{"text": "Hello! I'm an AI developed to assist with a wide range of tasks, from answering questions to providing detailed explanations and support."}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 9, "outputTokens": 28, "totalTokens": 37, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T23:15:16.141000+00:00 2026/12/05/[$LATEST]e3e0a76a8ed64e67b7a56757970d26bc REPORT RequestId: 07f67500-6825-4497-8739-0a821c5c72b9	Duration: 2501.09 ms	Billed Duration: 2853 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 351.40 ms
```

- 気づき・疑問： CloudFront から画面の HTML を取得できた一方、未認証の POST は API Gateway が 401 で拒否した。画面の公開とチャット API の利用権限は別々に管理されている。 Cognito でログイン後、ブラウザから短い質問を送り、回答が表示された。対応する CloudWatch Logs では Nova Lite の呼び出し、入出力トークン数、Lambda の実行時間を確認した。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか： 実装（基礎も完了）
- やったこと： 初回デプロイと公開範囲を確認し、Bedrock の月額を試算した。続いて Lambda の出力トークン上限のみを変更し、同じ質問で変更前・変更後・復元後の3回を比較した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）： 動作は 2026-12-06 08:15:16 JST に Nova Lite で入力 9／出力 28 トークン、Lambda 実行 2501.09 ms を確認。CloudFront＋S3 は画面配信、Cognito は招待ユーザーの認証、API Gateway は認証付き API、Lambda は Bedrock 推論の呼び出し、CloudWatch Logs は実行記録を担当する。画面は配信されるが、自己登録はできず、未認証の API は 401。月2万回（100人 × 1日10回 × 20日）と仮定し、米国東部（バージニア北部）の標準オンデマンド単価（入力 USD 0.06／出力 USD 0.24、各100万トークンあたり）で計算すると、2万 × (9 × 0.06 ＋ 28 × 0.24) ÷ 100万 = USD 0.1452／月（推論のみ。無料枠・ほかのサービス料金は含まない）。[AWS の料金表](https://aws.amazon.com/bedrock/pricing/)（2026-12-06 確認）。
- AI ツールを使った箇所と、自分で確かめた範囲： AI で差分の確認、再デプロイ、同一条件でのブラウザ試験、ログ取得、復元、解答の記述を行った。受講者本人が AWS SSO とチャットの初回ログインを行った。
- 気づき・疑問： 出力上限を小さくすると出力トークン数を抑えられる一方、回答が途中で止まる。トークン数に加えて終了理由と回答内容も見る必要がある。各条件1回ずつなので、実行時間の差だけから速度改善は判断しない。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由： `simplechat/lambda/index.py` の `inferenceConfig.maxTokens` を `512` から `64` に1か所だけ変更した。長めの回答で出力上限が効くかを確認するため。
- plan の差分（最後の行と、変わるリソース）： `Plan: 0 to add, 1 to change, 0 to destroy.`。`aws_lambda_function.chat` の `source_code_hash` が変わり、その場で更新された。権限、モデル設定、API、画面配信は変更なし。
- 変更の前後の結果（同じ質問での違い）： 会話履歴を空にして同じ質問 `Write exactly 12 numbered tips for learning cloud computing. Make each tip one complete sentence of about 18 words. Do not add an introduction.` を送信した。両方とも入力 31 トークン。変更前は 出力 192 トークン（終了理由 `end_turn`、Lambda 実行 1183.91 ms） で 番号 12 まで表示。変更後は 出力 64 トークン（終了理由 `max_tokens`、Lambda 実行 3158.31 ms） で 番号 4 まで表示、上限で回答が止まり12項目は揃わなかった。
- 戻し方と、戻した結果： `git restore -- simplechat/lambda/index.py` で `512` に戻し、`terraform plan -out=hw-restored.tfplan` と `terraform apply hw-restored.tfplan` を実行した。復元も `Plan: 0 to add, 1 to change, 0 to destroy.` で、Lambda のコードハッシュが変更前と一致した。同じ質問は 出力 192 トークン（終了理由 `end_turn`、Lambda 実行 3728.38 ms） で 番号 12 まで表示。再度の plan は `No changes.`。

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
