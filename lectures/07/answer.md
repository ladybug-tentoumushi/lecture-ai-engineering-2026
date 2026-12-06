# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：To perform exactly these actions, run the following command to apply:
    terraform apply "day7.tfplan"
Releasing state lock. This may take a few moments...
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
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::801829805030:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：website_bucket_name = "simplechat-web-23eea60e9fc80a641e692d4a60"
- STEP 4 の `cloudfront_distribution_id`：EHQRCFE636BQF
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：-H 'Content-Type: application/json' \
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
Bedrock response: {"output": {"message": {"content": [{"text": "クラウドとは、主にインターネットを通じて、リモートサーバー上でデータやアプリケーションを管理・提供するサービスや技術を指します。クラウドコンピューティングとも呼ばれ、以下のような特徴があります：\n\n1. **オンデマンドの自己サービス**：\n    ユーザーは、必要なコンピューティングリソース（サーバー、ストレージ、ソフトウェアなど）をインターネットを通じて、必要な時に必要な分だけ利用できます。\n\n2. **広範なネットワークアクセス**：\n    クラウドサービスは、様々なデバイス（スマートフォン、タブレット、ラップトップなど）を通じて、ネットワークからアクセス可能です。\n\n3. **リソースのプーリング**：\n    プロバイダーは、複数のユーザーの要求をサポートするために、計算リソースをプールし、効率的に利用します。ユーザーは、自分専用のリソースを所有しているわけではなく、共有リソースを利用します。\n\n4. **ラピッド・プロビジョニング**：\n    リソースは、通常、自動化されたプロセスを通じて、ほぼ瞬時に提供され、ユーザーは迅速に拡張や縮小が可能です。\n\n5. **メトリクスとモニタリング**：\n    クラウドプロバイダーは、リソースの使用状況を継続的に監視し、透明性を提供します。ユーザーは、使用状況を追跡し、コストを管理できます。\n\nクラウドは主に以下の3つのサービスモデルで提供されています：\n\n1. **IaaS（Infrastructure as a Service）**：\n    仮想化されたコンピューティングリソース（サーバー、ストレージ、ネットワークなど）を提供します。ユーザーは、オペレーティングシステムやアプリケーションを自分で管理します。\n\n2. **PaaS（Platform as a Service）**：\n    アプリケーション開発やデプロイメントのためのプラットフォームと環境を提供します。開発者は、プラットフォーム自体を管理する必要なく、アプリケーションに集中できます。\n\n3. **SaaS（Software as a Service）**：\n    アプリケーション自体をサブスクリプションベースで提供します。ユーザーは、アプリケーションを使用するためのインフラストラクチャやソフトウェアを管理する必要がありません（例：Google Workspace、Microsoft 365など）。\n\nクラウドは、柔軟性、コスト削減、スケーラビリティ、そして迅速なイノベーションを"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 8, "outputTokens": 512, "totalTokens": 520, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
```

- 気づき・疑問：コードの変化の出力について、GitHubにも同様の機能があるが、どのように変更前と変更後を確認しているのか知りたい（生成AIが発展する前からこのような機能があるためAIではない気がします）

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：発展1 
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
動作：確認済
公開範囲：ログイン制限
構成：AWSの各リソースを確認して記録
月額試算：入力8、出力512トークン
- AI ツールを使った箇所と、自分で確かめた範囲：短い質問をなげ、そのログを確認
- 気づき・疑問：CloudWatch Logsを確認することで、利用したモデル、トークン数、実行時間、メモリ使用量を把握できることが分かった。回答の終了理由（stopReason）が「max_tokens」であったことから、最大出力トークン数に到達して回答が途中で終了したことが分かった。初期化時間が記録されており、コールドスタートが発生していたことを確認した。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：maxtoken 512 -> 1024
- plan の差分（最後の行と、変わるリソース）："stopReason"が"max_tokens"から"end_turn"になった
- 変更の前後の結果（同じ質問での違い）：最大トークン数が512の時は回答が途中で切れていたが、1024に変更することで最後まで回答を得ることができた
- 戻し方と、戻した結果：index.py の maxTokens を1024から512に戻す

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：gemini-3.5-flash-lite
- API の仕様（認証・リクエストとレスポンスの形）：認証にはHTTPヘッダーの x-goog-api-key を使用した。リクエストは contents、parts、generationConfig を使用するJSON形式とした。また、会話履歴の assistant を model に変換した。レスポンスは candidates から回答本文を、usageMetadata からトークン数を取得した。
- API キーの渡し方：APIキーをSecrets Managerに保存し、Lambdaの環境変数にはシークレットのARNを設定し、Lambdaの実行ロールにAPIキーの取得権限を付与
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
2026-12-03T07:25:59.255000+00:00 2026/12/03/[$LATEST]34cc417752fd4279a33439674b6f67b0 Gemini usageMetadata: {"promptTokenCount": 6, "candidatesTokenCount": 460, "totalTokenCount": 466, "promptTokensDetails": [{"modality": "TEXT", "tokenCount": 6}], "serviceTier": "standard"}
2026-12-03T07:25:59.272000+00:00 2026/12/03/[$LATEST]34cc417752fd4279a33439674b6f67b0 REPORT RequestId: f8fbb4dc-52f0-40d0-ad55-3d798078764b        Duration: 4521.27 ms    Billed Duration: 4866 ms   Memory Size: 128 MB      Max Memory Used: 91 MB  Init Duration: 344.23 ms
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
- `terraform destroy` の最後の行：Destroy complete! Resources: 37 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
