# Gemini CLI学習計画

> 作成日: 2026-02-05
> 言語: Python 3.14（uv / Ruff / ty）
> 環境: Mac, VSCode
>
> **ツールチェーン参照:**
> - [uv](https://docs.astral.sh/uv/) - パッケージ管理・仮想環境
> - [Ruff](https://docs.astral.sh/ruff/) - リンター/フォーマッター
> - [ty](https://docs.astral.sh/ty/) - 型チェッカー

## 学習目標

日々の開発作業を効率化するため、Gemini CLIの機能を習得し、実践的なワークフローを構築する。

## 進捗管理

各フェーズの完了後、以下のチェックリストを更新してください：

- [ ] フェーズ1: 導入 — 設定と準備
- [ ] フェーズ2: 基礎 — コンテキストの制御
- [ ] フェーズ3: 実践 — ツールによる実行と検証
- [ ] フェーズ4: 管理 — セッションの保存と再開
- [ ] フェーズ5: 効率 — UIと操作の最適化
- [ ] フェーズ6: 安全 — 変更の管理と復元
- [ ] フェーズ7: 拡張 — Agent Skillsの活用
- [ ] フェーズ8: 自動化 — カスタムコマンドとフック
- [ ] フェーズ9: 外部連携 — Web検索とMCP
- [ ] フェーズ10: 応用 — 実践演習

---

## フェーズ1: 導入 — 設定と準備

### 1.0 事前学習（ドキュメントを読む）

**公式ドキュメント:**
- [Gemini CLI settings（/settings）](https://geminicli.com/docs/cli/settings/) — 設定UIと`settings.json`の場所
- [Checkpointing](https://geminicli.com/docs/cli/checkpointing/) — 変更前スナップショットと`/restore`

**日本語参考リソース:**
- なし（現時点は公式英語ドキュメントを優先）

**読み方（順番と確認観点）:**
1. settings を読み、`/settings`と`settings.json`の場所を確認する
2. checkpointing を読み、`/restore`の前提条件と対象範囲を確認する
3. 「ユーザー設定とワークスペース設定の違い」をメモする

### 1.1 設定の理解とチェックポイント有効化

**この項で学習する概要:**
- `/settings`で設定を編集できること
- `settings.json`でチェックポイントを有効化できること

**なぜやるのか:**
安全に試行錯誤できる環境を先に整えるため。

**学習内容:**
1. Gemini CLIで`/settings`を開く
2. `settings.json`の保存先（ユーザー設定かワークスペース設定）を確認する
3. 変更がどちらのファイルに保存されるかを把握する

**実践課題:**
1. `general.checkpointing.enabled`を`true`に設定する
2. 設定ファイルが更新されたことを確認する

**検証:**
1. Gemini CLIに「`app/main.py`へ安全なコメントを1行追加して」と依頼する
2. 変更後に`/restore`でチェックポイント一覧が表示されることを確認する
3. 直前のチェックポイントに戻し、差分が消えることを確認する
4. `settings.json`を開き、`general.checkpointing.enabled`が保持されていることを確認する

**推奨プロンプト例:**
1. 「`/settings`を開いて、`general.checkpointing.enabled`を`true`にして」
2. 「`app/main.py`に安全なコメントを1行だけ追加して。理由も添えて」
3. 「`/restore`で直前の変更を戻して」

---

## フェーズ2: 基礎 — コンテキストの制御

### 2.0 事前学習（ドキュメントを読む）

**公式ドキュメント:**
- [Project context（GEMINI.md）](https://geminicli.com/docs/cli/gemini-md) — 階層的コンテキストと`/memory`
- [CLI commands](https://geminicli.com/docs/cli/commands/) — `@`記法と`/memory`の概要

**日本語参考リソース:**
- なし（現時点は公式英語ドキュメントを優先）

**読み方（順番と確認観点）:**
1. GEMINI.md を読み、階層的コンテキストの有効範囲を確認する
2. commands を読み、`@`記法と`/memory`の使い分けを確認する
3. 「GEMINI.mdをどの場所に置くか」のルールをメモする

### 2.1 @記法とGEMINI.mdの運用

**この項で学習する概要:**
- `@`記法でファイルやディレクトリを参照できること
- `/memory`で読み込まれたGEMINI.mdを確認できること

**なぜやるのか:**
プロジェクト固有の文脈を正確に渡し、回答の品質を安定させるため。

**学習内容:**
1. `@app/main.py`を読み込んで「日本語で要約して」と依頼する
2. `/memory list`で有効な`GEMINI.md`の一覧を確認する
3. `/memory show`で実際に注入されている内容を確認する

**実践課題:**
1. プロジェクト直下の`GEMINI.md`を開く
2. 末尾に「このリポジトリでは日本語で回答する」「ファイル変更は理由と範囲を明示する」などの指示を追記する
3. 再度`/memory show`で追記内容が反映されていることを確認する

**検証:**
1. 「これからの回答はどの言語で行うか」と質問し、追記内容が反映されていることを確認する
2. 小さな変更提案を依頼し、変更理由が明示されることを確認する
3. `/memory show`の内容が`GEMINI.md`の更新に追随していることを確認する

**推奨プロンプト例:**
1. 「`@app/main.py`を読んで日本語で要約して」
2. 「`/memory list`と`/memory show`を実行して内容を要約して」
3. 「`GEMINI.md`に追記した指示を反映して回答して」

---

## フェーズ3: 実践 — ツールによる実行と検証

### 3.0 事前学習（ドキュメントを読む）

**公式ドキュメント:**
- [Shell tool（run_shell_command）](https://geminicli.com/docs/tools/shell/) — シェル実行の仕様

**日本語参考リソース:**
- なし（現時点は公式英語ドキュメントを優先）

**読み方（順番と確認観点）:**
1. run_shell_command の入力形式と出力形式を確認する
2. 実行の承認フローとエラー時の挙動を確認する
3. 「安全に実行すべきコマンドの範囲」をメモする

### 3.1 ツール実行の基本

**この項で学習する概要:**
- `run_shell_command`で`uv`/`Ruff`/`ty`を実行できること

**なぜやるのか:**
CLI上で検証ループを完結させ、修正までを高速化するため。

**学習内容:**
`uv run ruff check .`を実行する。
1. Gemini CLIに「`uv run ruff check .`を実行して」と依頼する
2. 出力結果の要約を依頼する
3. 実行コマンドと結果が一致しているか確認する

**実践課題:**
1. `uv run ruff check .`を実行する
2. エラーが出たら「指摘された箇所を修正して」と依頼する
3. 修正後に再度`uv run ruff check .`を実行する

**検証:**
`ruff`の終了コードが成功（0）になり、エラーが消えることを確認する。
1. 最終実行でエラーが0件であることを確認する
2. 直前の修正内容が`git diff`相当で確認できることを確認する

**推奨プロンプト例:**
1. 「`uv run ruff check .`を実行して」
2. 「出力のエラー要約と修正方針を提示して」
3. 「修正を適用して、再度`ruff`を実行して」

---

## フェーズ4: 管理 — セッションの保存と再開

### 4.0 事前学習（ドキュメントを読む）

**公式ドキュメント:**
- [Session management](https://geminicli.com/docs/cli/session-management) — 自動保存と再開の考え方
- [CLI commands（/resume）](https://geminicli.com/docs/cli/commands/) — `/resume`の操作

**日本語参考リソース:**
- なし（現時点は公式英語ドキュメントを優先）

**読み方（順番と確認観点）:**
1. session management を読み、自動保存の仕組みを理解する
2. commands で`/resume`の検索・再開方法を確認する
3. 「再開時に引き継がれるもの」をメモする

### 4.1 /resume で会話状態を管理

**この項で学習する概要:**
- 会話が自動保存されること
- `/resume`で過去セッションを一覧から再開できること

**なぜやるのか:**
長期学習での中断・再開を確実にするため。

**学習内容:**
1. `/resume`で自動保存セッションの一覧を開く
2. 検索や並び替えができるか確認する
3. 直近のセッションを開いて戻れることを確認する

**実践課題:**
1. 別テーマで短い会話を1つ行う
2. `/resume`を開く
3. 先ほどのセッションを選択して復帰する

**検証:**
復帰後に直前の文脈が保持されていることを確認する。
1. 直前に話していた話題が引き継がれていることを確認する
2. 復帰後の依頼が文脈に沿って処理されることを確認する

**推奨プロンプト例:**
1. 「`/resume`で前のセッションを開いて」
2. 「直前の文脈を要約して」
3. 「その続きを実行して」

---

## フェーズ5: 効率 — UIと操作の最適化

### 5.0 事前学習（ドキュメントを読む）

**公式ドキュメント:**
- [Keyboard shortcuts](https://geminicli.com/docs/cli/keyboard-shortcuts/) — 主要ショートカット一覧

**日本語参考リソース:**
- なし（現時点は公式英語ドキュメントを優先）

**読み方（順番と確認観点）:**
1. 日常操作で使う頻出ショートカットを先に確認する
2. 承認モード切替や履歴操作のキーを確認する
3. 「競合しやすいキー」をメモする

### 5.1 よく使うショートカットの習得

**この項で学習する概要:**
- `Up/Down`で履歴をたどれること
- `Ctrl+R`で履歴の逆検索ができること
- `Ctrl+Y`でYOLO（自動承認）を切り替えられること
- `Shift+Tab`で承認モードを切り替えられること

**なぜやるのか:**
操作コストを下げ、反復速度を上げるため。

**学習内容:**
1. `Up/Down`で履歴をたどる
2. `Ctrl+R`で逆検索を試す
3. `Ctrl+Y`でYOLO切り替えを試す
4. `Shift+Tab`で承認モードの切り替えを確認する

**実践課題:**
1. 短い検証タスク（例: 「`app/main.py`の関数一覧を出して」）を作る
2. 1回目はショートカット無しで実行する
3. 2回目は`Up/Down`・`Ctrl+R`・`Ctrl+Y`・`Shift+Tab`を意図的に使う

**検証:**
ショートカット使用時の方が明確に操作回数が減ることを確認する。
1. 2回の操作回数を数えて比較する
2. ショートカット利用時の方が少ないことを確認する

**推奨プロンプト例:**
1. 「`app/main.py`の関数一覧を出して」
2. 「直前の依頼をもう一度実行して」

---

## フェーズ6: 安全 — 変更の管理と復元

### 6.0 事前学習（ドキュメントを読む）

**公式ドキュメント:**
- [Checkpointing](https://geminicli.com/docs/cli/checkpointing/) — `/restore`の動作
- [Rewind](https://geminicli.com/docs/cli/rewind/) — 会話状態の巻き戻し

**日本語参考リソース:**
- なし（現時点は公式英語ドキュメントを優先）

**読み方（順番と確認観点）:**
1. checkpointing を読み、戻せる範囲と制限を確認する
2. rewind を読み、会話状態の戻し方を確認する
3. 「ファイル復元と会話復元の違い」をメモする

### 6.1 /restore と /rewind の使い分け

**この項で学習する概要:**
- `/restore`でファイル変更を元に戻せること
- `/rewind`で会話状態を過去に戻せること

**なぜやるのか:**
失敗時の復旧を即時に行うため。

**学習内容:**
1. 小さな変更（1行追加）を依頼する
2. `/restore`で直前の変更に戻す
3. 差分が消えることを確認する

**実践課題:**
1. 小さな変更依頼を行い、その結果を確認する
2. `/rewind`で1つ前の状態に戻す
3. 別の指示で再実行する

**検証:**
ファイルと会話の両方が想定どおり復元されることを確認する。
1. `/restore`後にファイル差分が消えていることを確認する
2. `/rewind`後に会話状態が戻っていることを確認する

**推奨プロンプト例:**
1. 「`app/main.py`に1行だけコメントを追加して」
2. 「`/restore`で元に戻して」
3. 「`/rewind`で一つ前の会話に戻して」

---

## フェーズ7: 拡張 — Agent Skillsの活用

### 7.0 事前学習（ドキュメントを読む）

**公式ドキュメント:**
- [Agent Skills](https://geminicli.com/docs/cli/skills/) — スキルの概念と管理
- [CLI commands（/skills）](https://geminicli.com/docs/cli/commands/) — `/skills`コマンド

**日本語参考リソース:**
- なし（現時点は公式英語ドキュメントを優先）

**読み方（順番と確認観点）:**
1. skills の概念と有効化の影響範囲を確認する
2. `/skills`で利用できるサブコマンドを確認する
3. 「業務に合うスキルの選び方」をメモする

### 7.1 /skillsでスキルを確認

**この項で学習する概要:**
- `/skills list`で利用可能スキルを確認できること
- `/skills enable`/`disable`で有効化を切り替えられること

**なぜやるのか:**
目的別の専門知識を必要な時だけ使えるようにするため。

**学習内容:**
1. `/skills list`でスキル一覧を表示する
2. 1つ選んで`/skills enable <name>`を実行する
3. 短い依頼で挙動を観察する
4. `/skills disable <name>`で無効化する

**実践課題:**
1. `/skills list`で一覧を確認する
2. 1つ選んで`/skills enable <name>`を実行する
3. 短い依頼を行い、挙動の違いを確認する
4. `/skills disable <name>`で無効化する

**検証:**
スキルの有効化状態が一覧表示に反映されることを確認する。
1. `enable`後の一覧表示で状態が変わることを確認する
2. `disable`後に元へ戻ることを確認する

**推奨プロンプト例:**
1. 「`/skills list`で一覧を見せて」
2. 「`/skills enable <name>`を実行して」
3. 「短い依頼を実行して挙動を確認させて」

---

## フェーズ8: 自動化 — カスタムコマンドとフック

### 8.0 事前学習（ドキュメントを読む）

**公式ドキュメント:**
- [Custom commands](https://geminicli.com/docs/cli/custom-commands/) — `.gemini/commands/*.toml`の作成
- [Hooks](https://geminicli.com/docs/hooks/) — フックの概要
- [CLI commands（/hooks）](https://geminicli.com/docs/cli/commands/) — `/hooks`管理コマンド

**日本語参考リソース:**
- なし（現時点は公式英語ドキュメントを優先）

**読み方（順番と確認観点）:**
1. custom commands を読み、TOMLの最小構成を確認する
2. hooks を読み、イベント種別と実行タイミングを確認する
3. `/hooks`で有効化・無効化の操作を確認する

### 8.1 反復作業の自動化

**この項で学習する概要:**
- カスタムコマンドでよく使うプロンプトを短縮できること
- フックで安全チェックやログを自動化できること

**なぜやるのか:**
日常の反復作業を短縮し、品質を安定化するため。

**学習内容:**
1. `.gemini/commands/`にTOMLを作成する
2. 短縮コマンド（例: `/review`）を定義する
3. 実際にコマンドを実行して動作を確認する

**実践課題:**
1. `.gemini/hooks/`に最小構成のフックを作成する
2. 例として`BeforeTool`でツール名をログ出力する
3. `/hooks panel`で有効化状態を確認する
4. 1回ツールを実行してログが出ることを確認する

**検証:**
カスタムコマンドが実行でき、フックが意図したタイミングで動くことを確認する。
1. カスタムコマンドが期待どおりのプロンプトで動くことを確認する
2. フックがツール実行前に反応することを確認する

**推奨プロンプト例:**
1. 「`.gemini/commands/`に`review`コマンドを定義するTOMLを作って」
2. 「`/review`を実行して」
3. 「最小のフックを作って有効化して」

---

## フェーズ9: 外部連携 — Web検索とMCP

### 9.0 事前学習（ドキュメントを読む）

**公式ドキュメント:**
- [Web search tool（google_web_search）](https://geminicli.com/docs/tools/web-search/) — Web検索の使用法
- [Web fetch tool（web_fetch）](https://geminicli.com/docs/tools/web-fetch/) — URL取得の使用法
- [MCP servers](https://geminicli.com/docs/tools/mcp-server) — MCPの設定と`/mcp`

**日本語参考リソース:**
- なし（現時点は公式英語ドキュメントを優先）

**読み方（順番と確認観点）:**
1. web-search を読み、検索結果と引用の扱いを確認する
2. web-fetch を読み、取得可能なURLの範囲を確認する
3. MCP を読み、設定ファイルと`/mcp`の確認方法を把握する

### 9.1 外部情報の取り込み

**この項で学習する概要:**
- `google_web_search`で検索できること
- `web_fetch`でURLの内容を取得できること
- `/mcp`でMCPサーバー状況を確認できること

**なぜやるのか:**
最新情報や外部システムを安全に取り込むため。

**学習内容:**
1. `google_web_search`で技術トピックを検索する
2. 有用そうな結果を1つ選ぶ
3. `web_fetch`で内容を取得し、要点を要約する

**実践課題:**
1. `/mcp`を実行して接続状態を確認する
2. 未接続なら設定例（MCPサーバー定義）を作成する
3. 再度`/mcp`で状態が更新されることを確認する

**検証:**
検索結果に引用が付与され、`/mcp`で接続状態が確認できることを確認する。
1. 検索結果に引用が付与されることを確認する
2. `web_fetch`の要約にURL由来の情報が反映されることを確認する
3. `/mcp`で接続状態が表示されることを確認する

**推奨プロンプト例:**
1. 「`google_web_search`で“Python 3.14 new features”を検索して」
2. 「検索結果の上位URLを`web_fetch`で要約して」
3. 「`/mcp`で接続状態を確認して」

---

## フェーズ10: 応用 — 実践演習

### 10.0 事前学習（ドキュメントを読む）

**公式ドキュメント:**
- [CLI commands](https://geminicli.com/docs/cli/commands/) — 全体の再確認

**日本語参考リソース:**
- なし（現時点は公式英語ドキュメントを優先）

**読み方（順番と確認観点）:**
1. これまで使ったコマンドを中心に再確認する
2. 使っていないコマンドをざっと把握する
3. 「本番で使うコマンド」を候補としてメモする

### 10.1 小さな機能追加を一気通貫で実施

**この項で学習する概要:**
- これまで学んだ機能を組み合わせて実務の流れを再現できること

**なぜやるのか:**
実際の開発フローに落とし込むため。

**学習内容:**
1. 追加する機能を具体化する（`app/main.py`の出力を引数で変更）
2. 影響範囲を確定する（`app/main.py`と`app/README.md`）
3. 実装→検証→README更新の順で進める

**実践課題:**
1. 機能要件を1段落でまとめる
2. 変更方針（対象ファイル・手順）をGemini CLIに確認させる
3. `argparse`で以下の引数を追加する
4. `--name` で出力の名前を指定できる
5. `--times` で出力回数を指定できる（デフォルト1）
6. 実行例を`app/README.md`に追記する
7. 実装→検証→README更新を順に依頼する
8. 完了後に要約と次の改善点を出してもらう

**検証:**
機能が動作し、変更内容がREADMEに反映されることを確認する。
1. `python app/main.py --name Gemini` で出力が変わることを確認する
2. `python app/main.py --times 2` で2回出力されることを確認する
3. `app/README.md`の実行例が実動作と一致することを確認する

**推奨プロンプト例:**
1. 「`app/main.py`に`argparse`で`--name`と`--times`を追加する計画を出して」
2. 「計画に沿って実装して。`app/README.md`に実行例も追記して」

---

## 学習リソース

### 公式ドキュメント
- https://geminicli.com/docs/
- https://geminicli.com/docs/cli/commands/
- https://geminicli.com/docs/cli/keyboard-shortcuts/
- https://geminicli.com/docs/cli/gemini-md
- https://geminicli.com/docs/cli/settings/
- https://geminicli.com/docs/cli/checkpointing/
- https://geminicli.com/docs/cli/rewind/
- https://geminicli.com/docs/cli/skills/
- https://geminicli.com/docs/cli/custom-commands/
- https://geminicli.com/docs/tools/shell/
- https://geminicli.com/docs/tools/web-search/
- https://geminicli.com/docs/tools/web-fetch/
- https://geminicli.com/docs/tools/mcp-server
- https://geminicli.com/docs/hooks/

### コミュニティリソース
- なし（必要に応じて追加）

### 参考記事
- なし（必要に応じて追加）

---

## 次回の学習再開方法

```bash
# 学習を再開する際のコマンド
gemini

# 最初のプロンプト例
"@LEARNING_PLAN.md を読み込んで学習を再開します。現在のフェーズを確認してください。"
```
