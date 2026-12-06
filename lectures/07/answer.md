# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：# aws_lambda_function.chat will be created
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

  # aws_lambda_permission.api_gateway will be created
  + resource "aws_lambda_permission" "api_gateway" {
      + action              = "lambda:InvokeFunction"
      + function_name       = "simplechat-chat"
      + id                  = (known after apply)
      + principal           = "apigateway.amazonaws.com"
      + region              = "us-east-1"
      + source_arn          = (known after apply)
      + statement_id        = "AllowAPIGatewayInvoke"
      + statement_id_prefix = (known after apply)
    }

  # aws_s3_bucket.website will be created
  + resource "aws_s3_bucket" "website" {
      + acceleration_status         = (known after apply)
      + acl                         = (known after apply)
      + arn                         = (known after apply)
      + bucket                      = (known after apply)
      + bucket_domain_name          = (known after apply)
      + bucket_namespace            = (known after apply)
      + bucket_prefix               = "simplechat-web-"
      + bucket_region               = (known after apply)
      + bucket_regional_domain_name = (known after apply)
      + force_destroy               = true
      + hosted_zone_id              = (known after apply)
      + id                          = (known after apply)
      + object_lock_enabled         = (known after apply)
      + policy                      = (known after apply)
      + region                      = "us-east-1"
      + request_payer               = (known after apply)
      + tags_all                    = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + website_domain              = (known after apply)
      + website_endpoint            = (known after apply)

      + cors_rule (known after apply)

      + grant (known after apply)

      + lifecycle_rule (known after apply)

      + logging (known after apply)

      + object_lock_configuration (known after apply)

      + replication_configuration (known after apply)

      + server_side_encryption_configuration (known after apply)

      + versioning (known after apply)

      + website (known after apply)
    }

```text

```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`："E2JZ5VFRWGHH1Q"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：@fuyuUSG ➜ /workspaces/lecture-ai-engineering-2026/simplechat/terraform (lec07) $ aws logs tail "/aws/lambda/$(terraform output -raw chat_lambda_function_name)" --since 10m \
  --filter-pattern '?"Using model" ?"Bedrock response" ?REPORT'
2026-12-06T16:43:05.111000+00:00 2026/12/06/[$LATEST]c3277307c237496e9f701493c9272c64 Using model: us.amazon.nova-lite-v1:0
2026-12-06T16:43:09.217000+00:00 2026/12/06/[$LATEST]c3277307c237496e9f701493c9272c64 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできますか？何か質問や話したいことがありますか？日本語でのおしゃべりを楽しくしましょう！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 34, "totalTokens": 36, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T16:43:09.219000+00:00 2026/12/06/[$LATEST]c3277307c237496e9f701493c9272c64 REPORT RequestId: e7ca56de-f285-4bf9-a799-f1e15a8d19c6  Duration: 5979.59 ms    Billed Duration: 6334 ms        Memory Size: 128 MB  Max Memory Used: 92 MB   Init Duration: 354.22 ms
2026-12-06T16:45:30.890000+00:00 2026/12/06/[$LATEST]c3277307c237496e9f701493c9272c64 Using model: us.amazon.nova-lite-v1:0
2026-12-06T16:45:31.640000+00:00 2026/12/06/[$LATEST]c3277307c237496e9f701493c9272c64 Bedrock response: {"output": {"message": {"content": [{"text": "申し訳ありませんが、リアルタイムの情報にアクセスする能力がありません。天気については、天気予報ウェブサイトやアプリ、またはお手元のニュース番組などで最新の情報を確認することをお勧めします。東京の天気は季節によって大きく変わりますから、外出の際は天気予報をチェックすることを忘れずに！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 49, "outputTokens": 78, "totalTokens": 127, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T16:45:31.650000+00:00 2026/12/06/[$LATEST]c3277307c237496e9f701493c9272c64 REPORT RequestId: 5230cb34-dfc6-4ffb-a78e-3113bc8efbcb  Duration: 760.42 ms     Billed Duration: 761 ms Memory Size: 128 MB     Max Memory Used: 92 MB
2026-12-06T16:45:59.523000+00:00 2026/12/06/[$LATEST]c3277307c237496e9f701493c9272c64 Using model: us.amazon.nova-lite-v1:0
2026-12-06T16:46:03.503000+00:00 2026/12/06/[$LATEST]c3277307c237496e9f701493c9272c64 Bedrock response: {"output": {"message": {"content": [{"text": "もちろん、日本のロックバンドについてお話ししましょう！日本には多様なロックバンドがあり、それぞれ独自のスタイルと音楽性を持ち、豊かな音楽文化を形成しています。\n\n### 代表的な日本のロックバンド\n\n#### 1. **BOØWY（布谷）\nBOØWYは1980年代にデビューしたバンドで、日本のロック史に大きな影響を与えました。彼らの音楽はパンクやハードロックの影響を強く受け、力強いボーカルと激しいギターサウンドが特徴です。代表曲には「B・BLUE」「ONLY YOU」などがあります。\n\n#### 2. **X JAPAN（エックスジャパン）\nX JAPANは、1980年代後半にデビューし、ヴィジュアル系ロックの代表的なバンドとして知られています。YOSHIKIのドラマーとしての才能と、HYDEのボーカリストとしての魅力は、日本国内外で多くのファンを獲得しました。代表曲には「ROSE OF PAIN」「Forever Love」などがあります。\n\n#### 3. **B'z（ビーズ）\nB'zは、松本孝弘（ギター）と稲葉浩志（ボーカル）による日本のロックデュオです。1988年のデビュー以来、長年にわたって安定した人気を誇り、数多くのヒット曲を生み出しています。代表曲には「B・U・G」「イチジュウイチカラ」などがあります。\n\n#### 4. **サカナクション\nサカナクションは、2000年代後半に登場したバンドで、独特のメロディーラインと、山口一郎のボーカルが特徴です。彼らの音楽は、ポップと実験的な要素を融合させ、新しい音楽の境地を切り開いています。代表曲には「シンシァー」「夜の若者」などがあります。\n\n#### 5. **RADWIMPS（ラッドウィンプス）\nRADWIMPSは、野田洋次郎のボーカルと、独特のリズム感のある楽曲が特徴のバンドです。彼らの音楽は、日本国内外で多くのファンを獲得し、2010年代から注目を集めています。代表曲には「前前前世」「人間開花」などがあります。\n\nこれらのバンドは、日本の音楽シーンで重要な"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 139, "outputTokens": 512, "totalTokens": 651, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T16:46:03.509000+00:00 2026/12/06/[$LATEST]c3277307c237496e9f701493c9272c64 REPORT RequestId: c72a7c38-44e0-477a-9776-dad714ed8d0f  Duration: 3981.80 ms    Billed Duration: 3982 ms        Memory Size: 128 MB  Max Memory Used: 92 MB
2026-12-06T16:46:25.911000+00:00 2026/12/06/[$LATEST]c3277307c237496e9f701493c9272c64 Using model: us.amazon.nova-lite-v1:0
2026-12-06T16:46:30.600000+00:00 2026/12/06/[$LATEST]c3277307c237496e9f701493c9272c64 Bedrock response: {"output": {"message": {"content": [{"text": "もちろん、UNISON SQUARE GARDEN（ユニゾンスクエアガーデン）は知っています！彼らは、日本のインディーロックバンドで、2005年に結成されました。UNISON SQUARE GARDENの音楽は、メロディアスでポップなサウンドが特徴で、多くのファンから愛されています。\n\n### 主な特徴\n\n1. **メロディアスな楽曲**\n   UNISON SQUARE GARDENの楽曲は、美しいメロディーとキャッチーなサビが特徴です。多くの曲がアニメやゲームの主題歌に起用されることもあり、幅広い層に支持されています。\n\n2. **サウンドの多様性**\n   彼らの楽曲は、ポップスからロック、さらにはバラードまで多様なサウンドを持ち、それぞれの曲に独自の世界観があります。\n\n3. **歌詞**\n   歌詞は、日常の風景や人間関係、感情などを繊細に描くことが多く、聴く人に共感や感動を与えることが多いです。\n\n### 代表曲\n\n- **「シュガーソングとビターステップ」**\n  デビューシングルで、多くの人に知られている曲です。明るくもどこか切ないメロディーが印象的です。\n\n- **「シューゲイザー」**\n  メロディックでキャッチーな曲で、多くの人が好きな曲です。\n\n- **「ナミダのしずく」**\n  切ない恋の歌で、UNISON SQUARE GARDENの感動的な歌詞がよく表れている曲です。\n\n- **「透明な世界」**\n  爽やかなメロディーが特徴で、夏を感じさせる曲です。\n\n### アルバム\n\nUNISON SQUARE GARDENは多くのアルバムを発表しており、それぞれのアルバムには独自の世界観が描かれています。代表的なアルバムには「キズナノキセキ」「ナツノヒカリ」「ナミダノオチバ」などがあります。\n\n彼らの音楽は、ポップでありながら深みのある感動的な作品が多く、多くのファンから愛されています。日本のロックシーンにおいて重要な位置を占めるバンドの一つです。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 664, "outputTokens": 465, "totalTokens": 1129, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T16:46:30.602000+00:00 2026/12/06/[$LATEST]c3277307c237496e9f701493c9272c64 REPORT RequestId: 66faa336-c133-4b06-b031-db7b30aafadd  Duration: 4690.70 ms    Billed Duration: 4691 ms        Memory Size: 128 MB  Max Memory Used: 92 MB

```text

```

- 気づき・疑問：ログインせずに API を呼ぶと 401 が返り、Lambda のログには何も出なかった。回答の内容には存在しない曲名を挙げるなど誤りが混ざっていた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：  - 動作：2026-12-06 16:43〜16:46（UTC）に、画面から4回質問した。
    - 使ったモデルは4回ともus.amazon.nova-lite-v1:0（ログの Using model:）。
    - トークン数（入力／出力）は、2／34、49／78、139／512、664／465。
    - 実行時間は 5979.59 ms、760.42 ms、3981.80 ms、4690.70 ms。メモリの使用量は4回とも128MB中92MB。
    - 3 回目は stopReason: max_tokensで回答が途中で切れ、ほかは end_turn。
  - 公開範囲：
    - 画面の URL（CloudFront）：URL を知っていれば誰でも画面を開ける。
    - ログイン：allowed_emailsに書いた1つのアドレスだけがログインできる。
    - API：ログインしていないと401を返す。
    - ログインしないとできないこと：質問を送ることと回答を得ること。画面を開くことだけはできる。
  - 構成：
 
    | 役割 | リソース |
    |---|---|
    | 画面の配信 | aws_cloudfront_distribution.website、aws_cloudfront_origin_access_control.website |
    | 画面ファイルの保存 | aws_s3_bucket.website、aws_s3_bucket_public_access_block.website、aws_s3_bucket_policy.website、aws_s3_bucket_cors_configuration.website、aws_s3_object.index_html・config_js・frontend[...] |
    | 利用者の認証 | aws_cognito_user_pool.chatbot、aws_cognito_user_pool_client.chatbot、aws_cognito_user.allowed[0] |
    | API の入口 | aws_api_gateway_rest_api.chatbot、aws_api_gateway_resource.chat、aws_api_gateway_method.chat_post、aws_api_gateway_integration.chat_post、aws_api_gateway_authorizer.cognito、aws_api_gateway_deployment.chatbot、aws_api_gateway_stage.prod、options[...]・gateway_response.cors[...] |
    | アプリの処理 | aws_lambda_function.chat、aws_lambda_permission.api_gateway、aws_iam_role.chat_lambda |
    | 回答の生成 | aws_iam_role_policy.chat_lambda_bedrock |
    | ログ | aws_cloudwatch_log_group.chat_lambda、aws_iam_role_policy_attachment.chat_lambda_basic |
 
  - 月額試算：
    - 前提：利用者 100 人 × 1 日 10 回 × 20 日 = 月 20,000 回。
    - 1回あたりのトークン数：今回の4回の平均で、入力 213.5（854 ÷ 4）、出力 272.25（1,089 ÷ 4）。
    - 単価（Amazon Nova Lite、us-east-1、オンデマンド）：入力 100 万トークンあたり 0.06 USD、出力 100 万トークンあたり 0.24 USD。【2026年12月7日に確認】
    - 計算：
      - 入力：20,000 × 213.5 = 4,270,000 トークン × 0.06 / 1,000,000 = 0.256 USD
      - 出力：20,000 × 272.25 = 5,445,000 トークン × 0.24 / 1,000,000 = 1.307 USD
      - 合計：約 1.56 USD／月
Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の料金は含めていない。
- AI ツールを使った箇所と、自分で確かめた範囲：
  - 自分で行い、確かめたこと：全コマンドの実行、plan の読み取り、画面でのログインと質問、curlの 401、ログの表示、terraform state list。
  - AIツールを使ったこと：ログからの数値の集計と月額の計算、state list の役割ごとの分類。数値は、ログと料金ページの値を自分で照らし合わせた。
- 気づき・疑問：
  - 月額試算では、推論の料金は 1 か月 2 万回でも約 1.6 USD と小さかったのが意外だった。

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

- 片付けの状況：済
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-アカウントID-us-east-1 を削除しました。
