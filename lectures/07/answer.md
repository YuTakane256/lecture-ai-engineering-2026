# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック：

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
- STEP 4 の `cloudfront_distribution_id`：`E27KQFNZLVADPU`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ：

```text
2026-12-13T16:05:06.034000+00:00 2026/12/13/[$LATEST]2affd9f05be24a57b46d703d9a32f749 Using model: us.amazon.nova-lite-v1:0
2026-12-13T16:05:09.412000+00:00 2026/12/13/[$LATEST]2affd9f05be24a57b46d703d9a32f749 Bedrock response: {"output": {"message": {"content": [{"text": "Terraform は、クラウドサービスやオンプレミスのインフラを自動化するためのツールです。開発者やシステム管理者が一貫したコードでインフラストラクチャを記述し、管理できるように設計されています。Terraformは、インフラを「コードとして扱う」ことで、変更の追跡、レビュー、自動化が可能になります。\n\n**メリット**\n\n1. **自動化と一貫性**: コードベースとしてインフラを管理することで、変更の追跡が容易になり、一貫性のある環境を構築できます。チーム間での協調作業もスムーズになります。\n\n2. **クラウドサービスとの互換性**: 主要なクラウドサービス（AWS、Azure、Google Cloudなど）との互換性があり、多様なクラウド環境でのインフラ管理をサポートします。\n\n3. **再現性**: 同じ Terraform コードを使用して環境を再現できるため、開発、ステージング、本番環境の整合性が保たれます。\n\n4. **モジュール化**: コードを再利用可能なモジュールに分割できるため、大規模なインフラストラクチャの管理が容易になります。\n\n**注意点**\n\n1. **学習曲線**: Terraform の概念やコマンドに慣れるまでには時間がかかる場合があります。特に初心者にとっては、ドキュメントやチュートリアルを十分に活用することが重要です。\n\n2. **変更の扱い**: インフラの変更は実行環境に直接影響を与えるため、慎重に管理する必要があります。破壊的な変更を避けるため、計画とレビュープロセスを確実に実施することが大切です。\n\n3. **依存関係の管理**: インフラリソース間の依存関係を正確に管理しないと、デプロイメントに失敗する可能性があります。依存関係を明確に定義し、適切にオーケストレーションすることが重要です。\n\nTerraform はインフラ管理の効率化に大きな効果をもたらしますが、その強力な機能を最大限に活用するには、適切な知識と経験が必要です。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 24, "outputTokens": 460, "totalTokens": 484, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-13T16:05:09.414000+00:00 2026/12/13/[$LATEST]2affd9f05be24a57b46d703d9a32f749 REPORT RequestId: 83295833-1b51-43ce-b2c9-6a765704d466        Duration: 5197.83 ms    Billed Duration: 5535 ms    Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 336.67 ms
```

- 気づき・疑問：

これまでは主にPythonのプログラムからAPIを呼び出していたが、今回は認証や画面の配信、バックエンドの実行など、それぞれの役割を持つクラウドサービスを組み合わせてアプリを構築した。Terraformを使うことで36個のリソースをまとめて作成できることや、実際に適用する前に変更内容を確認できることが便利だと感じた。一方で、それぞれのサービスの役割や権限の設定について理解していないと、変更計画の妥当性を自分で判断することは難しいと感じた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->


- どこまで進んだか：実装
- やったこと：AWS上にチャットアプリをデプロイし、認証やAIの回答、ログを確認した。また、Lambdaの生成設定を変更し、再デプロイして回答やトークン数の変化を確認した後、元の設定に戻した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

### 動作

2026年12月14日午前1時5分頃（日本時間）に、チャットアプリから「Terraformとは何か、メリットと注意点を初心者向けに300字程度で説明してください。」と質問した。

- モデル：`us.amazon.nova-lite-v1:0`
- 入力トークン数：24
- 出力トークン数：460
- 合計トークン数：484
- Lambdaの実行時間：5197.83 ms
- 最大メモリ使用量：90 MB
- 初期化時間：336.67 ms

### 公開範囲

CloudFrontのURLを知っていればログイン画面にはアクセスできるが、Cognitoに事前登録された利用者しかログインできない。サインアップは管理者に限定されている。また、認証トークンを付けずにAPIを直接呼び出したところ、HTTP 401が返された。認証されていない利用者はAIを呼び出すことができない。

### 構成

`terraform state list`で、36個の管理対象リソースと8個のデータソースを確認した。

| 役割 | 主なリソース |
|---|---|
| 画面の保存 | `aws_s3_bucket.website`、`aws_s3_object.frontend` |
| 画面の配信 | `aws_cloudfront_distribution.website` |
| 利用者認証 | `aws_cognito_user_pool.chatbot`、`aws_cognito_user.allowed` |
| APIの受付・認証 | `aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_authorizer.cognito` |
| バックエンドの実行 | `aws_lambda_function.chat` |
| LLMの呼び出し権限 | `aws_iam_role_policy.chat_lambda_bedrock` |
| ログの保存 | `aws_cloudwatch_log_group.chat_lambda` |

LLMにはAmazon BedrockのNova Liteを利用している。また、Terraformのstateはアプリ用とは別のS3バケットに保存している。

### 月額試算

利用者100人が1日10回、月20日間利用すると仮定する。

月間質問数：100 × 10 × 20 = 20,000回

1回あたりのトークン数は、実測した入力24トークン、出力460トークンとする。

Amazon Nova Liteの参考単価は、入力100万トークンあたり0.06ドル、出力100万トークンあたり0.24ドルとする。

- 入力費用：20,000 × 24 × 0.06 / 1,000,000 = 0.0288ドル
- 出力費用：20,000 × 460 × 0.24 / 1,000,000 = 2.208ドル
- 月額推論費用：2.2368ドル（約2.24ドル）

無料利用枠適用前の試算であり、Lambda、API Gateway、S3、CloudFront、CloudWatch Logsなどの料金は含んでいない。また、会話を続ける場合は会話履歴が入力に含まれるため、実際の入力トークン数は増える可能性がある。

参考：
- https://aws.amazon.com/bedrock/pricing/
- https://aws.amazon.com/blogs/machine-learning/effective-cost-optimization-strategies-for-amazon-bedrock/

公式解説記事の米国東部（オハイオ）の単価を参考にした試算であり、今回使用したリージョンでの実際の請求額を確認したものではない。

- AI ツールを使った箇所と、自分で確かめた範囲：

ChatGPTを使って、AWSの各サービスやTerraformの仕組み、コマンドの意味、変更計画の読み方を確認した。また、実装で変更する設定の検討や、実行結果の整理、月額費用の試算、解答の下書きにも利用した。コマンドの実行やコードの変更は自分で行い、planとapplyの結果、ブラウザ上での動作、認証なしでのアクセス結果、ログなどを実際に確認した。

- 気づき・疑問：

AIを使ったアプリの開発では、モデルを呼び出すプログラムだけでなく、認証や権限、デプロイ、ログ、費用についても考える必要があることが分かった。また、コードの変更をクラウド上のアプリに反映する際に、変更対象を事前に確認することが重要だと感じた。

### 実装 の記録
<!-- 実装まで進んだら書きます。 -->


- 変更したところと理由：

`simplechat/lambda/index.py`の`maxTokens`を512から128に変更した。最初の質問では300字程度と指定したにもかかわらず長い回答が生成されたため、出力トークン数の上限を下げることで、回答の長さや実行時間、費用にどのような影響があるかを確認したかった。

- plan の差分（最後の行と、変わるリソース）：

```text
  # aws_lambda_function.chat will be updated in-place
  ~ resource "aws_lambda_function" "chat" {
        id                             = "simplechat-chat"
      ~ last_modified                  = "2026-12-13T15:55:37.415+0000" -> (known after apply)
      ~ source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM=" -> "zfhPkzb29ii0QVMwnxWA9SdK724P7/P8LrQeS4nehzY="
        tags                           = {}
        # (30 unchanged attributes hidden)

        # (4 unchanged blocks hidden)
    }

Plan: 0 to add, 1 to change, 0 to destroy.
```

Lambdaの`source_code_hash`が変更され、ほかのリソースの作成や削除がないことを確認してからapplyした。

- 変更の前後の結果（同じ質問での違い）：

「Terraformとは何か、メリットと注意点を初心者向けに300字程度で説明してください。」という同じ質問を、新しい会話で送信して比較した。

| 項目 | 変更前 | 変更後 |
|---|---:|---:|
| maxTokens | 512 | 128 |
| 入力トークン数 | 24 | 24 |
| 出力トークン数 | 460 | 128 |
| 合計トークン数 | 484 | 152 |
| Lambda実行時間 | 5197.83 ms | 3345.86 ms |
| 最大メモリ使用量 | 90 MB | 90 MB |
| stopReason | end_turn | max_tokens |

出力トークン数は約72.2%減少し、今回の測定では実行時間も約35.6%短くなった。一方で、変更後の回答は「開発・ステージング・本」という文章の途中で終了してしまい、注意点まで説明されなかった。

同じ月間利用回数と単価で試算すると、推論費用は2.2368ドルから0.6432ドルになる。出力トークン数を制限することは費用の削減につながるが、単純に上限を小さくするだけでは回答の品質が低下する可能性があることが分かった。また、実行時間はそれぞれ1回の測定結果なので、常に同じ割合で短縮されるとは限らない。

- 戻し方と、戻した結果：

`git restore ../lambda/index.py`でコードを元に戻した。その後、再度planを実行し、`source_code_hash`が初回デプロイ時の値に戻ることと、Lambdaのみが更新されることを確認した。

```text
Plan: 0 to add, 1 to change, 0 to destroy.
Apply complete! Resources: 0 added, 1 changed, 0 destroyed.
```

apply後、同じ質問を送信したところ、入力24トークン、出力424トークン、実行時間4193.45 msとなった。`stopReason`は`end_turn`に戻り、回答も途中で切れずに生成された。

同じ設定に戻しても、最初と完全に同じ回答が生成されるわけではないことも確認できた。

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
- `terraform destroy` の最後の行：Apply complete! Resources: 0 added, 0 changed, 36 destroyed.（保存した削除計画をapply）
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。
