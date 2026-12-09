# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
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

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`："EXO8HPQI67FFP"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-09T13:36:13.034000+00:00 2026/12/09/[$LATEST]4051ffd8093e4ddabc14e1fb86e5a487 Using model: us.amazon.nova-lite-v1:0
2026-12-09T13:36:15.995000+00:00 2026/12/09/[$LATEST]4051ffd8093e4ddabc14e1fb86e5a487 Bedrock response: {"output": {"message": {"content": [{"text": "このチャットロボットは、多岐にわたるタスクを支援できるように設計されています。以下に主な機能を挙げます：\n\n1. **情報提供**: 多様なトピックに関する質問に回答し、信頼できる情報を提供します。\n\n2. **テキスト生成**: エッセイ、物語、詩、技術文書などのテキストを作成します。\n\n3. **翻訳**: 多言語でのコミュニケーションをサポートし、テキストを翻訳します。\n\n4. **学習支援**: 数学、科学、歴史、言語学習などの学問的質問に答え、理解を深めます。\n\n5. **プログラミングのヘルプ**: コーディングの質問や問題解決のヒントを提供します。\n\n6. **アドバイス**: 日常生活、キャリア、健康、心理学などの分野でアドバイスを提供します。\n\n7. **クリエイティブな活動**: アイデア出し、脚本作成、デザインコンセプトなどの創造的なプロセスを支援します。\n\n8. **エンターテイメント**: ジョーク、トリビア、映画や本の推薦など、楽しい情報を提供します。\n\n9. **言語学習**: 会話練習や語彙拡大のための会話をサポートします。\n\nこれらの機能により、ユーザーのニーズに合わせて柔軟に対応できるようになっています。具体的な質問やタスクがあれば、いつでもお尋ねください！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 12, "outputTokens": 325, "totalTokens": 337, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-09T13:36:16.015000+00:00 2026/12/09/[$LATEST]4051ffd8093e4ddabc14e1fb86e5a487 REPORT RequestId: 9484a6b3-97f8-473f-9c8c-48ef809c9d95    Duration: 4657.27 ms    Billed Duration: 4974 ms       Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 316.62 ms
```

- 気づき・疑問：  
外部のサービスであるAWSを使用するのは難しいと思っていたが、手順に沿って実施することで比較的簡単に設定出来ることを知った。  
また認証やセキュリティなどの設定についても、想像以上に容易に実施することが出来た。  
演習で使用したコマンドで設定内容を確認することは出来るが、正しく設定出来るかの判定をするには出力結果のどこを確認すれば良いかを理解する必要があると感じた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：実装
- やったこと：  
以下を実施した  
・基礎のSTEP1〜STEP5を実施  
・AWS上にアプリの初回デプロイを実施
・公開URLにアクセスし、ログイン前後のアクセス結果を確認
・質問を送信し、回答が返ることを確認
・ログを確認し、リクエストが記録されていることを確認
・月額費用を想定利用量に基づいて試算
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：  
■動作  
時刻：2026-12-09T13:36:13.034Z　使ったモデル：us.amazon.nova-lite-v1:0　トークン数：337(input：12 output：325)　実行時間：Duration 4657.27 ms / Billed Duration：4974ms  
■公開範囲  
URL：知っていれば誰でもアクセス可能  
API：有効な認証情報を持つユーザーのみ利用可能  
サインアップ：利用者による新規ユーザー登録は不可、管理者によるユーザー登録のみ可能  
ログインしないと何ができないか：APIの呼び出し時に401（認証エラー）が返るため、チャットボットへの質問の送信や回答の取得は出来ない  
■構成  
| 役割 | AWS のサービス | 「演習で作るアプリ」の表の役割が、どのリソースにあたるか |
|---|---|---|
| 画面の配信（CDN） | Amazon CloudFront | aws_cloudfront_distribution.website、aws_cloudfront_origin_access_control.website、data.aws_cloudfront_cache_policy.caching_optimized、data.aws_cloudfront_response_headers_policy.security_headers |
| 画面ファイルの保存 | Amazon S3 | aws_s3_bucket.website、aws_s3_bucket_public_access_block.website、aws_s3_bucket_cors_configuration.website、data.aws_iam_policy_document.website_bucket、aws_s3_bucket_policy.website、aws_s3_object.frontend["assets/index-CcxwEGk7.css"]、aws_s3_object.frontend["assets/index-Y9S7VBKr.js"]、aws_s3_object.index_html、aws_s3_object.config_js |
| 利用者の認証 | Amazon Cognito | aws_cognito_user_pool.chatbot、aws_cognito_user.allowed[0]、aws_cognito_user_pool_client.chatbot |
| API の入口 | Amazon API Gateway | aws_api_gateway_rest_api.chatbot、aws_api_gateway_resource.chat、aws_api_gateway_authorizer.cognito、aws_api_gateway_method.chat_post、aws_api_gateway_integration.chat_post、aws_api_gateway_method.options["chat"]、aws_api_gateway_method.options["root"]、aws_api_gateway_integration.options["chat"]、aws_api_gateway_integration.options["root"]、aws_api_gateway_method_response.options["chat"]、aws_api_gateway_method_response.options["root"]、aws_api_gateway_integration_response.options["chat"]、aws_api_gateway_integration_response.options["root"]、aws_api_gateway_gateway_response.cors["DEFAULT_4XX"]、aws_api_gateway_gateway_response.cors["DEFAULT_5XX"]、aws_api_gateway_deployment.chatbot、aws_api_gateway_stage.prod、aws_lambda_permission.api_gateway |
| アプリの処理 | AWS Lambda（Python） | aws_lambda_function.chat、aws_iam_role.chat_lambda、data.aws_iam_policy_document.lambda_assume_role、data.archive_file.chat_lambda、data.aws_caller_identity.current、data.aws_region.current |
| 回答の生成 | Amazon Bedrock（Amazon Nova Lite） | data.aws_iam_policy_document.chat_lambda_bedrock、aws_iam_role_policy.chat_lambda_bedrock |
| ログ | Amazon CloudWatch Logs | aws_cloudwatch_log_group.chat_lambda、aws_iam_role_policy_attachment.chat_lambda_basic |
■月額試算 
USD 1.1808  
【前提】  
利用者：50 人 / 1 日あたりの利用回数：10 回 × 30日 = 300 回  
使用モデル：us.amazon.nova-lite-v1:0(input：USD 0.06 oupput：USD 0.24) / トークン数：337(input：12 output：325)  
推論の金額 = 50人 × 300 回 × (12 × 0.06 ＋ 325 × 0.24) ÷ 1,000,000  
- AI ツールを使った箇所と、自分で確かめた範囲：  
AI ツールを使った箇所：公開範囲の整理、リソースの分類の整理、月額試算の計算結果の確認  
自分で確かめた範囲：チャットボットの動作確認、ログの確認と公開範囲、リソースの分類以外の結果の整理、Terraformの定義ファイルの確認
- 気づき・疑問：  
月額の試算をした結果、想像以上に金額が低いと感じた。  
今回は演習時に試した簡単な質問で試算したが、実際に開発をする場合は他にも金額が発生する部分があるように思う。  
サービス利用料等の固定の金額は分かりやすいが、利用者によって大きく異なる利用頻度や質問内容は、実際の現場でどのように予想して試算しているのか疑問をもった。  
また各役割に対して、複数のリソースがあったことが印象に残った。  
リソースの一覧だけでは具体的な役割を判断することが難しく、定義されているファイルを確認した。  
定義ファイルの読み解き方や出力されたログの見方など、設定内容を把握するために何を確認すれば良いのか理解する必要があることを知った。  

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：  
maxTokensを512から112に変更した。  
maxTokensを変更することで、回答内容がどのように変化するか気になったため。  
再設定したトークン数の上限にあわせてモデルが回答内容を調整するのか、あるいは回答が途中で途切れるなど違和感のある回答になるのかを確認したいと考えた。
- plan の差分（最後の行と、変わるリソース）：

```text
■最後の行
Plan: 0 to add, 1 to change, 0 to destroy.

■変わるリソース
# aws_lambda_function.chat will be updated in-place
  ~ resource "aws_lambda_function" "chat" {
        id                             = "simplechat-chat"
      ~ last_modified                  = "2026-12-09T13:26:45.523+0000" -> (known after apply)
      ~ source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM=" -> "7uaiFiAydQlVmxDSWCRaOZ6fUOMpjQ31cub5opyk1gw="
        tags                           = {}
        # (30 unchanged attributes hidden)

        # (4 unchanged blocks hidden)
    }
```
- 変更の前後の結果（同じ質問での違い）：  
maxTokensを512から100に変更したことで、回答内容と実行時間が減少した。  
変更前後でチャットボットに出来ることを聞いた結果、変更前は具体例を7項目用いて回答したのに対し、変更後は具体例を3項目用いて回答した。  
変更前の回答は具体例が多く質問に対する回答を理解しやすいが、冗長だと感じる人もいるのではないかと考えた。  
変更後の回答は簡素化されているため読みやすいが、トークン数を制限した分具体例が少なく回答が途中で途切れているようにも見えた。  
上記結果より、設定したトークン数の上限に合わせてモデルが回答内容を調整し、回答を完結させるとは限らないということが分かった。  
また実行時間は変更後の方が短く、実際に質問した際も回答に掛かる時間が少なくなったように感じた。  
長い回答が生成される可能性のあるチャットボットを作成する際には処理時間や推論料金を抑えるために、出力トークン数の上限を制限することも有効ではないかと考えた。  
今回はトークン数を制限しすぎて回答が途中で途切れているようにも見受けられたため、制限する際はチャットボットの用途に合わせて適切な上限を設定する必要があると感じた。
- 戻し方と、戻した結果：  
git diffで変更箇所を表示し、answer.mdとindex.pyの変更を確認したため git restore ../lambda/index.py でindex.pyのみ変更前の状態に戻した。  
terraform plan -out=day7.tfplan で aws_lambda_function.chat の source_code_hash が変更されることを確認し、terraform apply day7.tfplan を実行して再デプロイした。  
上記手順で戻した後チャットボットを開き直して同じ質問をしたところ、出力トークン数が100を超えたことを確認出来た。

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
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-[アカウントID]-us-east-1 を削除しました。
