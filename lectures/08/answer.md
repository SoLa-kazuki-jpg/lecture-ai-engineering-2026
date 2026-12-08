# 第8回 解答

## 演習

<!-- 終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1〜3 の判定（合格／不合格）：STEP 1 は合格、STEP 2 は不合格（出典と根拠の回のルール）、STEP 3 は合格
- STEP 2 で不合格になった原因（run の比較とトレースから分かったこと）：STEP1とSTEP2の run で値が違ったParametersは git_dirty と instructions_sha の２つ、Metricsはlatency_sec 、latency_sec_max、latency_sec_median、output_tokens、pass_rate、requests_per_question、searches_per_question に違いが見られた。RunsのSpansでSearch_materialsのspanを見ると、lecture及びpageには数値が返されていた。このため、STEP2で不合格になった原因は、app/agent.pyのinstructionsで出典の指示を消したことと考えられる。

- 気づき・疑問：STEP2の指示文削除の個所で、指示文を削除せずにコメントアウトするだけでは通常通りテストが通ったことから、エージェントへの指示を確実に変更する場合には、指示文を完全に書き換える必要があるようだった。また、STEP3で指示文を元に戻した後も、STEP1の結果と比べてMetricsの値には違いが見られたことから、これらはAIの回答のブレによって生じる違いと考えられる。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 / 実装 / 発展
- やったこと：
- 結果：
- 気づき・疑問：
