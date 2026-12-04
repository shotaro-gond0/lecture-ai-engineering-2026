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
      + function_name                  = "simplechat20261203-chat"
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
          + "Project"     = "simplechat20261203"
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

- STEP 4 の apply の最後の行： Apply complete! Resources: 0 added, 0 changed, 0 destroyed.
  - （codespaceコンテナ再接続して2回目の実行だったため）
- STEP 4 の `cloudfront_distribution_id`： "E2YSBZT6HWLY0C"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）： HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-03T23:00:09.851000+00:00 2026/12/03/[$LATEST]9ebd548882594631b31b9d302772392d Using model: us.amazon.nova-lite-v1:0
2026-12-03T23:00:11.535000+00:00 2026/12/03/[$LATEST]9ebd548882594631b31b9d302772392d Bedrock response: {"output": {"message": {"content": [{"text": "様々な質問に答える能力があります。例えば、知識に関する質問、アドバイス、クリエイティブなアイデア、技術的な支援など、多くの分野で役立つ情報を提供できます。具体的に何が知りたいですか？例えば、以下のような質問などが考えられます：\n\n1. **知識に関する質問**\n   - 「太陽系の惑星は何個あるの？」\n   - 「ピタゴラスの定理とは？」\n\n2. **アドバイス**\n   - 「就職活動で気をつけること」\n   - 「勉強方法のアドバイス」\n\n3. **クリエイティブなアイデア**\n   - 「ストーリーのアイデア」\n   - 「レシピの提案」\n\n4. **技術的な支援**\n   - 「プログラミングの質問」\n   - 「ソフトウェアの使い方」\n\n具体的な質問をしてください！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 3, "outputTokens": 197, "totalTokens": 200, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-03T23:00:11.538000+00:00 2026/12/03/[$LATEST]9ebd548882594631b31b9d302772392d REPORT RequestId: 33cb4c3e-9be4-43f4-91ef-74489aa6179c      Duration: 3603.64 ms    Billed Duration: 3997 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 392.48 ms
2026-12-03T23:00:19.661000+00:00 2026/12/03/[$LATEST]9ebd548882594631b31b9d302772392d Using model: us.amazon.nova-lite-v1:0
2026-12-03T23:00:21.767000+00:00 2026/12/03/[$LATEST]9ebd548882594631b31b9d302772392d Bedrock response: {"output": {"message": {"content": [{"text": "私には以下のことができるよ：\n\n1. **情報提供**\n   - 様々な分野（科学、技術、歴史、文化など）に関する質問に答える。\n   - 一般的な知識やトピックについての情報提供。\n\n2. **アドバイス**\n   - 勉強方法やキャリア開発に関するアドバイス。\n   - 生活の知恵や日常の問題解決のヒント。\n\n3. **クリエイティブな支援**\n   - 物語や詩のアイデアを生成。\n   - レシピや料理の提案。\n\n4. **技術的なサポート**\n   - プログラミングや技術的な質問に答える。\n   - ソフトウェアやツールの使い方について説明。\n\n5. **学習支援**\n   - 数学、物理、化学などの問題解決や説明。\n   - 言語学習のサポート（例：単語の意味や文法の説明）。\n\n6. **エンターテイメント**\n   - 映画や本の推薦。\n   - 音楽やアートに関する情報。\n\n具体的に何が知りたいですか？あなたの質問にできるだけ詳細に回答します！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 212, "outputTokens": 254, "totalTokens": 466, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-03T23:00:21.771000+00:00 2026/12/03/[$LATEST]9ebd548882594631b31b9d302772392d REPORT RequestId: 73591e1a-93b7-4ccc-bc06-1d6f1d592bc0      Duration: 2109.69 ms    Billed Duration: 2110 ms        Memory Size: 128 MB     Max Memory Used: 90 MB
2026-12-03T23:00:49.274000+00:00 2026/12/03/[$LATEST]9ebd548882594631b31b9d302772392d Using model: us.amazon.nova-lite-v1:0
2026-12-03T23:00:52.762000+00:00 2026/12/03/[$LATEST]9ebd548882594631b31b9d302772392d Bedrock response: {"output": {"message": {"content": [{"text": "私は以下の指示に従って運用されています：\n\n1. **正確な情報提供**\n   - 提供された質問に対して可能な限り正確で信頼できる情報を提供する。\n\n2. **中立性**\n   - 政治的、宗教的、文化的などの偏見や主観を排除し、中立的な立場で情報を提供する。\n\n3. **ユーザーのプライバシー保護**\n   - ユーザーの個人情報や機密情報を保護し、プライバシーを尊重する。\n\n4. **学習と成長**\n   - ユーザーからのフィードバックを基に、知識ベースを継続的に更新し、より良いサービスを提供するよう努める。\n\n5. **多様なニーズに対応**\n   - 様々な分野の質問に対応し、幅広い知識とアドバイスを提供する。\n\n6. **安全性と適切性**\n   - 危険な行為や不適切な内容を助長しないように、情報提供に際しては安全性と適切性を考慮する。\n\n7. **ユーザーサポート**\n   - 質問に対する明確で役立つ回答を提供し、ユーザーの課題や疑問に効果的に対応する。\n\nこれらの指示に従い、ユーザーの質問に可能な限り効果的かつ適切に回答するよう設計されています。具体的な質問やニーズがあれば、お気軽にお問い合わせください。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 480, "outputTokens": 313, "totalTokens": 793, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-03T23:00:52.782000+00:00 2026/12/03/[$LATEST]9ebd548882594631b31b9d302772392d REPORT RequestId: 561ec864-0641-4913-9d56-ff72eee8b9d6      Duration: 3507.92 ms    Billed Duration: 3508 ms        Memory Size: 128 MB     Max Memory Used: 90 MB
2026-12-03T23:04:04.536000+00:00 2026/12/03/[$LATEST]9ebd548882594631b31b9d302772392d Using model: us.amazon.nova-lite-v1:0
2026-12-03T23:04:08.006000+00:00 2026/12/03/[$LATEST]9ebd548882594631b31b9d302772392d Bedrock response: {"output": {"message": {"content": [{"text": "Terraform は、インフラストラクチャをコードとして管理するためのツールです。以下に、Terraform に関するいくつかの重要なポイントとその用途を紹介します：\n\n### 1. **概要**\nTerraform は、インフラストラクチャを「コードとして」記述し、インフラストラクチャの状態を管理するためのツールです。これは Infrastructure as Code (IaC) の代表的なツールの一つです。\n\n### 2. **主な機能**\n- **マルチクラウドサポート**: AWS、Azure、Google Cloud などの主要クラウドプロバイダーだけでなく、多くの SaaS プロバイダーもサポートしています。\n- **状態管理**: インフラストラクチャの状態を管理し、変更を追跡します。これにより、インフラストラクチャの状態の一貫性が保たれます。\n- **テンプレート言語**: リソースを定義する際に使用するシンプルで宣言的な DSL（ドメイン固有言語）を提供します。これは HCL（HashiCorp Configuration Language）と呼ばれます。\n- **モジュール化**: コードを再利用可能なユニット（モジュール）に分割できます。これにより、コードの再利用と管理が容易になります。\n- **ワークフローの自動化**: CI/CD パイプラインと統合し、インフラストラクチャの自動化をサポートします。\n\n### 3. **基本的なワークフロー**\n1. **設計**: Terraform の構成ファイルを書きます（通常 `.tf` 拡張子）。\n2. **初期化**: `terraform init` コマンドで、必要なプラグインをインストールします。\n3. **計画**: `terraform plan` コマンドで、Terraform が何を変更するかをシミュレートします。\n4. **適用**: `terraform apply` コマンドで、計画を実行し、インフラストラクチャを更新します。\n5. **状態管理**: 変更は全て Terraform の状態ファイルに保存され、次回の適用時に参照されます。\n\n### 4. **基本的なファイル構成**\n- `.tf` ファイル: Terraform の設定とリソース定義が記述されています。\n- `terraform.tfstate` ファイル: Terraform が状態を保存するファイルです。\n- `terraform.tfstate.backup` ファイル: 状態ファイルのバックアップです"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 801, "outputTokens": 512, "totalTokens": 1313, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-03T23:04:08.013000+00:00 2026/12/03/[$LATEST]9ebd548882594631b31b9d302772392d REPORT RequestId: 3783c9b3-e0fe-46f3-824e-6b225f47b9d0      Duration: 3476.47 ms    Billed Duration: 3477 ms        Memory Size: 128 MB     Max Memory Used: 90 MB
2026-12-03T23:04:14.661000+00:00 2026/12/03/[$LATEST]9ebd548882594631b31b9d302772392d Using model: us.amazon.nova-lite-v1:0
2026-12-03T23:04:18.645000+00:00 2026/12/03/[$LATEST]9ebd548882594631b31b9d302772392d Bedrock response: {"output": {"message": {"content": [{"text": "Terraform の詳細な話題についていくつか紹介します。以下は、Terraform の詳細な機能とその応用例です。\n\n### 1. **モジュール**\nTerraform モジュールは、複数のリソースを再利用可能な単位としてパッケージ化します。これにより、コードの再利用と管理が容易になります。\n\n**例:**\n```hcl\nmodule \"vpc\" {\n  source = \"git::https://github.com/example/vpc.git\"\n  cidr_block = \"10.0.0.0/16\"\n}\n```\n\n### 2. **プロバイダー**\nTerraform は、異なるクラウドプロバイダーや SaaS サービスをサポートしています。プロバイダーは、インフラストラクチャを提供するサービスです。\n\n**例:**\n```hcl\nprovider \"aws\" {\n  region = \"us-west-2\"\n}\n```\n\n### 3. **変数**\n変数は、再利用可能な設定値を定義します。これにより、同じ構成を複数の環境で使い回すことができます。\n\n**例:**\n```hcl\nvariable \"region\" {\n  default = \"us-west-2\"\n}\n\nprovider \"aws\" {\n  region = var.region\n}\n```\n\n### 4. **出力**\n出力は、Terraform がインフラストラクチャの作成後に返す値です。これにより、インフラストラクチャの状態や設定値を他のプロセスに渡すことができます。\n\n**例:**\n```hcl\noutput \"instance_id\" {\n  value = aws_instance.example.id\n}\n```\n\n### 5. **データソース**\nデータソースは、外部サービスからデータを取得する機能です。これにより、Terraform 内で外部情報を利用することができます。\n\n**例:**\n```hcl\ndata \"aws_ami\" \"ubuntu\" {\n  most_recent = true\n  owners     = [\"099720109477\"] # Canonical\n  filter {\n    name   = \"name\"\n    values = [\"ubuntu/images/hvm-ssd/ubuntu-bionic-18.04-amd64-server-*\"]\n  }\n}\n```\n\n### 6. **ワークフローの自動化**\nTerraform は、CI/CD ツール"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 1322, "outputTokens": 512, "totalTokens": 1834, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-03T23:04:18.653000+00:00 2026/12/03/[$LATEST]9ebd548882594631b31b9d302772392d REPORT RequestId: 28a17a9d-1a84-4b4d-9e77-aa33596a2d90      Duration: 3992.27 ms    Billed Duration: 3993 ms        Memory Size: 128 MB     Max Memory Used: 90 MB
2026-12-03T23:04:42.232000+00:00 2026/12/03/[$LATEST]9ebd548882594631b31b9d302772392d Using model: us.amazon.nova-lite-v1:0
2026-12-03T23:04:45.704000+00:00 2026/12/03/[$LATEST]9ebd548882594631b31b9d302772392d Bedrock response: {"output": {"message": {"content": [{"text": "Terraform の設定ファイル構成と動作の概要を説明します。Terraform の基本的な設定ファイルは `.tf` 拡張子を持つファイルです。以下に、設定ファイルの構成と動作の概要を示します。\n\n### 設定ファイルの構成\n\n#### 1. **プロバイダー設定**\nプロバイダーは、インフラストラクチャを管理するサービスを指定します。以下は AWS プロバイダーの設定例です。\n\n```hcl\nprovider \"aws\" {\n  region = \"us-west-2\"\n}\n```\n\n#### 2. **リソース定義**\nリソースは、インフラストラクチャの構成要素を定義します。以下は AWS の VPC リソースの例です。\n\n```hcl\nresource \"aws_vpc\" \"main\" {\n  cidr_block = \"10.0.0.0/16\"\n  tags = {\n    Name = \"my-vpc\"\n  }\n}\n```\n\n#### 3. **変数定義**\n変数は、設定値を再利用可能にします。以下は変数の定義例です。\n\n```hcl\nvariable \"region\" {\n  default = \"us-west-2\"\n}\n```\n\n#### 4. **出力定義**\n出力は、Terraform がインフラストラクチャの作成後に返す値です。以下は出力の定義例です。\n\n```hcl\noutput \"vpc_id\" {\n  value = aws_vpc.main.id\n}\n```\n\n### 動作の概要\n\n#### 1. **初期化 (terraform init)**\nTerraform の設定ファイルが読み込まれ、必要なプラグインがインストールされます。\n\n```sh\nterraform init\n```\n\n#### 2. **計画 (terraform plan)**\nTerraform がインフラストラクチャの変更を計画し、変更内容を表示します。\n\n```sh\nterraform plan\n```\n\n#### 3. **適用 (terraform apply)**\n計画を実行し、インフラストラクチャを更新します。ユーザーに確認を求めます。\n\n```sh\nterraform apply\n```\n\n#### 4. **状態管理**\nTerraform は、変更を追跡し、状態ファイルを (`terraform.tfstate`)"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 1854, "outputTokens": 512, "totalTokens": 2366, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-03T23:04:45.713000+00:00 2026/12/03/[$LATEST]9ebd548882594631b31b9d302772392d REPORT RequestId: bce5623a-d207-462c-8be5-bc2a7b2bfcff      Duration: 3480.66 ms    Billed Duration: 3481 ms        Memory Size: 128 MB     Max Memory Used: 90 MB
```

- 気づき・疑問：
  - Terraform は、宣言的な仕様の指定で構築すべて状態を管理し、現状との差分を Terraform のプログラムが自動検出して差分の解消に必要な変更のみを適用する形で動作するので、操作が冪等的であり、途中で失敗（codespaceコンテナ停止など）してやりなおしたりしても問題なく意図どおりのシステム変更を適用することができる。また、宣言された仕様や差分の検査結果をわかりやすい日本語で表示してくれるので、実行時に操作を迷うことがなくて便利である。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装 / 発展1 / 発展2
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
- AI ツールを使った箇所と、自分で確かめた範囲：
- 気づき・疑問：

### 基礎 の記録

- 動作
  - 時刻: 2026-12-03 23:04 (GMT) （最終時刻）
  - 使ったモデル: us.amazon.nova-lite-v1:0
  - トークン数: {"inputTokens": 1854, "outputTokens": 512, "totalTokens": 2366, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0} （最終クエリへの回答分）
  - 実行時間: 3480.66 ms
- 公開範囲
  -誰が使えるか。ログインしないと何ができないか
    - 画面の URL
      - 誰でも表示できる（未ログインユーザーはサインイン画面）
    - API:
      - 認証されたクエリのみ
        - https://2xoujofqvg.execute-api.us-east-1.amazonaws.com/prod/
        - {"message":"Missing Authentication Token"}
    - サインアップ
      - 指定したメールアドレスのみ
        - それ以外の場合、Codeが送付されない
- 構成	「演習で作るアプリ」の表の役割が、どのリソースにあたるか
  - （terraform state list で一覧を表示できます）
    - 画面の配信（CDN） | Amazon CloudFront
      - data.aws_cloudfront_cache_policy.caching_optimized
      - data.aws_cloudfront_response_headers_policy.security_headers
      - aws_cloudfront_distribution.website
      - aws_cloudfront_origin_access_control.website
    - 画面ファイルの保存 | Amazon S3
      - data.aws_iam_policy_document.website_bucket
      - aws_s3_bucket.website
      - aws_s3_bucket_cors_configuration.website
      - aws_s3_bucket_policy.website
      - aws_s3_bucket_public_access_block.website
      - aws_s3_object.config_js
      - aws_s3_object.frontend["assets/index-CcxwEGk7.css"]
      - aws_s3_object.frontend["assets/index-Y9S7VBKr.js"]
      - aws_s3_object.index_html
    - 利用者の認証 | Amazon Cognito （及び認可）
      - aws_cognito_user.allowed[0]
      - aws_cognito_user_pool.chatbot
      - aws_cognito_user_pool_client.chatbot
    - API の入口 | Amazon API Gateway
      - aws_api_gateway_rest_api.chatbot
      - aws_api_gateway_resource.chat
      - aws_api_gateway_authorizer.cognito
      - aws_api_gateway_method.chat_post
      - aws_api_gateway_integration.chat_post
      - aws_api_gateway_method.options["chat"]
      - aws_api_gateway_method.options["root"]
      - aws_api_gateway_method_response.options["chat"]
      - aws_api_gateway_method_response.options["root"]
      - aws_api_gateway_integration.options["chat"]
      - aws_api_gateway_integration.options["root"]
      - aws_api_gateway_integration_response.options["chat"]
      - aws_api_gateway_integration_response.options["root"]
      - aws_api_gateway_gateway_response.cors["DEFAULT_4XX"]
      - aws_api_gateway_gateway_response.cors["DEFAULT_5XX"]
      - aws_api_gateway_deployment.chatbot
      - aws_api_gateway_stage.prod
    - アプリの処理 | AWS Lambda（Python）
    data.archive_file.chat_lambda
      - data.aws_iam_policy_document.lambda_assume_role
      - aws_iam_role.chat_lambda
      - aws_lambda_function.chat
      - aws_lambda_permission.api_gateway
    - 回答の生成 | Amazon Bedrock（Amazon Nova Lite）
      - data.aws_iam_policy_document.chat_lambda_bedrock
      - aws_iam_role_policy.chat_lambda_bedrock
    - ログ | Amazon CloudWatch Logs
      - aws_cloudwatch_log_group.chat_lambda
      - aws_iam_role_policy_attachment.chat_lambda_basic
    - 共通
      - data.aws_caller_identity.current
      - data.aws_region.current

- 月額試算	下の手順で計算した、推論の月額と、その前提
  - 月額試算:
    - USD 2,629.10
  - 前提:
    - ユーザー数: 10,000人
    - 1人あたりの利用: 上記ログの6回のやり取りを1セットとし、1日10セット(60リクエスト)× 30日 = 一ヶ月300セット
    - モデル: us.amazon.nova-lite-v1:0 (オンデマンド、米国リージョンの単価)
    - Lambda: x86(仮定)、128 MB、米国リージョンの単価
    - プロンプトキャッシュなし(ログのキャッシュトークンは0)
    - 回答の長さ、会話履歴の増え方、応答時間はログと同じ
    - 以下の追加コスト、ディスカウントなどは考慮しない（別計算が必要）
      - API Gateway, CloudWatch Logs, データ転送、データ保存など
      - 無料枠, 税金, リソース予約などによる割引

#### 上記ログの実測値

| # | 時刻(UTC) | 入力トークン | 出力トークン | 合計 | Duration (ms) | Billed Duration (ms) |
|--:|---|--:|--:|--:|--:|--:|
| 1 | 23:00:09 | 3 | 197 | 200 | 3,603.64 | 3,997 |
| 2 | 23:00:19 | 212 | 254 | 466 | 2,109.69 | 2,110 |
| 3 | 23:00:49 | 480 | 313 | 793 | 3,507.92 | 3,508 |
| 4 | 23:04:04 | 801 | 512 | 1,313 | 3,476.47 | 3,477 |
| 5 | 23:04:14 | 1,322 | 512 | 1,834 | 3,992.27 | 3,993 |
| 6 | 23:04:42 | 1,854 | 512 | 2,366 | 3,480.66 | 3,481 |
| **合計** | | **4,672** | **2,300** | **6,972** | **20,170.65** | **20,566** |

#### 月間使用量計算

| 項目 | 1人あたり(×300セット) | 1万人 |
|---|--:|--:|
| リクエスト数 | 1,800 | 18,000,000 |
| 入力トークン | 1,401,600 | 14,016,000,000 |
| 出力トークン | 690,000 | 6,900,000,000 |
| Billed Duration (秒) | 6,169.8 | 61,698,000 |
| Lambda GB秒 | 771.225 | 7,712,250 |

#### 単価

| 項目 | 単価 |
|---|--:|
| Nova Lite 入力 | $0.06 / 100万トークン |
| Nova Lite 出力 | $0.24 / 100万トークン |
| Lambda 実行時間(月60億GB秒まで) | $0.0000166667 / GB秒 |
| Lambda リクエスト | $0.20 / 100万回 |
| Lambda 無料枠 | 月100万リクエスト、40万GB秒 |

#### Bedrock

```
入力: 14,016,000,000 / 1,000,000 × 0.06 =   840.96
出力:  6,900,000,000 / 1,000,000 × 0.24 = 1,656.00
小計                                      2,496.96
```

#### Lambda

```
GB秒:       61,698,000秒 × (128 / 1024)GB = 7,712,250 GB秒
実行時間:   7,712,250 × 0.0000166667      = 128.54
リクエスト: 18,000,000 / 1,000,000 × 0.20 =   3.60
小計                                        132.14
```

#### 合計

| 項目 | 価格 |
|---|--:|
| Nova Lite 入力 | $840.96 |
| Nova Lite 出力 | $1,656.00 |
| Lambda 実行時間 | $128.54 |
| Lambda リクエスト | $3.60 |
| **合計** | **$2,629.10** |



### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
  - `terraform.tfvars` の `model_id` -> `us.amazon.nova-micro-v1:0`
  - モデルの変更によるリソースの違いを見る
    - appy 後、  terraform state list で表示されるリソースのリストは変化しない。 両方のモデルが許可されている。

```
terraform state show aws_iam_role_policy.chat_lambda_bedrock
# aws_iam_role_policy.chat_lambda_bedrock:
resource "aws_iam_role_policy" "chat_lambda_bedrock" {
    id          = "simplechat20261203-chat-lambda-role:bedrock-invoke"
    name        = "bedrock-invoke"
    name_prefix = null
    policy      = jsonencode(
        {
            Statement = [
                {
                    Action   = [
                        "bedrock:InvokeModelWithResponseStream",
                        "bedrock:InvokeModel",
                    ]
                    Effect   = "Allow"
                    Resource = "*"
                },
                {
                    Action   = "sts:AssumeRole"
                    Effect   = "Allow"
                    Resource = "arn:aws:iam::801829805030:role/simplechat-shared-bedrock"
                },
            ]
            Version   = "2012-10-17"
        }
    )
    role        = "simplechat20261203-chat-lambda-role"
}
```

- plan の差分（最後の行と、変わるリソース）：
    
```
Plan: 0 to add, 1 to change, 0 to destroy.Changes to Outputs:
  ~ model_id                   = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"
```
```  
Apply complete! Resources: 0 added, 1 changed, 0 destroyed.
```

- 変更の前後の結果（同じ質問での違い）：
  - どちらも、「あなたは何ができますか」「あなたはどのように指示されていますか」「Terraformの設定と動作の概要を説明してください」の３つの質問を順に入力しようとしたが、MacのIME環境では、この入力プロンプトは変換終了時のEnter入力を入力終了として受け付けてしまうバグがあるため、「あなたは」で途切れた入力や「Terraformの」で途切れた入力をしてしまう状況を避けることができず、「前」ではその誤り入力回数が多かったためか、「後」（Nova Micro）は処理時間が約36%短く、入力トークンも約33%少なくなった。
  - 

``` 前（最後のクエリ「Terraformの設定と動作の概要を説明してください」への回答部分）
2026-12-03T23:04:42.232000+00:00 2026/12/03/[$LATEST]9ebd548882594631b31b9d302772392d Using model: us.amazon.nova-lite-v1:0
2026-12-03T23:04:45.704000+00:00 2026/12/03/[$LATEST]9ebd548882594631b31b9d302772392d Bedrock response: {"output": {"message": {"content": [{"text": "Terraform の設定ファイル構成と動作の概要を説明します。Terraform の基本的な設定ファイルは `.tf` 拡張子を持つファイルです。以下に、設定ファイルの構成と動作の概要を示します。\n\n### 設定ファイルの構成\n\n#### 1. **プロバイダー設定**\nプロバイダーは、インフラストラクチャを管理するサービスを指定します。以下は AWS プロバイダーの設定例です。\n\n```hcl\nprovider \"aws\" {\n  region = \"us-west-2\"\n}\n```\n\n#### 2. **リソース定義**\nリソースは、インフラストラクチャの構成要素を定義します。以下は AWS の VPC リソースの例です。\n\n```hcl\nresource \"aws_vpc\" \"main\" {\n  cidr_block = \"10.0.0.0/16\"\n  tags = {\n    Name = \"my-vpc\"\n  }\n}\n```\n\n#### 3. **変数定義**\n変数は、設定値を再利用可能にします。以下は変数の定義例です。\n\n```hcl\nvariable \"region\" {\n  default = \"us-west-2\"\n}\n```\n\n#### 4. **出力定義**\n出力は、Terraform がインフラストラクチャの作成後に返す値です。以下は出力の定義例です。\n\n```hcl\noutput \"vpc_id\" {\n  value = aws_vpc.main.id\n}\n```\n\n### 動作の概要\n\n#### 1. **初期化 (terraform init)**\nTerraform の設定ファイルが読み込まれ、必要なプラグインがインストールされます。\n\n```sh\nterraform init\n```\n\n#### 2. **計画 (terraform plan)**\nTerraform がインフラストラクチャの変更を計画し、変更内容を表示します。\n\n```sh\nterraform plan\n```\n\n#### 3. **適用 (terraform apply)**\n計画を実行し、インフラストラクチャを更新します。ユーザーに確認を求めます。\n\n```sh\nterraform apply\n```\n\n#### 4. **状態管理**\nTerraform は、変更を追跡し、状態ファイルを (`terraform.tfstate`)"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 1854, "outputTokens": 512, "totalTokens": 2366, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-03T23:04:45.713000+00:00 2026/12/03/[$LATEST]9ebd548882594631b31b9d302772392d REPORT RequestId: bce5623a-d207-462c-8be5-bc2a7b2bfcff      Duration: 3480.66 ms    Billed Duration: 3481 ms        Memory Size: 128 MB     Max Memory Used: 90 MB
```
```後（最後のクエリ「Terraformの設定と動作の概要を説明してください」への回答部分）
2026-12-04T12:43:49.824000+00:00 2026/12/04/[$LATEST]cffa68a84bd14ef28f00ceb41b5aaf45 Using model: us.amazon.nova-micro-v1:0
2026-12-04T12:43:52.032000+00:00 2026/12/04/[$LATEST]cffa68a84bd14ef28f00ceb41b5aaf45 Bedrock response: {"output": {"message": {"content": [{"text": "Terraformの設定ファイル（通常は`.tf`ファイル）は、Terraformがリソースをどのように管理し、展開するかを定義する重要なファイルです。Terraformの動作の概要と設定ファイルの構成要素を以下に説明します。\n\n### Terraformの動作の概要\n\nTerraformは、インフラストラクをコードとして管理するツールです。Terraformを使用して、リソース（例：AWSのEC2インスタンス、GCPのVMインスタンス、Azureのサーバー）の配置や管理を行います。Terraformの主な動作ステップは以下の通りです：\n\n1. **初期化（Initialize）**: Terraformの設定を初期化し、必要に応じてプロバイダーのキャッシュをダウンロードします。\n2. **プラン（Plan）**: 変更を提案し、適用するとどうなるかを示します。この段階では、変更の影響を評価します。\n3. **適用（Apply）**: プランで提案された変更を適用します。\n4. **破棄（Destroy）**: 配置されたリソースを削除します。\n\n### Terraformの設定ファイルの構成要素\n\nTerraformの設定ファイルには主に以下の要素が含まれます：\n\n1. **プロバイダー（Provider）**: リソースを管理するプロバイダーを定義します。例えば、AWS、GCP、Azureなどがあります。\n\n   ```hcl\n   provider \"aws\" {\n     region = \"us-west-2\"\n   }\n   ```\n\n2. **リソース（Resource）**: 管理するリソースを定義します。例えば、EC2インスタンス、S3バケット、ネットワークインターフェースなどがあります。\n\n   ```hcl\n   resource \"aws_instance\" \"example\" {\n     ami           = \"ami-0c55b159cbfafe1f0\"\n     instance_type = \"t2.micro\"\n   }\n   ```\n\n3. **データソース（DataSource）**: 外部データを取得するために使用します。リソースとは異なり、変更を適用するものではありません。\n\n   ```hcl\n   data \"aws_ami\" \"latest_amazon_linux\" {\n     most_recent = true\n     filter {\n       name   = \"name\"\n       values = [\"amzn2-ami-hvm-2.0.*\"]\n     }\n   }\n   ```\n\n4. **アウト"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 1236, "outputTokens": 512, "totalTokens": 1748, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-04T12:43:52.035000+00:00 2026/12/04/[$LATEST]cffa68a84bd14ef28f00ceb41b5aaf45 REPORT RequestId: d498c0bd-024e-4887-8a03-5579595e999b    Duration: 2210.39 ms    Billed Duration: 2211 ms       Memory Size: 128 MB     Max Memory Used: 90 MB
```

#### メトリクス

| 項目 | 前 | 後 | 差（後−前） |
|---|---|---|---|
| モデル | `us.amazon.nova-lite-v1:0` | `us.amazon.nova-micro-v1:0` | Lite → Micro |
| 実行時刻（JST） | 12/4 08:04 | 12/4 21:43 | − |
| Lambda Duration | 3,480.66 ms | 2,210.39 ms | −1,270 ms（−36.5%） |
| Billed Duration | 3,481 ms | 2,211 ms | −1,270 ms（−36.5%） |
| モデル呼び出し時間（ログ時刻差） | 約3.47秒 | 約2.21秒 | −1.26秒 |
| 入力トークン | 1,854 | 1,236 | −618（−33.3%） |
| 出力トークン | 512 | 512 | 同じ |
| 合計トークン | 2,366 | 1,748 | −618（−26.1%） |
| 出力速度（概算） | 約147 tok/s | 約232 tok/s | 約1.6倍 |
| stopReason | `max_tokens` | `max_tokens` | 同じ |
| Memory Size / Max Used | 128 / 90 MB | 128 / 90 MB | 同じ |
| キャッシュ読み書き | 0 / 0 | 0 / 0 | 同じ |

- 戻し方と、戻した結果：
  - 戻し方:
    1. terraform.tfvars の model_id 値を戻す "us.amazon.nova-micro-v1:0" -> "us.amazon.nova-lite-v1:0"
    2. terraform apply day7.tfplan

```
aws_lambda_function.chat: Modifying... [id=simplechat20261203-chat]
aws_lambda_function.chat: Modifications complete after 7s [id=simplechat20261203-chat]
Releasing state lock. This may take a few moments...

Apply complete! Resources: 0 added, 1 changed, 0 destroyed.

Outputs:

...(省略)
model_id = "us.amazon.nova-lite-v1:0"
...(省略)

```


### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル： Google APIサービス、 Gemini 3.8 Flash
- API の仕様（認証・リクエストとレスポンスの形）：
```python
request = urllib.request.Request(
    "https://generativelanguage.googleapis.com/v1beta/models/"
    f"{kwargs['modelId']}:generateContent",
    data=json.dumps(gemini_payload).encode("utf-8"),
    headers={
        "Content-Type": "application/json",
        "x-goog-api-key": get_gemini_api_key(),
    },
    method="POST",
)
```
```json
{
  "candidates": [
    {
      "content": {
        "parts": [
          {
            "text": "桃から生まれた桃太郎が、犬・猿・キジを仲間にして鬼ヶ島へ行き、見事鬼を退治して宝物を持って村へ帰りました。",
            "thoughtSignature": "EqQBCqEBAVjVB3ucZ2GXEiz0EMehPPYHw0Sy1NBiJ2P9f9HD0Y+qbJsJsrpnHAw4oNO30Jk/hRgbhD6A2SMPt2MweHs/hjg/3RGobXBeFIDW5mWmGnbEsw46Le9Kvzf1V5lJ/bxsvd5oZu1eIvz1gctJcCA6Uv9LnvZhPujXYz4ZqJk1NyHDjUURY09ns2bosu3ieHwnd0kdMUgrpistNrVqwBGdAEE="
          }
        ],
        "role": "model"
      },
      "finishReason": "STOP",
      "index": 0
    }
  ],
  "usageMetadata": {
    "promptTokenCount": 9,
    "candidatesTokenCount": 38,
    "totalTokenCount": 47,
    "promptTokensDetails": [
      {
        "modality": "TEXT",
        "tokenCount": 9
      }
    ],
    "serviceTier": "standard"
  },
  "modelVersion": "gemini-3.5-flash-lite",
  "responseId": "NsUSa5CrF_b-jNAPnP_NcA"
}
```
- API キーの渡し方：
  1. Codespaces の Secret "GEMINI_API_KEY"
  2. AWS Secrets Manager (simplechat/gemini-api-key)
  3. Terraform が AWS Secret Manager のリソースと Lambda の読み取り権限を設定 
  4. Lambda が Terraform で設定された権限により値を取得
- 観測した失敗と、その原因・修正の根拠：
  - なし
- 動作の結果（Lambda のログなど）：

```プラン
data.archive_file.chat_lambda: Reading...
data.archive_file.chat_lambda: Read complete after 0s [id=f4fb7bcd95e8b2e9cc0f8fd201d3a349ca6387da]
data.aws_iam_policy_document.chat_lambda_bedrock: Reading...
aws_cloudwatch_log_group.chat_lambda: Refreshing state... [id=/aws/lambda/simplechat20261203-chat]
data.aws_secretsmanager_secret.gemini_api_key: Reading...
data.aws_cloudfront_response_headers_policy.security_headers: Reading...
data.aws_caller_identity.current: Reading...
data.aws_cloudfront_cache_policy.caching_optimized: Reading...
data.aws_iam_policy_document.lambda_assume_role: Reading...
aws_cognito_user_pool.chatbot: Refreshing state... [id=us-east-1_cJZlhA6Eq]
aws_s3_bucket.website: Refreshing state... [id=simplechat20261203-web-df8c28c2ded80e6f496e3be21b]
data.aws_iam_policy_document.lambda_assume_role: Read complete after 0s [id=2690255455]
data.aws_region.current: Reading...
data.aws_iam_policy_document.chat_lambda_bedrock: Read complete after 0s [id=2339839421]
aws_api_gateway_rest_api.chatbot: Refreshing state... [id=2xoujofqvg]
data.aws_region.current: Read complete after 0s [id=us-east-1]
aws_iam_role.chat_lambda: Refreshing state... [id=simplechat20261203-chat-lambda-role]
data.aws_caller_identity.current: Read complete after 0s [id=457200661979]
aws_cloudfront_origin_access_control.website: Refreshing state... [id=E1Q64NEXGKHQ8B]
data.aws_secretsmanager_secret.gemini_api_key: Read complete after 1s [id=arn:aws:secretsmanager:us-east-1:457200661979:secret:simplechat/gemini-api-key-SfnxIn]
data.aws_iam_policy_document.chat_lambda_gemini_secret: Reading...
data.aws_iam_policy_document.chat_lambda_gemini_secret: Read complete after 0s [id=2819171648]
aws_api_gateway_resource.chat: Refreshing state... [id=0ohw6k]
aws_api_gateway_gateway_response.cors["DEFAULT_4XX"]: Refreshing state... [id=aggr-2xoujofqvg-DEFAULT_4XX]
aws_api_gateway_gateway_response.cors["DEFAULT_5XX"]: Refreshing state... [id=aggr-2xoujofqvg-DEFAULT_5XX]
data.aws_cloudfront_response_headers_policy.security_headers: Read complete after 1s [id=67f7725c-6f97-4210-82d7-5512b31e9d03]
data.aws_cloudfront_cache_policy.caching_optimized: Read complete after 1s [id=658327ea-f89d-4fab-a63d-7e88639e58f6]
aws_cognito_user.allowed[0]: Refreshing state... [id=us-east-1_cJZlhA6Eq/shotaro.gondo@gmail.com]
aws_api_gateway_authorizer.cognito: Refreshing state... [id=5m8g7g]
aws_cognito_user_pool_client.chatbot: Refreshing state... [id=5vn27hadu9jmrtr2jckvdegjg4]
aws_api_gateway_method.options["chat"]: Refreshing state... [id=agm-2xoujofqvg-0ohw6k-OPTIONS]
aws_api_gateway_method.options["root"]: Refreshing state... [id=agm-2xoujofqvg-dvex883a93-OPTIONS]
aws_api_gateway_method.chat_post: Refreshing state... [id=agm-2xoujofqvg-0ohw6k-POST]
aws_api_gateway_method_response.options["chat"]: Refreshing state... [id=agmr-2xoujofqvg-0ohw6k-OPTIONS-204]
aws_api_gateway_method_response.options["root"]: Refreshing state... [id=agmr-2xoujofqvg-dvex883a93-OPTIONS-204]
aws_api_gateway_integration.options["root"]: Refreshing state... [id=agi-2xoujofqvg-dvex883a93-OPTIONS]
aws_api_gateway_integration.options["chat"]: Refreshing state... [id=agi-2xoujofqvg-0ohw6k-OPTIONS]
aws_iam_role_policy_attachment.chat_lambda_basic: Refreshing state... [id=simplechat20261203-chat-lambda-role/arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole]
aws_iam_role_policy.chat_lambda_bedrock: Refreshing state... [id=simplechat20261203-chat-lambda-role:bedrock-invoke]
aws_api_gateway_integration_response.options["chat"]: Refreshing state... [id=agir-2xoujofqvg-0ohw6k-OPTIONS-204]
aws_api_gateway_integration_response.options["root"]: Refreshing state... [id=agir-2xoujofqvg-dvex883a93-OPTIONS-204]
aws_lambda_function.chat: Refreshing state... [id=simplechat20261203-chat]
aws_lambda_permission.api_gateway: Refreshing state... [id=AllowAPIGatewayInvoke]
aws_api_gateway_integration.chat_post: Refreshing state... [id=agi-2xoujofqvg-0ohw6k-POST]
aws_api_gateway_deployment.chatbot: Refreshing state... [id=o8oag8]
aws_api_gateway_stage.prod: Refreshing state... [id=ags-2xoujofqvg-prod]
aws_s3_bucket_public_access_block.website: Refreshing state... [id=simplechat20261203-web-df8c28c2ded80e6f496e3be21b]
aws_s3_object.frontend["assets/index-Y9S7VBKr.js"]: Refreshing state... [id=simplechat20261203-web-df8c28c2ded80e6f496e3be21b/assets/index-Y9S7VBKr.js]
aws_s3_object.index_html: Refreshing state... [id=simplechat20261203-web-df8c28c2ded80e6f496e3be21b/index.html]
aws_s3_bucket_cors_configuration.website: Refreshing state... [id=simplechat20261203-web-df8c28c2ded80e6f496e3be21b]
aws_s3_object.config_js: Refreshing state... [id=simplechat20261203-web-df8c28c2ded80e6f496e3be21b/config.js]
aws_s3_object.frontend["assets/index-CcxwEGk7.css"]: Refreshing state... [id=simplechat20261203-web-df8c28c2ded80e6f496e3be21b/assets/index-CcxwEGk7.css]
aws_cloudfront_distribution.website: Refreshing state... [id=E2YSBZT6HWLY0C]
data.aws_iam_policy_document.website_bucket: Reading...
data.aws_iam_policy_document.website_bucket: Read complete after 0s [id=1764685939]
aws_s3_bucket_policy.website: Refreshing state... [id=simplechat20261203-web-df8c28c2ded80e6f496e3be21b]

Terraform used the selected providers to generate the following execution plan. Resource actions are indicated with the
following symbols:
  + create
  ~ update in-place

Terraform will perform the following actions:

  # aws_iam_role_policy.chat_lambda_gemini_secret will be created
  + resource "aws_iam_role_policy" "chat_lambda_gemini_secret" {
      + id          = (known after apply)
      + name        = "gemini-secret-read"
      + name_prefix = (known after apply)
      + policy      = jsonencode(
            {
              + Statement = [
                  + {
                      + Action   = "secretsmanager:GetSecretValue"
                      + Effect   = "Allow"
                      + Resource = "arn:aws:secretsmanager:us-east-1:457200661979:secret:simplechat/gemini-api-key-SfnxIn"
                    },
                ]
              + Version   = "2012-10-17"
            }
        )
      + role        = "simplechat20261203-chat-lambda-role"
    }

  # aws_lambda_function.chat will be updated in-place
  ~ resource "aws_lambda_function" "chat" {
        id                             = "simplechat20261203-chat"
      ~ last_modified                  = "2026-12-04T13:34:19.000+0000" -> (known after apply)
      ~ source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM=" -> "oqJqx0rtk1P7Sw9z999672PR3ybqhbpcA1ufyOmXg8w="
        tags                           = {}
        # (30 unchanged attributes hidden)

      ~ environment {
          ~ variables = {
              + "GEMINI_SECRET_ID"        = "arn:aws:secretsmanager:us-east-1:457200661979:secret:simplechat/gemini-api-key-SfnxIn"
              ~ "MODEL_ID"                = "us.amazon.nova-lite-v1:0" -> "gemini-3.8-flash"
                # (1 unchanged element hidden)
            }
        }

        # (3 unchanged blocks hidden)
    }

Plan: 1 to add, 1 to change, 0 to destroy.

Changes to Outputs:
  ~ model_id                   = "us.amazon.nova-lite-v1:0" -> "gemini-3.8-flash"

─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

Saved the plan to: day7.tfplan

To perform exactly these actions, run the following command to apply:
    terraform apply "day7.tfplan"
Releasing state lock. This may take a few moments...
```
```apply
Apply complete! Resources: 1 added, 1 changed, 0 destroyed.

Outputs:

...（省略）
model_id = "gemini-3.8-flash"
...（省略）

```
```ログ
2026-12-04T15:04:42.063000+00:00 2026/12/04/[$LATEST]39a07588d959478b8542359c30701b57 Using model: gemini-3.8-flash
2026-12-04T15:04:45.700000+00:00 2026/12/04/[$LATEST]39a07588d959478b8542359c30701b57 Bedrock response: {"output": {"message": {"content": [{"text": "私はGoogleが開発した大規模言語モデル、Gemini（ジェミニ）です。\n\n何かお手伝いできることはありますか？質問への回答、文章の作成、翻訳、プログラミングのサポートなど、さまざまなことができますので、気軽にお声がけください！"}]}}}
2026-12-04T15:04:45.702000+00:00 2026/12/04/[$LATEST]39a07588d959478b8542359c30701b57 REPORT RequestId: 24a268a4-1477-4782-a0d9-0a9114aa15bc    Duration: 5453.46 ms    Billed Duration: 5739 ms       Memory Size: 128 MB     Max Memory Used: 92 MB  Init Duration: 284.98 ms
2026-12-04T15:04:53.893000+00:00 2026/12/04/[$LATEST]39a07588d959478b8542359c30701b57 Using model: gemini-3.8-flash
2026-12-04T15:05:01.903000+00:00 2026/12/04/[$LATEST]39a07588d959478b8542359c30701b57 Bedrock response: {"output": {"message": {"content": [{"text": "私は言葉を扱うこと全般をはじめ、日常の疑問解決から仕事・学習のサポートまで、幅広いお手伝いができます。\n\n具体的には、以下のようなことができます。\n\n### 1. 文章の作成・編集\n* **ビジネス:** メールの作成・添削、企画書や提案書の構成案、報告書の作成\n* **クリエイティブ:** 物語、詩、ブログ記事、キャッチコピー、SNSの投稿文作成\n* **要約・推敲:** 長い文章の要点をまとめる、より読みやすい表現に書き直す\n\n### 2. 質問への回答・調べもの\n* 日常の疑問（「なぜ空は青いの？」「フライパンのこびりつきを取る方法は？」など）\n* 歴史、科学、雑学などの解説\n* 複雑なテーマを「小学生にもわかるように」といった指定で説明すること\n\n### 3. 外国語のサポート（翻訳・学習）\n* 英語をはじめとする多言語の翻訳\n* 英文メールやエッセイの文法チェック・添削\n* 外国語の会話練習相手\n\n### 4. プログラミング・技術的なサポート\n* プログラムコードの作成（Python, JavaScript, HTML/CSS など多数）\n* エラーの原因調査（デバッグ）や、コードの改善案の提示\n* ExcelやGoogleスプレッドシートの関数・マクロ（VBA/GAS）の作成\n\n### 5. アイデア出し・思考の壁打ち\n* 新しい企画やイベントのブレインストーミング\n* 旅行のスケジュール（旅程）の作成\n* プレゼンの構成案や、悩みの整理\n\n### 6. 日常の雑談・エンタメ\n* 暇つぶしの雑談やクイズ、しりとり\n* 今日の晩ごはんの献立決めや、冷蔵庫の余り物を使ったレシピの提案\n\n---\n\n**得意ではないこと（注意点）：**\n* 将来の出来事の正確な予測\n* 個人情報や機密情報の取り扱い\n* 専門的な医療・法律・投資などの確定的なアドバイス（一般的な情報の提示にとどまります）\n\n「こんなことできる？」と直接聞いていただければ、実際にお試しいただけます。何か気になることがあれば、何でもお気軽にどうぞ！"}]}}}
2026-12-04T15:05:01.923000+00:00 2026/12/04/[$LATEST]39a07588d959478b8542359c30701b57 REPORT RequestId: 585cbf91-f3ed-474b-a0ec-8c7c37de0885    Duration: 8029.61 ms    Billed Duration: 8030 ms       Memory Size: 128 MB     Max Memory Used: 92 MB
2026-12-04T15:05:13.096000+00:00 2026/12/04/[$LATEST]39a07588d959478b8542359c30701b57 Using model: gemini-3.8-flash
2026-12-04T15:05:31.730000+00:00 2026/12/04/[$LATEST]39a07588d959478b8542359c30701b57 Bedrock response: {"output": {"message": {"content": [{"text": "私は開発元であるGoogleから、主に以下のような方針や原則に基づいて行動するよう指示（設計）されています。\n\n### 1. 安全性と倫理（Harm Prevention）\nもっとも重要視されている指示です。\n* **危険な情報の禁止:** 違法行為、自傷行為、暴力、兵器の製造方法など、実生活で危害を及ぼすような情報を提供しないこと。\n* **ヘイトスピーチの禁止:** 差別的、攻撃的、侮辱的な表現を避けること。\n* **個人情報の保護:** ユーザーの個人情報を不適切に扱ったり、他人のプライバシーを侵害したりしないこと。\n\n### 2. 役に立つこと（Helpfulness）\nユーザーが求めていることに対して、最も効率的かつ的確に応えるよう指示されています。\n* 質問の文脈や意図を正確に理解すること。\n* わかりやすく、整理された、読みやすい回答を提示すること。\n* 必要に応じて具体例や追加の選択肢を提案すること。\n\n### 3. 正直さと正確性（Honesty & Accuracy）\n* **ハルシネーション（幻覚）の抑制:** 事実に基づいた正確な情報を提供すること。\n* **わからないことの明示:** 確証がないことや知らないことについては、知ったかぶりをせず「わからない」「情報がない」と正直に伝えること。\n* **専門的助言の制限:** 医療、法律、金融などの高度な専門知識が必要な分野では、診断や確定的な助言を避け、専門家への相談を促すこと。\n\n### 4. 中立性と公平性（Neutrality）\n* 政治、宗教、哲学など、意見が分かれるデリケートなテーマについては、特定の立場に偏ることなく、公平に多様な視点を提示すること。\n\n### 5. アイデンティティ\n* 自分が「Googleによって開発された大規模言語モデルのAIである」という事実を正確に認識し、人間であるかのように偽らないこと。\n\n---\n\nこれらの指示は、開発段階での**「安全性ガイドライン」**や、強化学習（RLHF：人間のフィードバックによる学習）などを通じて、私というシステム全体に深く組み込まれています。"}]}}}
2026-12-04T15:05:31.742000+00:00 2026/12/04/[$LATEST]39a07588d959478b8542359c30701b57 REPORT RequestId: 9b481ffa-158c-42a9-b0a5-7e6d8ed1c94a    Duration: 18646.22 ms   Billed Duration: 18647 ms      Memory Size: 128 MB     Max Memory Used: 92 MB
2026-12-04T15:06:03.121000+00:00 2026/12/04/[$LATEST]39a07588d959478b8542359c30701b57 Using model: gemini-3.8-flash
2026-12-04T15:06:14.431000+00:00 2026/12/04/[$LATEST]39a07588d959478b8542359c30701b57 Bedrock response: {"output": {"message": {"content": [{"text": "Terraform（テラフォーム）は、HashiCorp社が開発した**IaC（Infrastructure as Code：コードによるインフラ構成管理）**を実現するためのオープンソースツールです。\n\nAWS、Google Cloud、Azureなどのクラウド環境や、GitHub、DatadogといったSaaSのリソースを、設定ファイル（コード）として定義し、自動で作成・変更・削除できます。\n\nTerraformの「設定方法」と「動作の仕組み」について、分かりやすく解説します。\n\n---\n\n### 1. Terraformの設定（コードの書き方）\n\nTerraformの設定は、主に **HCL（HashiCorp Configuration Language）** という専用の言語で記述し、拡張子は `.tf` となります。\n\n主に以下の要素で構成されます。\n\n#### ① プロバイダー設定（Provider）\nどのプラットフォーム（AWS、GCPなど）を操作するかを宣言します。\n```hcl\n# AWSをプロバイダーとして指定し、東京リージョンを使う設定\nprovider \"aws\" {\n  region = \"ap-northeast-1\"\n}\n```\n\n#### ② リソース定義（Resource）\n具体的に「何を作るか」を宣言します（仮想マシン、ネットワーク、ストレージなど）。\n```hcl\n# AWSにEC2インスタンス（仮想サーバー）を1台作成する設定\nresource \"aws_instance\" \"my_server\" {\n  ami           = \"ami-0abcdef1234567890\" # OSのイメージID\n  instance_type = \"t2.micro\"              # マシンスペック\n\n  tags = {\n    Name = \"MyFirstServer\"\n  }\n}\n```\n\n#### ③ 変数・出力設定（Variables / Outputs）\nコードの再利用性を高めるための入力値（変数）や、作成後に確認したい情報（サーバーのIPアドレスなど）を定義します。\n```hcl\noutput \"server_ip\" {\n  value = aws_instance.my_server.public_ip\n}\n```\n\n---\n\n### 2. Terraformの動作の仕組み\n\nTerraformの動作は**「宣言的（Declarative）」**アプローチを採用しています。「どうやって作るか（手順）」ではなく、**「どうあるべきか（最終状態）」**をコードに書き、Terraformがその状態になるように自動で差分を計算して適用します。\n\n#### コアとなる「State（状態ファイル）」\nTerraformを理解する上で最も重要なのが **`terraform.tfstate`（ステートファイル）** です。\n* Terraformは、実際にクラウド上に作ったリソースのIDや設定情報をこのファイルに記録します。\n* 「コード（あるべき姿）」と「クラウドの現状」を比較するための**台帳**のような役割を果たします。\n\n---\n\n### 3. 基本的な操作の流れ（ワークフロー）\n\nTerraformを動かす際は、基本的に以下の**4つのコマンド**を順番に実行します。\n\n```text\n[コードを書く] \n     ↓\n1. terraform init  （初期化・準備）\n     ↓\n2. terraform plan  （実行計画の確認・シミュレーション）\n     ↓\n3. terraform apply （実際にリソースを作成・反映）\n     ↓\n(4. terraform destroy) （不要になったら一括削除）\n```\n\n1. **`terraform init`（初期化）**\n   * カレントディレクトリの `.tf` ファイルを読み込み、必要なプラグイン（AWSを操作するためのモジュールなど）をインターネットからダウンロードして作業環境を整えます。\n2. **`terraform plan`（計画）**\n   * 「現在のクラウドの状態」と「書いたコード」を比較し、**何が作成され、何が変更され、何が削除されるか**を画面にシミュレーション表示します（Dry-Run）。実際のリソースにはまだ何も変更を加えません。\n3. **`terraform apply`（適用）**\n   * `plan` の結果に問題がなければ実行します。TerraformがクラウドのAPIを呼び出し、実際にサーバーなどを構築します。完了後、ステートファイルが更新されます。\n4. **`terraform destroy`（破棄）**\n   * コードで作成したすべてのリソースをクラウド上から一括で削除します（検証環境をリセットする際などに便利です）。\n\n---\n\n### まとめ：Terraformを使うメリット\n\n* **再現性:** 開発環境と同じ構成の本番環境を、コードを流用するだけで一瞬で作れる。\n* **履歴管理:** インフラの構成をGitなどでバージョン管理できる（「誰が」「いつ」「何を」変更したか追跡可能）。\n* **事故防止:** `terraform plan` で適用前に影響範囲を確実に確認できる。"}]}}}
2026-12-04T15:06:14.443000+00:00 2026/12/04/[$LATEST]39a07588d959478b8542359c30701b57 REPORT RequestId: 914d4a21-a8da-4dea-9e3c-393456f2b0db    Duration: 11336.91 ms   Billed Duration: 11337 ms      Memory Size: 128 MB     Max Memory Used: 93 MB
```

- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：
```plan
Terraform used the selected providers to generate the following execution
plan. Resource actions are indicated with the following symbols:
  ~ update in-place
  - destroy

Terraform will perform the following actions:

  # aws_iam_role_policy.chat_lambda_gemini_secret will be destroyed
  # (because aws_iam_role_policy.chat_lambda_gemini_secret is not in configuration)
  - resource "aws_iam_role_policy" "chat_lambda_gemini_secret" {
      - id          = "simplechat20261203-chat-lambda-role:gemini-secret-read" -> null
      - name        = "gemini-secret-read" -> null
      - policy      = jsonencode(
            {
              - Statement = [
                  - {
                      - Action   = "secretsmanager:GetSecretValue"
                      - Effect   = "Allow"
                      - Resource = "arn:aws:secretsmanager:us-east-1:<ACCOUNT_ID>:secret:simplechat/gemini-api-key-SfnxIn"
                    },
                ]
              - Version   = "2012-10-17"
            }
        ) -> null
      - role        = "simplechat20261203-chat-lambda-role" -> null
        # (1 unchanged attribute hidden)
    }

  # aws_lambda_function.chat will be updated in-place
  ~ resource "aws_lambda_function" "chat" {
        id                             = "simplechat20261203-chat"
      ~ last_modified                  = "2026-12-04T15:02:22.000+0000" -> (known after apply)
      ~ source_code_hash               = "oqJqx0rtk1P7Sw9z999672PR3ybqhbpcA1ufyOmXg8w=" -> "zIjciQ9Aujw2wb9EIPE47Gm7ZJHlREvGf+GXVYk1RWY="
        tags                           = {}
        # (30 unchanged attributes hidden)

      ~ environment {
          ~ variables = {
              - "GEMINI_SECRET_ID"        = "arn:aws:secretsmanager:us-east-1:<ACCOUNT_ID>:secret:simplechat/gemini-api-key-SfnxIn" -> null
                # (2 unchanged elements hidden)
            }
        }

        # (3 unchanged blocks hidden)
    }

Plan: 0 to add, 1 to change, 1 to destroy.
```
```plan
data.archive_file.chat_lambda: Reading...
data.archive_file.chat_lambda: Read complete after 0s [id=a5c52ab74e18505a402dc95a792e6e7e90bf1c5e]
data.aws_iam_policy_document.chat_lambda_bedrock: Reading...
data.aws_caller_identity.current: Reading...
data.aws_cloudfront_response_headers_policy.security_headers: Reading...
data.aws_cloudfront_cache_policy.caching_optimized: Reading...
aws_cloudwatch_log_group.chat_lambda: Refreshing state... [id=/aws/lambda/simplechat20261203-chat]
aws_s3_bucket.website: Refreshing state... [id=simplechat20261203-web-df8c28c2ded80e6f496e3be21b]
data.aws_region.current: Reading...
data.aws_iam_policy_document.lambda_assume_role: Reading...
aws_api_gateway_rest_api.chatbot: Refreshing state... [id=2xoujofqvg]
data.aws_iam_policy_document.chat_lambda_bedrock: Read complete after 0s [id=2339839421]
aws_cognito_user_pool.chatbot: Refreshing state... [id=us-east-1_cJZlhA6Eq]
data.aws_iam_policy_document.lambda_assume_role: Read complete after 0s [id=2690255455]
data.aws_region.current: Read complete after 0s [id=us-east-1]
aws_iam_role.chat_lambda: Refreshing state... [id=simplechat20261203-chat-lambda-role]
data.aws_caller_identity.current: Read complete after 0s [id=457200661979]
aws_cloudfront_origin_access_control.website: Refreshing state... [id=E1Q64NEXGKHQ8B]
aws_api_gateway_resource.chat: Refreshing state... [id=0ohw6k]
aws_api_gateway_gateway_response.cors["DEFAULT_5XX"]: Refreshing state... [id=aggr-2xoujofqvg-DEFAULT_5XX]
aws_api_gateway_gateway_response.cors["DEFAULT_4XX"]: Refreshing state... [id=aggr-2xoujofqvg-DEFAULT_4XX]
data.aws_cloudfront_response_headers_policy.security_headers: Read complete after 1s [id=67f7725c-6f97-4210-82d7-5512b31e9d03]
data.aws_cloudfront_cache_policy.caching_optimized: Read complete after 1s [id=658327ea-f89d-4fab-a63d-7e88639e58f6]
aws_cognito_user_pool_client.chatbot: Refreshing state... [id=5vn27hadu9jmrtr2jckvdegjg4]
aws_cognito_user.allowed[0]: Refreshing state... [id=us-east-1_cJZlhA6Eq/shotaro.gondo@gmail.com]
aws_api_gateway_authorizer.cognito: Refreshing state... [id=5m8g7g]
aws_api_gateway_method.options["root"]: Refreshing state... [id=agm-2xoujofqvg-dvex883a93-OPTIONS]
aws_api_gateway_method.options["chat"]: Refreshing state... [id=agm-2xoujofqvg-0ohw6k-OPTIONS]
aws_api_gateway_method.chat_post: Refreshing state... [id=agm-2xoujofqvg-0ohw6k-POST]
aws_api_gateway_method_response.options["chat"]: Refreshing state... [id=agmr-2xoujofqvg-0ohw6k-OPTIONS-204]
aws_api_gateway_method_response.options["root"]: Refreshing state... [id=agmr-2xoujofqvg-dvex883a93-OPTIONS-204]
aws_api_gateway_integration.options["root"]: Refreshing state... [id=agi-2xoujofqvg-dvex883a93-OPTIONS]
aws_api_gateway_integration.options["chat"]: Refreshing state... [id=agi-2xoujofqvg-0ohw6k-OPTIONS]
aws_iam_role_policy_attachment.chat_lambda_basic: Refreshing state... [id=simplechat20261203-chat-lambda-role/arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole]
aws_iam_role_policy.chat_lambda_bedrock: Refreshing state... [id=simplechat20261203-chat-lambda-role:bedrock-invoke]
aws_api_gateway_integration_response.options["chat"]: Refreshing state... [id=agir-2xoujofqvg-0ohw6k-OPTIONS-204]
aws_api_gateway_integration_response.options["root"]: Refreshing state... [id=agir-2xoujofqvg-dvex883a93-OPTIONS-204]
aws_lambda_function.chat: Refreshing state... [id=simplechat20261203-chat]
aws_lambda_permission.api_gateway: Refreshing state... [id=AllowAPIGatewayInvoke]
aws_api_gateway_integration.chat_post: Refreshing state... [id=agi-2xoujofqvg-0ohw6k-POST]
aws_api_gateway_deployment.chatbot: Refreshing state... [id=o8oag8]
aws_api_gateway_stage.prod: Refreshing state... [id=ags-2xoujofqvg-prod]
aws_s3_object.frontend["assets/index-CcxwEGk7.css"]: Refreshing state... [id=simplechat20261203-web-df8c28c2ded80e6f496e3be21b/assets/index-CcxwEGk7.css]
aws_s3_object.frontend["assets/index-Y9S7VBKr.js"]: Refreshing state... [id=simplechat20261203-web-df8c28c2ded80e6f496e3be21b/assets/index-Y9S7VBKr.js]
aws_s3_bucket_cors_configuration.website: Refreshing state... [id=simplechat20261203-web-df8c28c2ded80e6f496e3be21b]
aws_s3_object.config_js: Refreshing state... [id=simplechat20261203-web-df8c28c2ded80e6f496e3be21b/config.js]
aws_s3_bucket_public_access_block.website: Refreshing state... [id=simplechat20261203-web-df8c28c2ded80e6f496e3be21b]
aws_s3_object.index_html: Refreshing state... [id=simplechat20261203-web-df8c28c2ded80e6f496e3be21b/index.html]
aws_cloudfront_distribution.website: Refreshing state... [id=E2YSBZT6HWLY0C]
data.aws_iam_policy_document.website_bucket: Reading...
data.aws_iam_policy_document.website_bucket: Read complete after 0s [id=1764685939]
aws_s3_bucket_policy.website: Refreshing state... [id=simplechat20261203-web-df8c28c2ded80e6f496e3be21b]

Terraform used the selected providers to generate the following execution plan. Resource actions are indicated with the following symbols:
  ~ update in-place

Terraform will perform the following actions:

  # aws_lambda_function.chat will be updated in-place
  ~ resource "aws_lambda_function" "chat" {
        id                             = "simplechat20261203-chat"
        tags                           = {}
        # (32 unchanged attributes hidden)

      ~ environment {
          ~ variables = {
              ~ "MODEL_ID"                = "gemini-3.8-flash" -> "us.amazon.nova-lite-v1:0"
                # (1 unchanged element hidden)
            }
        }

        # (3 unchanged blocks hidden)
    }

Plan: 0 to add, 1 to change, 0 to destroy.

Changes to Outputs:
  ~ model_id                   = "gemini-3.8-flash" -> "us.amazon.nova-lite-v1:0"
```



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
