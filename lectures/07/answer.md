# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行： Plan: 36 to add, 0 to change, 0 to destroy.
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
```

- STEP 4 の apply の最後の行： Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`： 作成を確認（公開提出物では識別子を省略）
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）： HTTP 401 Unauthorized
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
Using model: us.amazon.nova-lite-v1:0
Bedrock response: usage inputTokens=14, outputTokens=48
REPORT: Duration=2573.14 ms, Max Memory Used=90 MB
```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか： 発展1
- やったこと： 講座用の Student ロールで Terraform の実行先を確認し、初回デプロイを行った。初回パスワードを設定し、ログイン後に「水平スケーリングを日本語で一文で説明してください。」と質問して回答を確認した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）： CloudFront が非公開 S3 の画面を配信する。Cognito が利用者を認証し、API Gateway が認証を検証して Lambda を呼び出す。Lambda が Bedrock の Amazon Nova Lite を呼び、CloudWatch Logs に実行を記録する。未認証の POST は HTTP 401。単発の実測値は入力14・出力48トークン。毎月1,000問、各問が同じトークン数と仮定し、AWS公表例の入力 USD 0.06・出力 USD 0.24／100万トークンで試算すると、推論は月額 USD 0.01236。会話履歴による増分と他AWSサービスの費用は別途。単価出典 https://aws.amazon.com/blogs/migration-and-modernization/migrate-your-ai-workloads-to-amazon-bedrock-with-aws-transform/
- AI ツールを使った箇所と、自分で確かめた範囲： ChatGPT が Codespaces の操作、Terraform の計画検証、API とログの確認、試算・記録を補助した。利用者本人が AWS SSO を承認し、Cognito の初回パスワードを設定した。
- 気づき・疑問：

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由： Nova Lite の出力上限を512から24トークンに変更し、同じ質問で回答切れが起きるかを確かめた。
- plan の差分（最後の行と、変わるリソース）： Plan: 0 to add, 1 to change, 0 to destroy. 変更対象は aws_lambda_function.chat のコード。
- 変更の前後の結果（同じ質問での違い）： 基礎では48出力トークンで完結。変更後は画面に「水平スケーリングとは、システムの処理能力を増やすために、追加のコンピューターやサーバーを」と表示され、文が途中で切れた。
- 戻し方と、戻した結果： ソースの上限を512に戻して再計画・再適用する。発展1のデプロイで512に戻し、同じ質問に対して文末まで回答が返ることを確認した。

### 発展1 の記録

- 接続先：Gemini Developer API の `gemini-3.5-flash-lite`。
- 直接試験：Codespaces から `generateContent` を呼び出して応答を確認。入力14・出力28トークン。
- API仕様：`x-goog-api-key` で認証し、Bedrockの `messages/content` を Gemini の `contents/parts` に変換。履歴の `assistant` は送信時だけ `model` に変換し、`candidates[].content.parts` から本文を取得する。
- 認証情報：月額の保管料を避けるため、AWS Systems Manager Parameter Store の標準 `SecureString` を採用。Terraformにはパラメータ名のみを渡し、Lambdaの `ssm:GetParameter` は該当する1件に限定した。
- 初回の計画確認で Bedrock ポリシーも更新されると予測したが、実際の差分は IAM ポリシーの追加と Lambda の更新だけだった。計画の対象と権限を照合してから適用した。計画・適用結果はいずれも追加1、更新1、削除0。
- 公開版を再検証：ログイン後に基礎・実装と同じ質問を送り、「サーバーの台数を増やすことでシステム全体の処理能力や耐障害性を向上させる手法です。」と回答。CloudWatch は `finishReason=STOP`、入力14・出力20トークン。テスト中に Gemini API の応答エラーは観測されなかった。
- 参考：[Gemini API](https://ai.google.dev/gemini-api/docs)・[AWS Parameter Store の料金](https://aws.amazon.com/systems-manager/pricing/)。
- 片付け時は、アプリのAWSリソースと状態保存バケットに加え、Terraformの管理外で作成した標準パラメータも削除する。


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

- 片付けの状況： 後で行う（提出後、AWS環境の追加利用の有無を確認して実施予定）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
