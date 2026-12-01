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
      + source_code_hash               = "brxEawySDbKyPxuBaYHMWxOTTst568fAsfmeVyulcu0="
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
- STEP 4 の `cloudfront_distribution_id`：`E31S9XSO3CYL9W`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`（応答本文：`{"message":"Unauthorized"}`）
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-01T02:53:50.322000+00:00 2026/12/01/[$LATEST]1451d1fafa174c81bae4544a0e886663 Using model: us.amazon.nova-lite-v1:0
2026-12-01T02:53:51.254000+00:00 2026/12/01/[$LATEST]1451d1fafa174c81bae4544a0e886663 Bedrock response: {"output": {"message": {"content": [{"text": "Terraformの`plan`は、設定変更を事前に表示するコマンドで、何が変更されるかを示します。`apply`は、実際の変更をインフラに適用するコマンドで、変更を実行します。つまり、`plan`は準備段階で、`apply`は実行段階です。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 19, "outputTokens": 76, "totalTokens": 95, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-01T02:53:51.263000+00:00 2026/12/01/[$LATEST]1451d1fafa174c81bae4544a0e886663 REPORT RequestId: f934f766-ee74-4c33-850d-8c1ae6fca2a0	Duration: 2636.53 ms	Billed Duration: 2962 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 325.32 ms
```

- 気づき・疑問：
  - `terraform plan -out=day7.tfplan` で実行計画をファイルに固定し、実行先アカウント（`allowed_account_ids`）・増減件数（36 add のみ）・IAM ポリシー（`bedrock:InvokeModel` / `bedrock:InvokeModelWithResponseStream` と共有ロール用 `sts:AssumeRole` のみ）を事前に確認してから `terraform apply day7.tfplan` に渡す運用により、想定外の変更や別アカウントへの誤適用を防げることを体感した。
  - ログイン前の API 呼び出しが API Gateway の Cognito Authorizer で `401 Unauthorized` として遮断され、Lambda が一切起動されない（ログにも出ない）ため、不正アクセスによる不要な Lambda / Bedrock 課金も防げる設計になっていることが分かった。
  - ローカルの macOS 環境（標準 `/bin/bash` 3.2）で `delete-state-bucket.sh` を実行した際、`$(aws ... --query "{Objects: ...}")` のネスト引用符で Bash 3.2 特有の構文解釈エラーが出たため、S3 バージョン削除を `aws s3api` で分離実行してからスクリプトを完了させた（Codespaces の Bash 5.x との違いに気づいた）。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：実装（基礎・実装を完了）
- やったこと：
  1. **基礎**：AWS SSO ログイン・Bedrock 疎通確認（自アカウントで直接応答成功）・state 用 S3 バケット作成・フロントエンドビルド・Terraform `plan` / `apply`（36 リソース作成）・公開 URL での Cognito ログインおよび初回質問の動作確認・未認証 `curl` 401 確認・CloudWatch Logs 取得・`terraform state list` による構成整理・Amazon Bedrock 公式料金に基づく月額試算を実施した。
  2. **実装**：`simplechat/terraform/terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` から `us.amazon.nova-micro-v1:0` へ変更し、`terraform plan -out=day7-impl.tfplan` で `aws_lambda_function.chat` の環境変数 `MODEL_ID` のみが `update in-place` になることを確認してから再デプロイした。会話をクリアして同一質問を送信し、応答内容・トークン数・実行時間・単価を比較したあと、`model_id` を元の `us.amazon.nova-lite-v1:0` に戻して `plan` / `apply` で復元を確認した。
  3. **片付け**：`terraform plan -destroy` で 36 リソース削除を確認後、`terraform destroy` と state 用 S3 バケット削除を実行し、AWS CLI で S3・CloudFront・Lambda・API Gateway・Cognito・CloudWatch Logs に残存リソースがないことを確認した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - **動作（STEP 5 ログで確認した内容）**：
    - 実行時刻：`2026-12-01T02:53:50.322Z`〜`02:53:51.263Z`（JST `11:53:50`〜`11:53:51`）
    - 使用モデル：`us.amazon.nova-lite-v1:0`（自アカウントの Bedrock を直接呼び出し、共有ロール切替なし）
    - トークン数：`inputTokens = 19`、`outputTokens = 76`、`totalTokens = 95`（`stopReason = end_turn`）
    - Lambda 実行時間・メモリ：`Duration = 2636.53 ms`（コールドスタート `Init Duration = 325.32 ms`、`Billed Duration = 2962 ms`、`Max Memory Used = 90 MB / 128 MB`）。Bedrock 呼出〜応答は約 932 ms。
  - **公開範囲**：
    - **画面 URL（CloudFront）**：URL を知っていればブラウザでログイン画面自体は開ける（S3 バケット自体はパブリックアクセス禁止で、CloudFront OAC 経由のみ配信）。
    - **サインアップ**：Cognito でセルフサインアップを無効化しており、画面に Create Account タブがない。Terraform の `allowed_emails` に登録したユーザーだけがログイン可能。
    - **チャット API（API Gateway `POST /chat`）**：Cognito Authorizer で ID トークンを検証しており、未ログイン（Authorization ヘッダーなし）のリクエストは API Gateway で `HTTP/2 401 {"message":"Unauthorized"}` として拒否され、Lambda や Bedrock には到達しない。
    - **ログインしないとできないこと**：チャット画面の利用、API 呼び出し（Bedrock による回答生成）。
  - **構成（`terraform state list`：管理リソース 36 件＋data ソース 8 件と各役割の対応）**：

    | 役割 | AWS サービス | `terraform state list` 上の主なリソース |
    |---|---|---|
    | 画面の配信（CDN） | Amazon CloudFront | `aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website` |
    | 画面ファイルの保存 | Amazon S3 | `aws_s3_bucket.website`、`aws_s3_bucket_public_access_block.website`、`aws_s3_bucket_policy.website`、`aws_s3_bucket_cors_configuration.website`、`aws_s3_object.index_html`、`aws_s3_object.config_js`、`aws_s3_object.frontend["assets/index-*.css" / ".js"]` |
    | 利用者の認証 | Amazon Cognito | `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]` |
    | API の入口 | Amazon API Gateway | `aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_resource.chat`、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_method.chat_post`、`aws_api_gateway_integration.chat_post`、`aws_api_gateway_method/integration/response.options["root"|"chat"]`、`aws_api_gateway_gateway_response.cors["DEFAULT_4XX"|"DEFAULT_5XX"]`、`aws_api_gateway_deployment.chatbot`、`aws_api_gateway_stage.prod` |
    | アプリの処理・権限 | AWS Lambda / IAM | `aws_lambda_function.chat`、`aws_lambda_permission.api_gateway`、`aws_iam_role.chat_lambda`、`aws_iam_role_policy.chat_lambda_bedrock`、`aws_iam_role_policy_attachment.chat_lambda_basic` |
    | 回答の生成 | Amazon Bedrock | Lambda 環境変数 `MODEL_ID`（`us.amazon.nova-lite-v1:0`）＋ `aws_iam_role_policy.chat_lambda_bedrock` による呼び出し |
    | ログ | Amazon CloudWatch Logs | `aws_cloudwatch_log_group.chat_lambda`（保持期間 7 日） |

  - **月額試算（無料利用枠を引く前の金額）**：
    - 対象モデル・料金（Amazon Bedrock 公式料金、`us-east-1` オンデマンド）：
      - `us.amazon.nova-lite-v1:0`：入力 `$0.06 / 100万トークン`（`$0.00006 / 1,000`）、出力 `$0.24 / 100万トークン`（`$0.00024 / 1,000`）
    - 利用量の前提：利用者 100 人 × 1 日 10 回 × 20 営業日 = **20,000 回/月**
    - **試算 A（STEP 5 実測値そのまま：入力 19 tokens / 出力 76 tokens・単発質問）**：
      - 入力：`20,000 × 19 × ($0.06 / 1,000,000) = $0.0228`
      - 出力：`20,000 × 76 × ($0.24 / 1,000,000) = $0.3648`
      - **推論の月額合計：`$0.3876 / 月`（約 `$0.39 / 月`、150 円/ドル換算で約 58 円/月）**
    - **試算 B（複数ターンの会話履歴を含めた現実的想定：平均入力 500 tokens / 平均出力 150 tokens）**：
      - 入力：`20,000 × 500 × ($0.06 / 1,000,000) = $0.60`
      - 出力：`20,000 × 150 × ($0.24 / 1,000,000) = $0.72`
      - **推論の月額合計：`$1.32 / 月`（約 198 円/月）**
    - 周辺サービス（無料枠適用前の概算、月 20,000 回）：API Gateway（REST）約 `$0.07`（`$3.50 / 100万リクエスト`）、Lambda（128MB × 3秒 = 7,500 GB秒）約 `$0.13`、ほか CloudFront・S3・CloudWatch Logs・Cognito（MAU 100）を合わせても月額 `$1` 未満。なお実運用では Lambda（月 100 万リクエスト・40 万 GB秒）・CloudFront（月 1TB 転送）・Cognito（月 10,000 MAU）等の無料利用枠が適用されるが、会話が長くなると入力トークンが累積して Bedrock 推論費用が支配的になる点に注意が必要。
- AI ツールを使った箇所と、自分で確かめた範囲：
  - **AI ツールを使った箇所**：前準備のコマンド実行、`terraform` の `init`/`fmt`/`validate`/`plan`/`apply`/`destroy` 実行、CloudWatch Logs 取得、AWS Bedrock 料金調査と月額試算・解答文面の整理。
  - **自分で確かめた範囲**：AWS SSO のブラウザ認証・ログイン実行、Gmail に届いた Cognito 招待メールからの仮パスワード確認、公開 URL でのサインイン・パスワード設定、変更前（Nova Lite）と変更後（Nova Micro）それぞれでの同一質問送信と画面表示の確認、および plan 差分・機密情報マスク・片付け完了の確認。
- 気づき・疑問：
  - 推論単価では Nova Micro が Nova Lite より約 41.7% 安く、テキスト中心のチャットアプリでは `terraform.tfvars` の 1 行変更・7 秒の in-place 更新だけでコストを大幅に下げられるのが強みだと実感した。
  - 一方で、出力トークン数や会話履歴の積み上がり次第でコストもレイテンシも変動するため、実運用では `maxTokens` や送信する履歴ターン数の上限設計が重要になる。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
  - 変更箇所：`simplechat/terraform/terraform.tfvars` の `model_id` を `"us.amazon.nova-lite-v1:0"` から `"us.amazon.nova-micro-v1:0"` に変更。
  - 変更理由：テキストのみのチャット用途において、マルチモーダル対応の Nova Lite（入力 `$0.06` / 出力 `$0.24` per 1M tokens）からテキスト特化・低価格な Nova Micro（入力 `$0.035` / 出力 `$0.14` per 1M tokens、約 41.7% 減）へ切り替えた際の Terraform の差分範囲（Lambda の環境変数のみの安全な in-place 更新か）と、同一質問に対する回答品質・トークン数・応答時間の違いを検証するため。なお Nova 系列同士のため、`index.py` のリクエスト形式や IAM ポリシーの変更は不要であることを事前に確認した。
- plan の差分（最後の行と、変わるリソース）：
  - 最後の行：`Plan: 0 to add, 1 to change, 0 to destroy.`
  - 変わるリソース：`aws_lambda_function.chat` の環境変数 `MODEL_ID` のみ `update in-place`（削除・置き換えなし、出力 `model_id` も更新）。

```text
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

  - apply 結果：`Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`（7 秒で完了、`terraform output -raw model_id` = `us.amazon.nova-micro-v1:0`）
- 変更の前後の結果（同じ質問での違い）：
  - 同一質問（「会話をクリア」後に送信）：`Terraformのplanとapplyの違いを3行で簡潔に教えてください。`
  - **比較表**：

    | 項目 | 変更前（`us.amazon.nova-lite-v1:0`） | 変更後（`us.amazon.nova-micro-v1:0`） |
    |---|---|---|
    | 回答スタイル | 3文の連続した段落テキスト | 導入1文＋箇条書き3行 |
    | `inputTokens` / `outputTokens` / `totalTokens` | `19` / `76` / `95` | `19` / `86` / `105` |
    | Lambda `Duration`（`Init Duration`） | `2636.53 ms`（`325.32 ms`） | `2871.61 ms`（`333.88 ms`） |
    | `Billed Duration` / `Max Memory Used` | `2962 ms` / `90 MB` | `3206 ms` / `90 MB` |
    | Bedrock 呼出〜応答の所要時間（ログ時刻差） | 約 `932 ms` | 約 `947 ms` |
    | 1回あたり推論コスト（`us-east-1` オンデマンド） | `$0.00001938`（2万回で約 `$0.39`） | `$0.00001271`（2万回で約 `$0.25`、約 34.4% 減） |

  - **回答内容の違い**：
    - 変更前（Nova Lite）：「Terraformの`plan`は、設定変更を事前に表示するコマンドで、何が変更されるかを示します。`apply`は、実際の変更をインフラに適用するコマンドで、変更を実行します。つまり、`plan`は準備段階で、`apply`は実行段階です。」
    - 変更後（Nova Micro）：導入文＋箇条書き3行（「`plan`は変更をシミュレートし、変更内容を表示します。」「`apply`は`plan`で示された変更を実行します。」「つまり、`plan`は変更をプレビューし、`apply`は変更を実際に適用します。」）と構造化されて出力された。
  - **Nova Micro の Lambda ログ**：

```text
2026-12-01T02:56:29.359000+00:00 2026/12/01/[$LATEST]28c587bad7b0448a80c6c494e5284400 Using model: us.amazon.nova-micro-v1:0
2026-12-01T02:56:30.306000+00:00 2026/12/01/[$LATEST]28c587bad7b0448a80c6c494e5284400 Bedrock response: {"output": {"message": {"content": [{"text": "Terraformの`plan`と`apply`は、リソースの変更を管理する2つのコマンドです。\n\n- `plan`は変更をシミュレートし、変更内容を表示します。\n- `apply`は`plan`で示された変更を実行します。\n- つまり、`plan`は変更をプレビューし、`apply`は変更を実際に適用します。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 19, "outputTokens": 86, "totalTokens": 105, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-01T02:56:30.320000+00:00 2026/12/01/[$LATEST]28c587bad7b0448a80c6c494e5284400 REPORT RequestId: 15cdb7cb-7fbe-48d0-a0d2-c7a1f3830a0f	Duration: 2871.61 ms	Billed Duration: 3206 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 333.88 ms
```

  - **考察**：どちらも質問に対して正確な回答を返した。Nova Micro は箇条書きで丁寧に出力した分だけ出力トークンが +10 増え、また環境変数更新直後のコールドスタートも重なったため実行時間はほぼ同等（+235 ms）だったが、トークン単価が約 4 割安いため実測トークン換算でもコストを約 34% 削減できることを確認した。
- 戻し方と、戻した結果：
  - 戻し方：`terraform.tfvars` は Git 管理外のため、手で `model_id = "us.amazon.nova-lite-v1:0"` に戻したうえで、`terraform plan -out=day7-revert.tfplan` と `terraform apply day7-revert.tfplan` を実行した。
  - 戻した結果：plan は `Plan: 0 to add, 1 to change, 0 to destroy.`（`aws_lambda_function.chat` の `MODEL_ID` が `"us.amazon.nova-micro-v1:0" -> "us.amazon.nova-lite-v1:0"` のみ変更）、apply は `Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`（7 秒）で完了し、`terraform output -raw model_id` が `us.amazon.nova-lite-v1:0` に戻ったことを確認した。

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

- 片付けの状況：済
- `terraform destroy` の最後の行：`Destroy complete! Resources: 36 destroyed.`
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`（削除後、AWS CLI で S3・CloudFront・Lambda・API Gateway・Cognito・CloudWatch Logs のすべてに残存リソースがないことを確認済み）
