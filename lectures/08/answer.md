# 第8回 解答

## 演習

<!-- 終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1〜3 の判定（合格／不合格）：
  - STEP 1（run: `3093637`）：合格（終了コード `0`）。段階0（28 passed、ベースラインから変わったもの：なし）・段階1（退行ケース3件 `lec01-5steps` / `lec02-lora` / `lec03-loop` すべて4ルール合格）。`pass_rate=1.00`、`citation_rate=1.00`、`requests_per_question=2.33`、`latency_sec=3.1秒`（中央値 3.4 秒・最大 3.7 秒、`input_tokens=10568`、`output_tokens=706`）。
  - STEP 2（run: `出典の指示なし`）：不合格（終了コード `1`）。`uv run pytest -q` は28件すべて通過し段階0も通過（「ベースラインから変わったもの: 指示」）したが、段階1で退行ケース3件すべてが「出典 ✗」「根拠の回 ✗」（検索 ✓・検索エラーなし ✓）となりゲートで停止した。`pass_rate=0.00`、`citation_rate=0.00`、`requests_per_question=2.33`、`latency_sec=3.3秒`（中央値 3.7 秒・最大 4.3 秒、`input_tokens=10235`、`output_tokens=601`）。
  - STEP 3（run: `元に戻した`）：合格（終了コード `0`）。`git restore app/agent.py` で元に戻したところ、「ベースラインから変わったもの: なし」に戻り、退行ケース3件すべて合格に復帰した（`pass_rate=1.00`、`citation_rate=1.00`、`requests_per_question=2.00`、`latency_sec=2.4秒`・中央値 2.4 秒・最大 2.8 秒）。
- STEP 2 で不合格になった原因（run の比較とトレースから分かったこと）：
  - MLflow 上で STEP 1（`3093637`）と STEP 2（`出典の指示なし`）の Parameters を比較したところ、モデルやツール・索引・評価セットの指紋（`model` / `model_version` / `tools_sha=a56c8c139d05` / `index_sha=600d7a3633d8` / `eval_set_sha=c30b872a05e2` 等）は完全一致しており、答えを決める条件で変化したのは `instructions_sha` のみ（`b922c00126d0` → `f5b3ae3f5037`、管理項目では `git_dirty` が `False` → `True`）だった。
  - さらに STEP 2 のトレース3件（`search_materials` span 計4回）の出力を確認したところ、すべての検索結果に `"lecture"` と `"page"` が正しく含まれていた。検索段は正常にページ番号を返しているにもかかわらず最終回答に「第N回・PDF p.N」が出力されなくなったことから、原因は検索ではなく `app/agent.py` の `INSTRUCTIONS` から出典形式の指示行を削除したことだと切り分けられた。
- 気づき・疑問：
  - `TestModel` を使う単体テスト（段階0）は固定応答のため、プロンプトの1行削除による品質劣化を検知できない。段階0で安価に構造と差分カテゴリ（「指示」）を検出し、変更があった場合のみ LLM を使う段階1の退行ケースで止める2段階構成が合理的だと実感した。
  - 同じ条件の STEP 1 と STEP 3 でも `requests_per_question`（2.33 vs 2.00）や `latency_sec`（平均 3.1 秒 vs 2.4 秒）にゆらぎが生じたため、1回の実行結果だけでなくベースラインとの比較や複数回実行（`--repeat`）でばらつきを把握する重要性が分かった。
  - 現在の段階1のルールは「第N回・PDF p.N」という形式と回番号の一致までしか見ないため、検索していないページ番号をモデルが捏造した場合でも通ってしまう課題があり、宿題で追加する「検索取得ページとの照合」や、内容の正確性を見る LLM 採点との組み合わせが必要になると感じた。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：実装
- やったこと：
  - `app/gate.py` に出典ページ抽出関数 `extract_cited_pages(answer)` を実装し、回答中の「第N回・PDF p.N」形式から `(int(回), int(ページ))` の集合を抽出できるようにした。
    - 単一ページ表記のゆれ（`第2回・PDF p.52` / `第2回 PDF p.52` / `第 2 回・PDF p. 52` / `第2回・PDF p52`）、同一回内の複数ページ列挙（`p.51, p.52` / `p.51, 52` / `p.51、p.52` / `pp.51, 52` / `p.32, 34, 54` / `p.51およびp.52` / `p.51とp.52`）、範囲表記（`p.51-52` / `p.51〜53` / `p.51-p.53` / `p.51, 52-54`、異常な巨大範囲や逆順範囲はメモリ枯渇防止のため上限50ページ超過時に両端ページのみ検証するフォールバック）に対応した。
    - 複数回が1文に並ぶケース（`第1回・PDF p.10、第2回・PDF p.52`）や後続本文の数字・数値範囲（`2つの手法`、`2026年`、`3-5つの手法`、`2025-2026年の推移` など）を前の回に誤紐づけしないよう、`p.` 省略時の裸数字に対して範囲記号や桁途中へのバックトラックまで防ぐ否定先読みガードを入れた。
    - `CITATION` も `pp.` 表記を認識できるよう更新し、`citation`・`expected_lecture`・`cited_pages_retrieved` の整合性を保った。
  - `check_answer` に新ルール `"cited_pages_retrieved": bool(cited_pages) and cited_pages <= retrieved` を追加し、出典が0件のとき空集合の部分集合判定（vacuous truth）で誤って `True` にならないよう明示的に `False` とした。また `CHECK_NAMES` に `"cited_pages_retrieved": "出典のページ"` を追加した。
  - `tests/test_gate.py` にユニットテストを3件追加（表記ゆれ・複数ページ・範囲・逆順/上限超過フォールバック・複数回混在・範囲記号バックトラック誤爆防止の抽出テスト、`check_answer` の境界・空集合・`retrieved=set()` テスト、`run_case` 連動で未検索ページを不合格とするテスト）し、既存テストにも `cited_pages_retrieved` の検証を補強した。
- 結果：
  - 単体確認（検索取得 `{(2, 52)}`）：
    - `p.52`：`{'citation': True, 'searched': True, 'no_search_error': True, 'expected_lecture': True, 'cited_pages_retrieved': True}`
    - `p.99`：`{'citation': True, 'searched': True, 'no_search_error': True, 'expected_lecture': True, 'cited_pages_retrieved': False}`
  - `uv run pytest -q`：`31 passed`（終了コード `0`）
  - `uv run python -m app.gate --stage 0 --no-record`：`31 passed`、段階0合格（終了コード `0`）
  - `uv run --with mlflow==3.18.0 python -m app.gate --name ルールを追加`：段階0（31 passed、ベースラインから変わったもの：なし）・段階1（`lec01-5steps` / `lec02-lora` / `lec03-loop` すべて「出典 ✓ 検索 ✓ 検索エラーなし ✓ 根拠の回 ✓ 出典のページ ✓」で合格）、終了コード `0`。集計は `pass_rate=1.00`、`citation_rate=1.00`、`search_error_rate=0.00`、`requests_per_question=2.33`、`latency_sec=3.1秒`（中央値 3.2 秒・最大 4.0 秒）。
- 気づき・疑問：
  - 実際の退行ケース回答を確認すると、`（第1回・PDF p.34, 54）` や `（第1回・PDF p.32, 34, 54）`、`（第2回・PDF p.51, p.52）` のように1つの出典内に複数ページが省略形混じりで列挙されるケースが頻出した。単一ページしか拾わない正規表現では2ページ目以降の捏造を見逃す一方、緩すぎる正規表現では本文中の数字を誤爆するため、否定先読みでバックトラックまで抑える設計の重要性を学んだ。
  - ルールベースの「出典のページ」検証は、LLM を追加呼び出しせずに低コスト・決定論的に「検索していないページ番号の捏造（ハルシネーション）」を確実に弾ける点が強い。一方で、「検索したページ番号を書いているが、そのページに書かれていない内容を主張している（根拠のすり替え・誤読）」までは検出できないため、品質ゲート（段階1）では安価なルール判定で形式と取得ページ一致を守り、意味的な裏付けは別途 LLM-as-a-Judge や人手レビューと棲み分ける運用が適切だと感じた。
