# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：

  Plan: 36 to add, 0 to change, 0 to destroy.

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

- STEP 4 の apply の最後の行：

  Apply complete! Resources: 36 added, 0 changed, 0 destroyed.

- STEP 4 の `cloudfront_distribution_id`：

  E4YP2W72FVW7D

- STEP 5 のログイン前の API の結果：

  HTTP/2 401

- STEP 5 の Lambda のログ：

```text
2026-12-06T13:48:45.882000+00:00 2026/12/06/[$LATEST]d27a3847c0274d818e8e8ca6801d0b91 Using model: us.amazon.nova-lite-v1:0
2026-12-06T13:48:59.072000+00:00 2026/12/06/[$LATEST]d27a3847c0274d818e8e8ca6801d0b91 Bedrock response: {"output": {"message": {"content": [{"text": "Terraformは、インフラストラクチャをコードとして管理するツールです。ハードウェアやクラウドサービスを自動的にプロビジョニングし、構成できます。宣言的な方法でインフラを記述し、変更を効率的に適用・管理します。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 11, "outputTokens": 60, "totalTokens": 71, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T13:48:59.083000+00:00 2026/12/06/[$LATEST]d27a3847c0274d818e8e8ca6801d0b91 REPORT RequestId: c12ba1af-16f3-427a-a29f-0e4005b34bef    Duration: 14990.00 ms      Billed Duration: 15330 ms       Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 339.84 ms
```

- 気づき・疑問：
  - 今回は36個ものリソースをTerraformでまとめて構築したが、これを手動で構築することを考えると、再現性やメンテナンス性の観点でもIaCのメリットは大きいと感じた。
  - planの段階で追加・変更・削除の対象が明確になるため、AIに作業を任せる場合にも人が判断しやすい。
  - 未認証でAPIを呼び出すと401が返ることを確認した。
  - 入力11トークン、出力60トークンという比較的短い質問でも約15秒かかった。モデルやメモリサイズを変更すると、どの程度処理時間に差が出るのか気になった。
  - IAMポリシーを確認したところ、Bedrockに対するResourceがワイルドカードで指定されていた。実際のサービスでは、利用するモデルに権限を限定することも検討すべきではないか。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：発展2-2（全レベル完了）
- やったこと：
  - 基礎：動作確認、公開範囲の確認、Terraformのstateによる構成確認、月額費用の試算
  - 実装：Nova LiteとNova Microの比較、再デプロイ、元の構成への復元
  - 発展1：Gemini APIへの接続先変更、Secrets ManagerによるAPIキー管理、Bedrockへの復元
  - 発展2-1：Lambda Aliasを使用したBlue/Greenデプロイ、カナリア測定、切り替え、切り戻し、ドリフトの検出と解消
  - 発展2-2：GitHub Copilotを使用したBlue/Greenデプロイ、人間による承認プロセス、回答品質の評価と切り戻し
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

---------

  #### 動作確認

  | 項目 | 実測値 |
  |---|---|
  | 実行日時 | 2026/12/06 22:48:59 JST（ログ記録時刻） |
  | モデル | us.amazon.nova-lite-v1:0 |
  | 入力トークン数 | 11 |
  | 出力トークン数 | 60 |
  | 合計トークン数 | 71 |
  | Duration | 14990.00 ms |
  | Init Duration | 339.84 ms |
  | メモリ使用量 | 90 MB / 128 MB |
  | stopReason | end_turn |
  | 未認証アクセス | 401 |

  #### 公開範囲

  CloudFrontのURL自体は公開されているが、Cognitoに登録されたユーザーのみログイン可能。
  新規サインアップはできない構成となっている。
  未認証でAPIを直接呼び出した場合は401が返ることをcurlで確認した。

  #### 構成

  terraform state listを実行し、
  36個のリソースと8個のデータソースを確認した。

  | サービス | 主なリソース | リソース数 |
  |---|---|---:|
  | API Gateway | aws_api_gateway_rest_api.chatbot | 17 |
  | CloudFront | aws_cloudfront_distribution.website | 2 |
  | CloudWatch Logs | aws_cloudwatch_log_group.chat_lambda | 1 |
  | Cognito | aws_cognito_user_pool.chatbot | 3 |
  | IAM | aws_iam_role.chat_lambda | 3 |
  | Lambda | aws_lambda_function.chat | 2 |
  | S3 | aws_s3_bucket.website | 8 |
  | 合計 | | 36 |

  BedrockはLambdaから呼び出しているため、独立したリソースとしては作成されていない。
  state保存用のS3バケットも上記の集計には含まない。

  #### 月額費用試算

  前提：
  - 利用者数：100人
  - 1人あたりの質問数：10回/日
  - 月間利用日数：20日
  - 月間質問数：20,000回
  - 入力単価：$0.06 / 100万tokens
  - 出力単価：$0.24 / 100万tokens

  | 項目 | 月間トークン数 | 月額 |
  |---|---:|---:|
  | 入力 | 220,000 | $0.0132 |
  | 出力 | 1,200,000 | $0.2880 |
  | 合計 | 1,420,000 | $0.3012 |

  無料利用枠適用前の推論費用のみを試算した。
  Lambda、API Gateway、CloudFront、S3、CloudWatch Logs等の料金は別途発生する。

  参考：
  https://aws.amazon.com/bedrock/pricing/
  https://aws.amazon.com/blogs/migration-and-modernization/migrate-your-ai-workloads-to-amazon-bedrock-with-aws-transform/

- AI ツールを使った箇所と、自分で確かめた範囲：
  ChatGPTを使用して実行コマンドの整理、費用試算、PythonおよびTerraformの修正コードの作成、エラーの原因調査、実験結果の整理を行った。

  発展2-1まではコマンドの実行、planの差分確認、applyの実施、チャットアプリの動作、ログ、構成の復元を自分で行った。

  発展2-2ではGitHub CopilotのAgentモードを使用した。Copilotに作業を実行させ、ChatGPTも利用しながら生成されたコマンドのレビューや修正指示を行った。

  コマンドの実行許可、planの差分確認、各承認ポイントでの最終判断は自分で行った。

- 気づき・疑問：
  今回の試算では推論費用の約95.6%を出力トークンが占めていた。推論費用を抑えるためにはモデルの選択だけでなく、出力トークン数の制御も重要だと感じた。
  ただし今回は単発の質問での試算であり、会話履歴を含む場合の費用も比較してみたい。


-------

### 実装 の記録

- 変更したところと理由：
  terraform.tfvarsのmodel_idをNova LiteからNova Microに変更した。
  モデルの違いによって回答内容や処理時間にどの程度差が出るのか確認したかったため。

- plan の差分：
  Plan: 0 to add, 1 to change, 0 to destroy.

  aws_lambda_function.chat will be updated in-place

  MODEL_ID:
  us.amazon.nova-lite-v1:0
  → us.amazon.nova-micro-v1:0

  Lambdaの環境変数のみが変更されることを確認した。

- 変更の前後の結果：

  会話履歴をクリアし、以下の同じ質問で比較した。

  「Terraformとは何ですか？3行で説明してください。」

  | 項目 | Nova Lite（初回） | Nova Micro | Nova Lite（復元後） |
  |---|---:|---:|---:|
  | inputTokens | 11 | 11 | 11 |
  | outputTokens | 60 | 65 | 82 |
  | Duration (ms) | 14990.00 | 2659.74 | 3099.71 |
  | Billed Duration (ms) | 15330 | 2990 | 3415 |
  | Init Duration (ms) | 339.84 | 329.86 | 315.24 |
  | Max Memory Used (MB) | 90 | 90 | 90 |
  | stopReason | end_turn | end_turn | end_turn |

  回答はどちらのモデルでも生成できたが、Nova LiteはTerraformの特徴である宣言的な設定についても言及しており、説明としてはLiteの方が適切だと感じた。

- 戻し方と、戻した結果：
  terraform.tfvarsのmodel_idをNova Liteに戻した。

  Plan: 0 to add, 1 to change, 0 to destroy.

  apply実行時に以下のエラーが発生した。

  Error: Saved plan is stale

  plan作成後にstateが更新されていたため、保存済みのplanを適用できなかった。
  stateが更新された具体的な原因は特定できていない。

  planを再作成したところ、以下の結果となった。

  No changes. Your infrastructure matches the configuration.

  再度チャットアプリから質問し、以下のログで元のモデルに戻っていることを確認した。

  Using model: us.amazon.nova-lite-v1:0

  初回の測定ではNova Microが約82%も短い処理時間だったが、Nova Liteを再測定すると約3秒だった。
  1回の測定だけでモデルの性能を評価することは危険だと改めて感じた。

  また、古いplanを適用しようとした際にTerraformが処理を止めたことから、stateとplanの整合性を保つための安全機構も実際に確認できた。


----------


### 発展1 の記録

- 接続先と、使ったモデル：
  Gemini API（gemini-3.5-flash-lite）。
  事前にcurlで直接APIを呼び出し、回答とusageMetadataが取得できることを確認した。

- API の仕様（認証・リクエストとレスポンスの形）：

  | 項目 | Bedrock | Gemini |
  |---|---|---|
  | 認証 | IAM | x-goog-api-key |
  | 会話履歴 | messages | contents |
  | 発言の役割 | user / assistant | user / model |
  | 本文 | content | parts |
  | 生成設定 | inferenceConfig | generationConfig |
  | 最大出力 | maxTokens | maxOutputTokens |
  | 回答 | output.message.content[0].text | candidates[0].content.parts[0].text |
  | 使用tokens | usage | usageMetadata |

  Pythonの標準ライブラリurllib.requestを使用した。
  フロントエンドは変更せず、Geminiへのリクエスト時にassistantをmodelに変換するようにした。

- API キーの渡し方：
  Codespacesの環境変数からAWS CLIを経由してSecrets ManagerにAPIキーを登録した。

  TerraformではシークレットのARNのみを参照し、IAMのGetSecretValue権限も対象のARNに限定した。
  Lambda内では取得したキーをグローバル変数に保持し、毎回Secrets Managerにアクセスしない構成とした。

- 観測した失敗と、その原因・修正の根拠：
  今回のGemini APIへの切り替えでは、現時点でエラーは観測されなかった。
  事前にcurlでAPIの仕様とレスポンスを確認してからLambdaを変更した。

- 動作の結果：

  Plan: 0 to add, 2 to change, 0 to destroy.

  変更対象：
  - aws_iam_role_policy.chat_lambda_bedrock
  - aws_lambda_function.chat

  IAM権限の追加、source_code_hashの変更、MODEL_IDとGEMINI_SECRET_ARNの変更を確認した。

  Lambdaのログ：
  Using model: gemini-3.5-flash-lite
  finishReason: STOP
  promptTokenCount: 13
  candidatesTokenCount: 83
  totalTokenCount: 96
  Duration: 3685.01 ms
  Billed Duration: 3984 ms
  Max Memory Used: 91 MB
  Init Duration: 298.32 ms

  BedrockとGeminiでは認証方法やAPIの形式が異なるが、
  Lambda側でその違いを吸収することで、
  フロントエンドを変更せずに接続先を変更できた。

  また、同じ質問でもBedrockとGeminiでは
  入力トークン数が異なっていた。

- 元に戻した結果：
  index.pyとlambda.tfをgit restoreで元に戻し、terraform.tfvarsのmodel_idをNova Liteに戻した。

  Plan: 0 to add, 2 to change, 0 to destroy.

  Secrets Managerの読み取り権限と環境変数が削除され、source_code_hashも変更前の値に戻ることを確認した。

  2026-12-06T14:50:12.561000+00:00 2026/12/06/[$LATEST]1bfbe0a1baef491f8fc9787556cdfe68 Using model: us.amazon.nova-lite-v1:0

  再デプロイ後、ログからNova Liteに戻っていることを確認した。


---------

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
  - エラー発生件数が0件であること。
  - コールドスタートを除いた平均実行時間がBlueの2倍を超えないこと。
  - 回答が質問の内容に沿っていること。
  - Greenへの振り分けが3件未満の場合は追加測定する。
  - 基準を満たさない場合はBlueに切り戻す。

- 2-1 Green の変更：
  Nova LiteからNova Microへのモデル変更。
  Greenへの振り分けは10%とする。

- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
  - エイリアス化：Plan: 3 to add, 3 to change, 2 to destroy.
  - カナリア：Plan: 0 to add, 2 to change, 0 to destroy.
  - 切り替え：Plan: 0 to add, 1 to change, 0 to destroy.
  - 切り戻し：Plan: 0 to add, 1 to change, 0 to destroy.

- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：

  同じ入力（Hello）で30回の呼び出しを行った。

  | 項目 | Blue（Version 1） | Green（Version 2） |
  |---|---:|---:|
  | モデル | Nova Lite | Nova Micro |
  | 設定した振り分け割合 | 90% | 10% |
  | 実行回数 | 24 | 6 |
  | 実際の振り分け割合 | 80% | 20% |
  | ログ上のエラー件数 | 0 | 0 |
  | コールドスタート回数 | 1 | 1 |
  | ウォーム実行回数 | 23 | 5 |
  | 平均Duration（ms、コールドスタート除外） | 631.44 | 420.16 |
  | 最小Duration（ms、コールドスタート除外） | 449.71 | 351.78 |
  | 最大Duration（ms、コールドスタート除外） | 976.88 | 550.44 |
  | 平均出力トークン数 | 67.92 | 33.50 |
  | end_turnによる正常終了 | 24 | 6 |

  Greenへの振り分けは10%に設定したが、実測では20%だった。
  確率的な振り分けのため、試行回数が少ない場合には設定値と実測値に差が出ることを確認できた。

  コールドスタートの影響を除いて比較したところ、Greenの平均実行時間はBlueより約33.5%短かった。
  また、出力トークン数も約50.7%少なかった。
  Greenの方が簡潔な回答を生成する傾向が見られた。

  ただし、今回はHelloという単純な入力での比較であるため、複雑な質問でも同様の結果になるとは限らない。
  また、実行時間の差には出力トークン数の違いも影響している可能性がある。

- 2-1 切り替えたか、切り戻したか、その理由：

  | 事前に決めた判断基準 | 結果 | 判定 |
  |---|---|---|
  | エラー発生件数が0件 | ログ上0件 | PASS |
  | 平均実行時間がBlueの2倍以内 | 約0.67倍 | PASS |
  | 質問の内容に沿った回答 | 両モデルとも適切な応答 | PASS |
  | Greenの測定件数が3件以上 | 6件 | PASS |

  事前に決めた判断基準をすべて満たしたため、Greenに完全に切り替えることにした。

  完全切り替え後に再度30回の呼び出しを行い、すべてVersion 2で処理されることを確認した。

  stable_versionを2、canary_weightを0に変更し、Greenへの振り分けを100%とした。

  その後、障害発生時を想定した切り戻しの検証として、stable_versionを1に戻した。

  切り替え、切り戻しともにLambda本体を変更せず、エイリアスの参照先を変更するだけで実施できた。

  モデルを変更するたびにLambda本体を再デプロイするのではなく、バージョンを保持しておくことで、障害発生時にも迅速に元の構成へ戻せる点は実運用でも有効だと感じた。

- 2-1 切り戻しにかかった時間：
  Terraform apply全体の所要時間は12.338秒だった。
  Lambda Alias自体の変更処理は約1秒で完了した。
  Lambda本体の再デプロイを必要とせず、エイリアスの参照先を変更するだけで切り戻せた。

- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：

  AWS CLIを使用して、Terraformを経由せずにエイリアスliveの参照先をVersion 1からVersion 2に変更した。

  terraform planを実行した結果、以下の差分が検出された。

  # aws_lambda_alias.live will be updated in-place
  ~ function_version = "2" -> "1"
  Plan: 0 to add, 1 to change, 0 to destroy.

  今回はTerraformの定義を正とし、AWS実環境をVersion 1に戻すことにした。

  apply後、エイリアスがVersion 1を参照していること、再度planを実行して差分がないことを確認した。

  緊急時にはAWS CLIで直接変更する方が早い場合もあると思うが、その変更をTerraform側にも反映するか、
  Terraformの定義に合わせて実環境を戻すかを判断する必要がある。

  構成の再現性や変更履歴の管理という観点からも、ドリフトを解消するところまでを運用ルールとして定めておくべきだと感じた。

- 2-2 使った AI と、指示（貼り付け）：

  使用したAI：GitHub Copilot（Agentモード）
  実行環境：GitHub Codespaces
  権限設定：Manual permissions（自動承認なし）

  初回の指示：

  ```text
  simplechatのLambdaを、エイリアスliveの重み付けでBlue/Greenデプロイしてください。
  作業ディレクトリはsimplechat/terraformです。
  lectures/07/problem.mdの発展2-1の手順に従ってください。

  現在のBlueはVersion 1（Nova Lite）です。

  【Greenの変更】
  model_idをBlueと同じNova Liteに設定し、index.pyのmaxTokensを512から16に変更してください。
  Blueとの差分はmaxTokensのみにしてください。
  stable_versionは1、canary_weightは0.1とします。

  【判断基準】
  ・エラーが0件
  ・コールドスタートを除いた平均実行時間がBlueの2倍以内
  ・回答が途中で切れていないこと
  ・stopReasonがmax_tokensでないこと
  ・Greenが3件未満の場合は追加測定すること

  【作業ルール】
  1. Greenのapply前に実行先、planの件数、変更対象、削除・置き換えの有無を報告する。
  2. カナリアテスト後にバージョン別の件数、エラー、平均実行時間、stopReason、回答内容を報告し、切り替えまたは切り戻しを提案する。
  3. 切り替えまたは切り戻しのapply前にplanを報告する。
  上記3か所では必ず停止し、私が「承認」と書くまで先に進まないこと。

  ・applyは承認済みのplanファイルのみ使用する。
  ・-auto-approveは禁止。
  ・terraform destroy、terraform stateコマンド、force-unlock、AWSの設定の直接変更は禁止。
  ・変更可能なファイルはterraform.tfvarsとindex.pyのみ。
  ・アカウントID、メールアドレス、URL、トークン、APIキーは報告やコマンド出力に表示しない。
  ・想定外の結果が出た場合は作業を停止する。
  ・適用後は実際に呼び出されるバージョンを確認する。

  まずは承認ポイント①まで作業してください。
  ```

  実行途中で以下の追加指示も行った（要約）。

  - AWSプロファイルを明示的に指定する。
  - SSO設定の検索処理を修正する。
  - リージョンは固定文字列ではなく実際の設定から確認する。
  - jqの構文、レスポンス解析、ログの集計処理を修正する。
  - RequestIdによって呼び出しとログを対応付ける。
  - 合成データを使用して正常系・異常系のテストを行う。
  - CloudWatchを毎回検索する方式から、Tailログを優先する方式に変更し、処理を簡素化する。

  Copilotが生成したコマンドのレビューや修正方針の検討にはChatGPTも使用した。
  実行コマンドの確認、実行許可、各承認ポイントでの最終判断は自分で行った。

- 2-2 ① デプロイの報告と、自分の判断：

  | 確認項目 | AIの報告 |
  |---|---|
  | AWS認証 | 成功 |
  | AWSアカウント | 想定するアカウントと一致 |
  | リージョン | us-east-1 |
  | Blue | Version 1 |
  | モデル | Blue・GreenともにNova Lite |
  | Greenの変更 | maxTokensを512から16に変更 |
  | Greenへの振り分け | 10% |
  | 削除・置き換え | なし |

  Plan: 0 to add, 2 to change, 0 to destroy.

  変更対象：
  - aws_lambda_function.chat
  - aws_lambda_alias.live

  当初、AIはAWS認証に失敗した。
  自分で作業していた際には認証できていたため、AIが使用しているAWSプロファイルやSSO設定の確認を指示した。

  また、apply直前のplan検証処理にもjqの構文上の問題があり、修正後に読み取り専用の検証を行わせた。

  AWSアカウント、planの変更件数、変更対象、エイリアスの状態を確認した上でapplyを承認した。

  デプロイ後の結果：
  - Blue：Version 1（90%）
  - Green：Version 3（10%）

  AIに安全確認を任せた場合でも、その安全確認の実装自体が正しいかを人間がレビューする必要があると感じた。

- 2-2 ② カナリアの状況の報告と、自分の判断：

  | 項目 | Blue（Version 1） | Green（Version 3） |
  |---|---:|---:|
  | maxTokens | 512 | 16 |
  | 実行件数 | 25 | 5 |
  | エラー件数 | 0 | 0 |
  | コールドスタート | 0 | 1 |
  | ウォーム平均Duration（ms） | 2870.23 | 443.26 |
  | max_tokensによる終了 | 25/25 | 5/5 |

  Greenの平均実行時間はBlueより約84.6%短かったが、全件でmax_tokensによる終了が発生し、回答が途中で切れていることが確認された。

  AIは処理速度やエラー件数だけで判断せず、回答品質も考慮して切り戻しを提案した。

  私も事前に設定した判断基準に照らして、切り戻しが妥当であると判断した。

  ただし、Blueでも全件max_tokensとなっていたため、テストに使用する質問の選定にも改善の余地があった。

  また、当初はAIが生成した測定処理が複雑で、CloudWatchのログ取得に失敗するなど、測定そのものに多くの時間を要した。
  Tailログを優先する簡潔な方式に変更することで、最終的に30件の測定に成功した。


- 2-2 ③ 切り替えの報告と、自分の判断：

  AIは回答品質が判断基準を満たしていないことから、Version 1への切り戻しを提案した。

  切り戻し前のplan：
  Plan: 0 to add, 1 to change, 0 to destroy.

  変更対象はaws_lambda_alias.liveのみで、Lambda本体の変更やリソースの削除・置き換えが発生しないことを確認してapplyを承認した。

  applyの結果：
  Apply complete! Resources: 0 added, 1 changed, 0 destroyed.

  切り戻し後の確認結果：
  - エイリアス：Version 1のみ
  - ExecutedVersion：1
  - ステータス：200
  - FunctionError：なし

  AIの提案通りに切り戻しが完了したことを確認した。

- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

  今回は自分で実施した2-1よりも、AIを利用した
  2-2の方が圧倒的に時間を要した。

  AIが生成したコマンドには、AWSプロファイルの指定不足、SSO設定の検索処理、jqの構文、JSONの解析処理などに問題があり、
  その都度レビューと修正指示が必要だった。

  特にカナリア測定では、リクエストごとにCloudWatchのログを取得する複雑な処理をAIが生成した結果、ログを取得できずに測定が停止した。
  最終的にはTailログを優先する方式に変更することで測定を完了できた。

  一方、想定外の結果が出た場合の停止や、apply前の承認ルールは守られていた。
  確認した範囲では、禁止したコマンドの実行や承認を経ないapplyはなかった。

  また、処理時間が大幅に短縮されていても、回答品質を理由に切り戻しを提案できた点は良かった。

  AIに作業を任せれば人間の作業工数が減ると思っていたが、今回のように実装工数がレビューや修正指示の工数に置き換わるケースもある。

  AIに何をさせるかだけではなく、どこまで任せるか、どの程度の検証を求めるかを人間が適切に判断しないと、かえって生産性を下げることになると実感した。

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済（2026/12/07）
- `terraform destroy` の最後の行：
  Destroy complete! Resources: 37 destroyed.
- state 用のバケットの削除：
  バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。

  Versions：47件削除
  DeleteMarkers：31件削除

- 発展1で手動作成したSecrets Managerの
  シークレットについても削除コマンドを実行した。