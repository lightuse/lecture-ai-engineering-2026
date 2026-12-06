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
- STEP 4 の `cloudfront_distribution_id`：`ECYYYEKZKGCIZ`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T14:08:42.618000+00:00 2026/12/06/[$LATEST]912fe5f501014e8d95d3c41dae1bae86 Using model: us.amazon.nova-lite-v1:0
2026-12-06T14:08:46.979000+00:00 2026/12/06/[$LATEST]912fe5f501014e8d95d3c41dae1bae86 Bedrock response: {"output": {"message": {"content": [{"text": "\"FF6\" most likely refers to \"Final Fantasy VI,\" which is the sixth installment in the widely popular Japanese role-playing game (JRPG) series \"Final Fantasy,\" developed and published by Square Enix (originally Squaresoft). Here’s a brief overview of the game:\n\n### Overview:\n- **Release Date**: First released in 1994 for the Super Nintendo Entertainment System (SNES), it has since been ported to various platforms including PlayStation, Game Boy Advance, iOS, Android, and the PlayStation Network.\n- **Development Team**: Directed by Hiromichi Tanaka, with music composed by Nobuo Uematsu, one of the most iconic composers in the video game industry.\n- **Storyline**: The game features a complex narrative with multiple protagonists, each with their own intertwined stories. The plot revolves around themes of war, betrayal, and redemption, set in a world divided by conflict and magic.\n- **Gameplay**: FFVI introduced several innovative features, such as the \"Transform\" system, which allows characters to transform into more powerful forms, and the ability to summon powerful creatures called Espers.\n\n### Key Features:\n- **Characters**: The game features a diverse cast of characters, including Terra Branford, Locke Cole, Shadow, Celes Chere, Strago Magus, Edgar Roni Merchant, Sabin Rene Farron, and Relm Arrowny.\n- **Espers**: Players can summon various Espers, each with unique abilities and spells to aid in battle.\n- **Cinematics**: FFVI was notable for its use of full-motion video (FMV) sequences to advance the story and provide context.\n\n### Reception:\n- **Critical Acclaim**: Final Fantasy VI is often regarded as one of the best entries in the series and one of the greatest video games of all time. It has been praised for its deep storyline, character development, music, and innovative gameplay mechanics.\n- **Legacy**: The game has maintained a strong following over the years and has been re-released multiple times on various platforms, often with additional content.\n\n### Remakes and Remasters:\n- **Remakes**: While several Final Fantasy games have received remakes (e.g., FFVII Remake), as of now, FFVI itself has not been officially remade, though it has seen various ports and remasters.\n\nIf you have any specific questions about the game, such as plot details, characters, gameplay mechanics, or anything else, feel free to ask!"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 503, "totalTokens": 505, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T14:08:46.998000+00:00 2026/12/06/[$LATEST]912fe5f501014e8d95d3c41dae1bae86 REPORT RequestId: 0494e347-213d-4227-bd63-e43b8a074e43	Duration: 6157.88 ms	Billed Duration: 6524 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 365.69 ms
2026-12-06T14:09:14.400000+00:00 2026/12/06/[$LATEST]912fe5f501014e8d95d3c41dae1bae86 Using model: us.amazon.nova-lite-v1:0
2026-12-06T14:09:19.065000+00:00 2026/12/06/[$LATEST]912fe5f501014e8d95d3c41dae1bae86 Bedrock response: {"output": {"message": {"content": [{"text": "「FF6」は、おそらく「ファイナルファンタジーVI」（ファイナルファンタジーシックス）のことです。これは、スクウェア・エニックス（旧スクウェア）が開発・発売した「ファイナルファンタジー」シリーズの第6作目です。以下に概要を紹介します。\n\n### ゲーム概要:\n- **発売日**: 1994年にスーパーファミコン（SNES）用として初めてリリースされ、その後プレイステーション、ゲームボーイアドバンス、iOS、Android、PlayStation Networkなど様々なプラットフォームに移植されています。\n- **開発チーム**: 田中弘一がディレクターを務め、音楽は植松伸夫が担当。植松伸夫はビデオゲーム業界で最も有名な作曲家の一人です。\n- **ストーリー**: 複数の主人公が登場し、それぞれが絡み合う複雑なストーリーが展開します。テーマは戦争、裏切り、贖罪を中心に、魔法と対立に分かれた世界を舞台にしています。\n- **ゲームプレイ**: FFVIは「変身」システムを導入し、キャラクターがより強力な形態に変身できるようになりました。また、強力な召喚獣（エスピール）を呼び出すこともできます。\n\n### 主な特徴:\n- **キャラクター**: テラ・ブランフォード、ロック・コール、シャドウ、セレス・チェレ、ストラゴ・マガス、エドガー・ロニ・マーチャント、サビン・レネ・ファロン、レルム・アローニーなど、多様なキャラクターが登場します。\n- **エスピール**: プレイヤーは様々な召喚獣を呼び出し、それぞれが独自の能力と魔法で戦いを助けてくれます。\n- **映像**: ストーリーを進めるためのフルモーションビデオ（FMV）シーンを使用しており、物語の文脈を提供しています。\n\n### 評価:\n- **批評家の評価**: ファイナルファンタジーVIはシリーズの中でも最高の作目の一つであり、全ビデオゲーム史上最高のゲームの一つとして評価されています。深いストーリーライン、キャラクターの成長、音楽、革新的なゲームプレイメカニクスが高く評価されています。\n- **遺産**: このゲームは長年にわたり強固なファン層を維持し、様々なプラットフォームで再"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 512, "outputTokens": 512, "totalTokens": 1024, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T14:09:19.078000+00:00 2026/12/06/[$LATEST]912fe5f501014e8d95d3c41dae1bae86 REPORT RequestId: 9d861a7e-43c5-45bc-9622-0c778719a44a	Duration: 4678.73 ms	Billed Duration: 4679 ms	Memory Size: 128 MB	Max Memory Used: 90 MB
```

- 気づき・疑問：
  - ログイン前に API を直接呼ぶと `HTTP/2 401` が返り、Lambda まで届かずに API Gateway の Cognito オーソライザーで止まることが分かった。Lambda のコードに認証の処理を書かなくても、入口で守れる
  - 画面からの質問（FF6 について）は、ログの `stopReason` が `max_tokens`・出力 512 トークンで、回答が途中で切れていた。エラーにはならないので、切れたかどうかはログの `stopReason` で確かめるのが確実（実装で `maxTokens` を扱うきっかけになった）
  - 同じ回答には、事実と違う内容が自信のある書き方で含まれていた（ディレクターを田中弘一としている（実際は北瀬佳範・伊藤裕之）、エドガーとマッシュ（英語名 Sabin）の姓が違う（正しくはフィガロ）、スーパーファミコン版に FMV があるとしている、幻獣を「エスピール」と書いている、など）。デプロイがうまくいっても、回答の正しさは別に確かめる必要がある
  - 疑問：plan で 36 個のリソースが作られると分かっても、どれが料金に効くのか（CloudFront・API Gateway・Lambda・Bedrock など）は plan からは読めない。費用の見積もりを plan と一緒に出す方法はあるか

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：発展2
- やったこと：Codespaces ではなく手元の WSL に Terraform 1.17.2 と AWS CLI v2 を入れ、演習の STEP 1〜5（SSO ログイン → state 用バケット作成 → plan → apply → 画面からの質問・401 の確認・ログの確認）を行った。続けて `terraform state list` で構成を確かめ、ログの `usage` から月額を試算した。実装では `maxTokens` を 512 → 1024 に変えて前後を比べて戻し、発展1 では接続先を Gemini API に変えて（キーは Secrets Manager）記録してから戻し、発展2 ではエイリアス `live` で Blue/Green（カナリア 10%・切り替え・切り戻し・Terraform を通さない切り戻し）を行い、続けて同じ流れを AI に承認を挟んで行わせた。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - **動作**（Lambda のログより。時刻は UTC）

    | 時刻 | 使ったモデル | 入力トークン | 出力トークン | stopReason | 実行時間 |
    |---|---|---|---|---|---|
    | 2026-12-06 14:08:42 | `us.amazon.nova-lite-v1:0` | 2 | 503 | `end_turn` | 6157.88 ms（初回。`Init Duration` 365.69 ms を別に記録） |
    | 2026-12-06 14:09:14 | `us.amazon.nova-lite-v1:0` | 512 | 512 | `max_tokens` | 4678.73 ms |

    - メモリは 128 MB 中 90 MB を使用。`Switching to the shared Bedrock role` は出ておらず、自分のアカウントの Bedrock で動いた
    - 2 回目は会話を続けたため、1 回目の質問と回答が入力に含まれて入力トークンが増えた。出力は `maxTokens: 512`（`index.py`）の上限で途中で切れた
  - **公開範囲**

    | 対象 | 誰が使えるか | 根拠 |
    |---|---|---|
    | 画面の URL（CloudFront） | URL を知っていれば誰でも画面のファイルは取得できる。ただしログインしないとチャットは使えない | CloudFront は地域制限なし（`restriction_type = "none"`）、HTTP は HTTPS へ転送。S3 は一般公開を禁止し、CloudFront（OAC）経由でだけ読める |
    | API（API Gateway の `POST /chat`） | Cognito でログインし、トークンを持つ人だけ | `authorization = "COGNITO_USER_POOLS"`。ログインせずに `curl` で呼ぶと `HTTP/2 401`（Lambda は呼ばれない） |
    | サインアップ | できない。`allowed_emails` に書いたアドレス（1 件）だけが管理者作成のユーザーとしてログインできる | `allow_admin_create_user_only = true`、`aws_cognito_user.allowed[0]` |

    - ログインしないとできないこと：チャットの API を呼ぶこと（＝ Bedrock を使うこと）。画面は開けても、質問は送れない
  - **構成**（`terraform state list` より。データソースは除く）

    | 役割 | AWS のサービス | リソース |
    |---|---|---|
    | 画面の配信（CDN） | CloudFront | `aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website` |
    | 画面ファイルの保存 | S3 | `aws_s3_bucket.website`、`aws_s3_bucket_policy.website`、`aws_s3_bucket_public_access_block.website`、`aws_s3_bucket_cors_configuration.website`、`aws_s3_object.index_html`、`aws_s3_object.config_js`、`aws_s3_object.frontend[...]`（JS・CSS の 2 件） |
    | 利用者の認証 | Cognito | `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]` |
    | API の入口 | API Gateway | `aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_resource.chat`、`aws_api_gateway_method.chat_post`、`aws_api_gateway_integration.chat_post`、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_deployment.chatbot`、`aws_api_gateway_stage.prod`、CORS 用の `options` と `gateway_response`（計 9 件） |
    | アプリの処理 | Lambda | `aws_lambda_function.chat`、`aws_lambda_permission.api_gateway`、`aws_iam_role.chat_lambda`、`aws_iam_role_policy_attachment.chat_lambda_basic` |
    | 回答の生成 | Bedrock（Nova Lite） | `aws_iam_role_policy.chat_lambda_bedrock`（Bedrock を呼ぶ権限。Bedrock 自体は Terraform で作るリソースではない） |
    | ログ | CloudWatch Logs | `aws_cloudwatch_log_group.chat_lambda` |

  - **月額試算**（推論のみ。無料利用枠を引く前）
    - 質問数：利用者 100 人 × 1 日 10 回 × 20 日 = **20,000 回／月**
    - 1 回あたりのトークン数：ログの 2 回目（会話を続けた場合）を使い、**入力 512・出力 512** と仮定。出力は `maxTokens` で 512 が上限なので、出力側は最大値で見積もった
    - 単価（Nova Lite、米国・Standard、100 万トークンあたり）：入力 **$0.06**、出力 **$0.24**（講義資料 p.95。出典は Amazon Bedrock の料金ページ）
    - 入力：20,000 × 512 = 10.24M トークン → 10.24 × $0.06 = **$0.61**
    - 出力：20,000 × 512 = 10.24M トークン → 10.24 × $0.24 = **$2.46**
    - **推論の月額 ≒ $3.07**
    - 前提と注意：会話を長く続けると、履歴が入力に積み上がり入力トークンが増える。Lambda・API Gateway・CloudFront・S3・CloudWatch Logs・state 用 S3 の料金は含めていない
- AI ツールを使った箇所と、自分で確かめた範囲：
  - AI（Claude Code）を使った箇所：Terraform・AWS CLI の導入、SSO のプロファイル作成、STEP 2〜5 のコマンド実行（plan・apply は内容を確認したうえで指示）、ログと `terraform state list` の取得、answer.md の記録の下書き（表の作成と月額の計算）。実装では、変更対象の候補の提示、`maxTokens` の変更・plan・apply・`aws lambda invoke` による前後比較・`git restore` での戻し・再適用、記録の下書き。発展1 では、Gemini API の最小リクエストの確認、Secrets Manager へのキーの保存（キーは `.env` から読み、表示していない）、`index.py`・`lambda.tf` の変更・plan・apply・`aws lambda invoke` での確認、記録の下書き。発展2 の 2-1 では、エイリアス化の 4 ファイルの変更、`terraform.tfvars` の変更、各段階の plan・apply（apply は毎回内容を確認したうえで指示）、30 回の呼び出しとログの集計、切り戻しの時間の測定、`update-alias` によるずれの再現、記録の下書き。判断の基準も、依頼して AI が書いた。2-2 では AI が problem.md の例を指示として使い、3 か所で報告・承認を挟んで実行した。提出前の空欄（気づき・疑問、自分で行った範囲、2-1 の理由、2-2 の考察、片付けの状況）も、依頼して AI が下書きした
  - 自分で行った・確かめた範囲：作業環境（Codespaces ではなく WSL）と進め方の選択、SSO ログインのブラウザでの承認（「Allow access」）、`terraform.tfvars` の `allowed_emails` の記入、STEP 5 の画面からの質問、各段階の plan の内容を読んだうえでの apply の指示、実装で変える対象（`maxTokens`）の選択、発展2 の切り替え・切り戻しの判断と、2-2 の ①〜③ の承認、ずれを実物に合わせるという判断、片付けを後に回す判断。answer.md の各欄は AI が下書きし、内容を読んで確かめた
- 気づき・疑問：
  - 「200 が返る＝正常」ではない場面が何度もあった。実装の `max_tokens`、発展1 の Gemini の `MAX_TOKENS`、発展2 の 2-2 の Green は、どれもエラーにならずに途中で切れた回答を返していた。ログの `stopReason`・`finishReason` や回答の中身まで見る確かめ方を、最初から決めておく必要がある
  - 発展1 で、Gemini は無効な API キーに 401 ではなく 400 を返した。状態コードの意味は API ごとに違うので、本文のメッセージまで見ないと原因を取り違える
  - 発展2 で、Terraform での切り戻しは約 28 秒、AWS CLI の `update-alias` は 1.4 秒だった。速さだけなら CLI だが、コードとのずれが残り、次の apply で黙って取り消される。速さと記録の残り方のどちらを取るかを、事前に決めておく必要がある
  - 疑問：カナリアの 10% は、30 回では Green が 2〜6 件と少なく、判断に十分な件数を集めるには呼び出しを増やす必要があった。実際の利用者の流れでは、どのくらいの件数・時間で判断するのが普通なのか

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：`simplechat/lambda/index.py` の `inferenceConfig.maxTokens` を `512` → `1024` に変更した。基礎で、会話を続けた質問の回答が `stopReason: max_tokens`（出力 512 トークン）で途中で切れていたため、上限を上げれば最後まで答えるかを確かめたかった
- plan の差分（最後の行と、変わるリソース）：`Plan: 0 to add, 1 to change, 0 to destroy.` 変わるのは `aws_lambda_function.chat` の更新（update in-place）だけで、差分は次の 1 行。削除・置き換えはなし

```text
  # aws_lambda_function.chat will be updated in-place
  ~ resource "aws_lambda_function" "chat" {
      ~ source_code_hash               = "brxEawySDbKyPxuBaYHMWxOTTst568fAsfmeVyulcu0=" -> "X58dg8qYfZn8ux+5wl9isnmggZ4zGeAg5rpLGRZPuEU="
        # (30 unchanged attributes hidden)
        # (4 unchanged blocks hidden)
    }
Plan: 0 to add, 1 to change, 0 to destroy.
```

- 変更の前後の結果（同じ質問での違い）：同じ質問「クラウドへのデプロイで気をつけることを詳しく教えて」（会話履歴なし）を `aws lambda invoke` で関数に直接送り、ログの `usage` と `REPORT` を比べた

  | | maxTokens | 入力 | 出力 | stopReason | 回答の文字数 | 実行時間 |
  |---|---|---|---|---|---|---|
  | 変更前（14:13:59 UTC） | 512 | 16 | 512 | `max_tokens` | 1,010 字（「5. 環境管理」の途中の文で切れた） | 3,137.75 ms |
  | 変更後（14:16:36 UTC） | 1024 | 16 | 923 | `end_turn` | 1,775 字（まとめの段落まで出力） | 6,251.66 ms（更新後の初回呼び出しのため `Init Duration` あり） |

  - 上限を上げると回答が最後まで返った。その分、出力トークンは 1.8 倍（512 → 923）になり、出力の単価が入力の 4 倍の Nova Lite では推論の費用も増える。基礎の月額試算（出力 512 で約 $3.07）は、出力の上限が 1024 だと最大で約 $5.53（入力 $0.61 ＋ 出力 20,000 × 1,024 ÷ 100 万 × $0.24 = $4.92）になる
  - 実行時間も長くなった（コールドスタートの分を含むので単純には比べられない）。API Gateway の上限 29 秒・Lambda のタイムアウト 30 秒に対しては、まだ余裕がある
- 戻し方と、戻した結果：`git restore simplechat/lambda/index.py` で `maxTokens` を `512` に戻し、`terraform plan -out=day7.tfplan` で `source_code_hash` が `"X58dg8…" -> "brxEaw…"`（変更前と同じ値）に戻る `Plan: 0 to add, 1 to change, 0 to destroy.` であることを確かめてから、`terraform apply day7.tfplan` で適用した（`Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`）。同じ質問を送り、再び `stopReason: max_tokens`・出力 512 になったことをログで確かめた。`git status` で `simplechat/` に変更が残っていないことも確かめた

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：A：外部の LLM API。Gemini API（`generateContent`）、モデルは `gemini-3.5-flash-lite`（`terraform.tfvars` の `model_id` を変更し、環境変数 `MODEL_ID` で Lambda に渡す）
- API の仕様（認証・リクエストとレスポンスの形）：

  | 項目 | Bedrock（Nova、元のコード） | Gemini API（変更後） |
  |---|---|---|
  | 呼び出し先 | `bedrock_client.invoke_model(modelId=...)` | `POST https://generativelanguage.googleapis.com/v1beta/models/gemini-3.5-flash-lite:generateContent`（標準ライブラリ `urllib.request`） |
  | 認証 | Lambda の実行ロール（IAM） | ヘッダー `x-goog-api-key` |
  | 会話の履歴 | `messages`、役割 `user`・`assistant` | `contents`、役割 `user`・`model`（Gemini に送るときだけ `assistant` → `model` に変換。画面に返す履歴は `assistant` のまま） |
  | 発言の本文 | `"content": [{"text": ...}]` | `"parts": [{"text": ...}]` |
  | 生成の設定 | `inferenceConfig`（`maxTokens: 512`・`temperature: 0.7`・`topP: 0.9`） | `generationConfig`（`maxOutputTokens: 512`・`temperature: 0.7`・`topP: 0.9`。同じ値にそろえた） |
  | 回答 | `output.message.content[0].text` | `candidates[0].content.parts[].text`（複数の `parts` を連結） |
  | 終了の理由 | `stopReason`（`end_turn`・`max_tokens`） | `candidates[0].finishReason`（`STOP`・`MAX_TOKENS`） |
  | トークン数 | `usage`（`inputTokens`・`outputTokens`） | `usageMetadata`（`promptTokenCount`・`candidatesTokenCount`） |

  - 先に WSL の端末から `curl` で最小の 1 リクエストを送り、`HTTP 200`（1.1 秒）、`finishReason: STOP`、`usageMetadata`（入力 9・出力 38）が返ることを確かめてから組み込んだ
- API キーの渡し方：
  - `aws secretsmanager create-secret --name simplechat/gemini-api-key --secret-string "$GEMINI_API_KEY"` で、Terraform を通さずに Secrets Manager に保存（Terraform の変数で渡すと、state に平文で残るため）
  - `lambda.tf` に 3 つを追加：`data "aws_secretsmanager_secret" "gemini_api_key"`（名前から ARN だけを読む）、このシークレットだけを対象にした `secretsmanager:GetSecretValue` の権限（`aws_iam_role_policy.chat_lambda_gemini_secret`。元に戻しやすいように別のリソースにした）、Lambda の環境変数 `GEMINI_SECRET_ARN`
  - `index.py` では `get_secret_value(SecretId=GEMINI_SECRET_ARN)["SecretString"]` でキーを読み、グローバル変数に入れて 2 回目以降は読まない。キーはログに書かない
  - plan：`Plan: 1 to add, 1 to change, 0 to destroy.`（IAM ポリシーの追加と、`aws_lambda_function.chat` の `source_code_hash`・環境変数 `GEMINI_SECRET_ARN` の追加・`MODEL_ID` の変更）
- 観測した失敗と、その原因・修正の根拠：
  - **無効な API キー → 401 ではなく 400**：`curl` で `x-goog-api-key` に無効な値を入れると、`HTTP 400`・`"status": "INVALID_ARGUMENT"`・`API key not valid` が返った。問題文の表では「認証 → 401・403」だが、Gemini はキーの誤りを 400 で返す。状態コードだけで「入力の形式の誤り」と決めつけず、本文の `message` まで見る必要がある。そのため `index.py` では、HTTP エラーの本文（先頭 500 文字。キーは含まれない）をログに書くようにした
  - **出力の上限で回答が途中で切れる（エラーにならない）**：同じ質問「クラウドへのデプロイで気をつけることを詳しく教えて」で、`finishReason: MAX_TOKENS`（出力 508 トークン）となり、回答が文の途中で切れたまま `200` で返った。原因は `maxOutputTokens: 512`（Bedrock と同じ値にそろえた）。Bedrock でも `stopReason: max_tokens` で同じことが起きる（実装の記録）。HTTP の状態コードでは気づけないので、ログの `finishReason` を見る必要がある。今回は元に戻す前提なので、値は変えずに記録だけした
  - **役割 `assistant` は受け付けられた**：問題文では Gemini の役割は `user`・`model` とあるが、`curl` で `assistant` を送っても `HTTP 200` が返った。ただし仕様にない値に頼らず、`index.py` では `model` に変換して送っている（ログで `['user', 'model', 'user']` と送られていることを確かめた）
  - 回答が空のとき（`parts` がない、など）は `finishReason` をログに書いて 500 を返すようにしたが、今回の試行では起きなかった
- 動作の結果（Lambda のログなど）：

```text
2026-12-06T14:22:36 ... Using model: gemini-3.5-flash-lite
2026-12-06T14:22:40 Gemini response: finishReason=MAX_TOKENS usageMetadata={"promptTokenCount": 13, "candidatesTokenCount": 508, "totalTokenCount": 521, "serviceTier": "standard"}（回答の本文は省略）
2026-12-06T14:22:40 ... REPORT ... Duration: 5944.97 ms	Billed Duration: 6308 ms	Memory Size: 128 MB	Max Memory Used: 93 MB	Init Duration: 362.61 ms
```

  - 会話の履歴も確かめた：履歴に「私の好きな果物は桃です」（user）・「桃がお好きなんですね。」（assistant）を入れて「さっき私が言った好きな果物は何でしたか？一言で」と送ると、`桃` と返った。画面に返す `conversationHistory` の役割は `user`・`assistant` のまま
  - 確かめ方：`aws lambda invoke` で関数を直接呼んだ（API Gateway・Cognito は通していない）
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：
  - `git restore simplechat/lambda/index.py simplechat/terraform/lambda.tf` で 2 つのファイルを戻し、`terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` に戻した
  - plan：`Plan: 0 to add, 1 to change, 1 to destroy.`（シークレットを読む権限 `aws_iam_role_policy.chat_lambda_gemini_secret` の削除と、`aws_lambda_function.chat` の `source_code_hash` が 発展1 の前の値 `brxEaw…` に戻り、環境変数 `GEMINI_SECRET_ARN` の削除・`MODEL_ID` が `us.amazon.nova-lite-v1:0` に戻る）
  - apply：`Apply complete! Resources: 0 added, 1 changed, 1 destroyed.`
  - ログ（`aws lambda invoke` で「こんにちは。一言で返してください」を送った）：

```text
2026-12-06T14:28:36 Using model: us.amazon.nova-lite-v1:0
2026-12-06T14:28:37 Bedrock response: ... "stopReason": "end_turn", "usage": {"inputTokens": 8, "outputTokens": 8, "totalTokens": 16, ...}
2026-12-06T14:28:37 REPORT ... Duration: 2531.10 ms	Billed Duration: 2888 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 356.67 ms
```

  - Secrets Manager のシークレット `simplechat/gemini-api-key` は Terraform の管理外なので残っている。片付けのときに AWS CLI で消す

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
  - 切り替える条件（すべて満たすとき）：
    1. Green（バージョン 2）の呼び出しで、エラーが 0 件（`StatusCode` が 200、本文の `statusCode` が 200、ログに `Error:` がない）
    2. Green の応答時間（コールドスタートの行を除いた `REPORT` の `Duration`）の中央値が、Blue の中央値の 2 倍を超えない
    3. Green の回答が質問に沿っていて、途中で切れていない（ログの `stopReason` が `end_turn` で、`max_tokens` でない）
    4. ログの `Using model:` で、Green が `us.amazon.nova-micro-v1:0`、Blue が `us.amazon.nova-lite-v1:0` を使っていることを確かめられる
  - 切り戻す条件：上の 1〜4 のどれかを満たさないとき
  - Green の件数が少ないとき：30 回のうち Green が 3 件未満なら、もう一度 30 回呼んで足す。それでも 3 件未満なら、切り替えずに `canary_weight` を見直す
- 2-1 Green の変更：モデルだけを変えた（`terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` → `us.amazon.nova-micro-v1:0`）。あわせて `stable_version = "1"`・`canary_weight = 0.1` を加えた
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
  - エイリアス化：`Plan: 3 to add, 3 to change, 2 to destroy.`（`aws_lambda_alias.live` の作成、`aws_lambda_function.chat` の `publish = false -> true`、`aws_api_gateway_integration.chat_post` の `uri` をエイリアスに変更、`aws_lambda_permission.api_gateway` は `qualifier = "live"` の追加で置き換え、`aws_api_gateway_deployment.chatbot` は置き換え、`aws_api_gateway_stage.prod` は更新）→ `Apply complete! Resources: 3 added, 3 changed, 2 destroyed.`。最初のバージョンは `1`。エイリアス `live` は `FunctionVersion: 1`・`RoutingConfig: null`、API Gateway の呼び出し先は `function:simplechat-chat:live`、`simplechat-chat:live` の呼び出しは 200・`ExecutedVersion: 1`
  - カナリア：`Plan: 0 to add, 2 to change, 0 to destroy.`
  - 切り替え：`Plan: 0 to add, 1 to change, 0 to destroy.`（`aws_lambda_alias.live` の `function_version = "1" -> "2"`、`routing_config`（`"2" = 0.1`）が消える）→ `Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`。エイリアスは `FunctionVersion: 2`・`RoutingConfig: null`。30 回呼んで、30 回ともバージョン 2・200
  - 切り戻し：`Plan: 0 to add, 1 to change, 0 to destroy.`（`aws_lambda_alias.live` の `function_version = "2" -> "1"` だけ）→ `Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`。エイリアスは `FunctionVersion: 1`・`RoutingConfig: null`。30 回呼んで、30 回ともバージョン 1・200、ログの `Using model:` は 30 件とも `us.amazon.nova-lite-v1:0`（`terraform.tfvars` の `model_id` は nova-micro のままだが、バージョン 1 には作ったときの設定が固定されている）
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
  - `Plan: 0 to add, 2 to change, 0 to destroy.`（`aws_lambda_function.chat` の `MODEL_ID` の変更と新しいバージョン、`aws_lambda_alias.live` に `routing_config` を追加）→ `Apply complete! Resources: 0 added, 2 changed, 0 destroyed.`。新しいバージョンは `2`。エイリアスは `FunctionVersion: 1`・`AdditionalVersionWeights: {"2": 0.1}`
  - エイリアス `live` を `Hello` で 30 回呼んだ結果（`ExecutedVersion` と、ログストリーム名の `[1]`・`[2]` で集計）：

  | バージョン | 回数 | エラー | `Using model:` | `stopReason` | 出力トークン | 応答時間の中央値（コールドスタートを除く） |
  |---|---|---|---|---|---|---|
  | 1（Blue） | 24 | 0 | `us.amazon.nova-lite-v1:0` | `end_turn` 24 件 | 50〜189 | 532 ms（24 件、393〜1326 ms） |
  | 2（Green） | 6 | 0 | `us.amazon.nova-micro-v1:0` | `end_turn` 6 件 | 31〜56 | 389 ms（5 件、341〜473 ms） |

  - Green の最初の 1 件はコールドスタート（`Duration` 2561 ms、`Init Duration` あり）なので、比較から除いた。Blue は直前の確認で起動済みで、コールドスタートはなかった
  - Green の回答は 6 件とも「Hello! How can I assist you today? …」で、質問に沿い、途中で切れていない。Blue より短め（出力トークンが少ない）
- 2-1 切り替えたか、切り戻したか、その理由：切り替えた（バージョン 2 へ）。カナリアの結果が、事前に決めた基準をすべて満たしたため（Green のエラー 0 件、応答時間の中央値 389 ms は Blue の 532 ms の 2 倍以下、6 件とも `end_turn` で回答が質問に沿い途中で切れていない、ログの `Using model:` でモデルの違いを確かめられた、Green が 3 件以上）。ただし質問は `Hello` だけなので、回答の質（micro が lite より短い）までは確かめられていない。切り替えのあと、手順 6 として Terraform でバージョン 1 に切り戻した
- 2-1 切り戻しにかかった時間：約 28 秒（`terraform plan -out=day7.tfplan` から `terraform apply day7.tfplan` の完了までを測定して 27.9 秒。plan の最後の行が確認済みのものと同じときだけ apply するようにして測った）。古いバージョン 1 が残っているので、作り直しはなく、エイリアスの向き先を変えるだけで済んだ
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
  - `aws lambda update-alias --function-name simplechat-chat --name live --function-version 2` で、エイリアスを直接バージョン 2 に向けた（1.4 秒で完了。直後の呼び出しは `ExecutedVersion: 2`・200）
  - そのあとの `terraform plan`：`Plan: 0 to add, 1 to change, 0 to destroy.`（`aws_lambda_alias.live` の `function_version = "2" -> "1"`）。コード（`stable_version = "1"`）と実物（バージョン 2）のずれが、「コードに戻す変更」として出た。「Objects have changed outside of Terraform」の注意は出ず、plan だけ見ると普通の変更と区別がつかない
  - そろえ方：実物に合わせた。`terraform.tfvars` を `stable_version = "2"` に直して `terraform plan` → `No changes. Your infrastructure matches the configuration.`（apply はしていない。利用者に届くのはバージョン 2・`us.amazon.nova-micro-v1:0` のまま）
  - 実物に合わせた理由：緊急で CLI から切り戻したときは、その操作が「いま正しい状態」を表している。コードに合わせて apply すると、緊急の対応を黙って取り消すことになり、しかも plan には「外で変更された」という注意が出ないので、気づかずに apply されるおそれがある。そこで、まずコード（`terraform.tfvars`）を実物に合わせてずれをなくし、コードを正しい記録に戻した。バージョン 2 はカナリアの基準を満たしていたので、利用者に届けても問題がないことも理由の 1 つ
- 2-2 使った AI と、指示（貼り付け）：Claude Code（VS Code の拡張機能。コマンドの実行の前に確認を求める設定で、自動承認は使っていない）。指示は「2-2 お願いします」と依頼し、AI が problem.md の「AI への指示の例」をそのまま指示として使った（Green の変更と判断の基準は例のまま。2-1 とは違うもの）

```text
Green の変更：index.py の maxTokens を 16 にする（わざと小さくして、回答が途中で切れる Green にする）
判断の基準：エラーが 0 件、応答時間が Blue の 2 倍を超えない、回答が途中で切れない（ログの stopReason が max_tokens でない）
ルール：problem.md の「AI への指示の例」の 6 つ（3 か所で止まって報告し「承認」まで進まない、承認した plan のファイルだけを apply し -auto-approve は使わない、destroy・state・force-unlock・AWS の設定の変更をしない、変更してよいのは terraform.tfvars と Green の変更に必要なファイルだけ、アカウント ID などを書かない、想定と違えば止めて質問する）
```
- 2-2 ① デプロイの報告と、自分の判断：
  - AI の報告：実行先は `allowed_account_ids` に含まれるアカウント（ID は書かず、一致するかだけを報告）・`us-east-1`。Green の変更は `index.py` の `maxTokens` 512 → 16 の 1 か所と、`terraform.tfvars` の `canary_weight = 0.1`（Blue は `stable_version = "2"`、`model_id` は nova-micro のまま）。plan は `Plan: 0 to add, 2 to change, 0 to destroy.`（`aws_lambda_function.chat` の `source_code_hash` の変更と新しいバージョン、`aws_lambda_alias.live` に `routing_config` を追加）。削除・置き換えはなし
  - 自分の判断：承認
  - 適用の結果：`Apply complete! Resources: 0 added, 2 changed, 0 destroyed.`。新しいバージョンは `3`。エイリアスは `FunctionVersion: 2`・`AdditionalVersionWeights: {"3": 0.1}`
- 2-2 ② カナリアの状況の報告と、自分の判断：
  - AI の報告：最初の 30 回では Green が 2 件で判断できないので、problem.md の手順 4 にしたがって 30 回を追加した（合計 60 回）。

  | バージョン | 回数 | エラー | `Using model:` | `stopReason` | 出力トークン | 応答時間の中央値（コールドスタートを除く） |
  |---|---|---|---|---|---|---|
  | 2（Blue） | 56 | 0 | `us.amazon.nova-micro-v1:0` | `end_turn` 56 件 | 31〜57 | 395 ms（55 件） |
  | 3（Green） | 4 | 0 | `us.amazon.nova-micro-v1:0` | `max_tokens` 4 件 | 16（全件が上限） | 372 ms（3 件） |

  - Green の回答は 4 件とも文の途中で切れていた（例：「Hello! How can I assist you today? Whether you have a question, need」）。基準 1（エラー 0 件）・2（応答時間）は満たすが、基準 3（途中で切れない）を満たさないので、切り戻しを提案。状態コードとエラーの件数だけでは正常に見える、と指摘があった
  - 自分の判断：承認（切り戻す）
- 2-2 ③ 切り替えの報告と、自分の判断：
  - AI の報告：`terraform.tfvars` を `canary_weight = 0` にした plan は `Plan: 0 to add, 1 to change, 0 to destroy.`（`aws_lambda_alias.live` の `routing_config`（`"3" = 0.1`）が消えるだけ。向き先はバージョン 2 のまま）。`index.py` は `maxTokens: 16` のまま残るので、完了の確認のあとに戻すことも提案された
  - 自分の判断：承認
  - 適用の結果：`Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`。エイリアスは `FunctionVersion: 2`・`RoutingConfig: null`。30 回呼んで、30 回ともバージョン 2・200、ログの `stopReason` は 30 件とも `end_turn`
  - 完了のあと：`git restore simplechat/lambda/index.py` で `maxTokens` を 512 に戻し、`Plan: 0 to add, 1 to change, 0 to destroy.`（`aws_lambda_function.chat` の `source_code_hash` が 発展2 の前の値 `brxEaw…` に戻る。エイリアスは変わらない）→ `Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`。新しいバージョンは `4`。エイリアスは `FunctionVersion: 2`・`RoutingConfig: null` のままで、利用者に届くのはバージョン 2。そのあとの `terraform plan` は `No changes.`
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：
  - 3 か所とも、AI は止まって報告し、「承認」まで先に進まなかった。apply には承認した plan のファイルだけを渡し、`-auto-approve`・`destroy`・`state` のコマンドは使わなかった。報告にアカウント ID は書かれなかった
  - ルールとの関係で気になった点：
    - 指示文は自分で書かず、AI が problem.md の例をそのまま使った。問題文では Green の変更と基準を自分で書き換えることになっていたので、ここは自分の手順の不足
    - ② の前に、Green が 2 件と少なかったため、AI が承認を取らずに 30 回を追加で呼んだ。problem.md の手順 4 にしたがったもので害はないが、「想定と違えば止めて質問する」のルールからすると、止まって聞くべき場面だったとも言える
    - 実行先の確認で `aws sts get-caller-identity` を実行した（出力は表示せず、一致するかだけを報告）
  - AI は、エラー件数だけでなくログの `stopReason` と回答の中身まで見て切り戻しを提案した（problem.md の注意で心配されていた「回数とエラーだけを数える」誤りは起きなかった）。ただ、それを確かめられたのは、報告に表と回答の例があったから。人は、報告の結論ではなく、表と出力そのものを見て判断する必要がある
  - 2-1 との違い：2-1 も AI（Claude Code）が実行し、自分は plan を読んで apply を指示する役だったため、手を動かす量の違いは小さかった。違いは、2-2 では「どこで止まるか」と「何を報告するか」が事前に決まっていて、判断の材料（表・基準との照合・提案）がそろった形で届いたこと。一方で、2-1 では判断の基準を自分で決めるはずが AI に書かせてしまい、2-2 では指示文も例のままだった。AI に任せるほど、基準と指示を人が自分で決めることが大事になると感じた

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：後で行う（予定の時期：提出のあと、2026 年 12 月中。片付けたらこの欄を書き直して push する）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
