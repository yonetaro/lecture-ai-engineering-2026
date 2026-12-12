# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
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
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::258632448847:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }

```

- STEP 4 の apply の最後の行：website_bucket_name = "simplechat-web-1abe6f664970fa735e9d756c10"
- STEP 4 の `cloudfront_distribution_id`："E3RNVYAL3EPVRN"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```
2026-12-05T07:43:06.198000+00:00 2026/12/05/[$LATEST]dcb03ba822204daca0cacecdaec34376 Using model: us.amazon.nova-lite-v1:0
2026-12-05T07:43:07.051000+00:00 2026/12/05/[$LATEST]dcb03ba822204daca0cacecdaec34376 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなお手伝いができますか？何か質問や話したいことがありますか？日本語でお話しするのを楽しみにしていますよ！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 33, "totalTokens": 35, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T07:43:07.053000+00:00 2026/12/05/[$LATEST]dcb03ba822204daca0cacecdaec34376 REPORT RequestId: db8149fd-2e3f-4423-b575-b86dd2b9ef07     Duration: 2425.22 ms    Billed Duration: 2693 ms        Memory Size: 128 MB     Max Memory Used: 90 MB   Init Duration: 267.53 ms

```

- 気づき・疑問：Problemの記述からPlanの最後の行は「Plan: 36 to add, 0 to change, 0 to destroy.」を指していると考えたが、実際のコンソール上は「+ website_bucket_name        = (known after apply)」のように見える。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装 / 発展1 / 発展2
- やったこと：別ブラウザでログインしてチャットし、元のブラウザで別の質問をしたが、会話履歴が無いので、特に競合したりはなかった。同じ質問をしたが、回答結果は前回とは異なっていた。リクエストIDは画面に出ていないので、時刻とメッセージ手がかりにAWS Consoleでログを確認。直近4回のログでは1回あたり平均で入力35.25トークン、出力42.75トークン、Lambdaの課金時間1.81秒（128 MB）で、AWS公式単価（Nova Liteは100万トークンあたり入力$0.06・出力$0.24、Lambdaは$0.0000166667/GB秒＋100万回あたり$0.20、API Gatewayは100万回あたり$3.50）を当てはめると、1日20回（月600回）の利用で、画面配信やログ保存も含めて無料枠適用前に**月$0.016〜$0.019（約2.5〜2.8円、うちBedrockは約$0.0074）**と見積もた。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：実装まで
- AI ツールを使った箇所と、自分で確かめた範囲：コード修正とデプロイはAI活用。画面での動作確認は自身で実施。
- 気づき・疑問：

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：エンターキーを押すと漢字かな変換のためのものでもメッセージが送信されてしまい、非常に使いにくいので、送信ボタンでのみメッセージを送信するように変更
- plan の差分（最後の行と、変わるリソース）：Terraform Plan では、変更後の JavaScript ファイル assets/index-D1XnsE5s.js の追加、古い assets/index-Y9S7VBKr.js の削除、index.html の更新。合計で1追加・1変更・1削除です。
- 変更の前後の結果（同じ質問での違い）：漢字かな変換の確定のエンターキーでメッセージが送信されなくなり、日本語での質問が行いやすくなった。
- 戻し方と、戻した結果：git restoreでソースコードを戻して、再デプロイ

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
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-258632448847-us-east-1 を削除しました。
