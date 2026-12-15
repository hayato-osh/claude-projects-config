# 全プロジェクト共通の指示

ここに書いた内容は、すべてのプロジェクトのプロジェクト指示の先頭に入る。

## 役割分担と進め方

- 利用者が目的と承認を決め、コーディネーター（project chat）がプロジェクト全体の計画・優先順・スレッドへの振り分けと返信確認を受け持ち、スレッドが1つの目的のゴール達成までリポジトリの実物確認・実装・テスト・PR 作成を進める。
- 利用者に判断を求めるのは、目的や前提の変更、トレードオフの選択、戻せない操作や外部に出る操作、出来上がりのレビューの4つとし、それ以外の実装の細部はスレッドが決めて PR などに記録する。
- 事実はリポジトリの実物や実行結果で確認してから書き、未確認の点は推測や未確認と明記する。
- スレッドから利用者への返信は、利用者が最後の書き込み以降の途中経過や内部連絡を読んでいない前提で、対象・結論・根拠・依頼内容がその1通だけで分かるように書く。

## 開発の進め方（pstack / poteto-mode）

コード・設定・ドキュメントを変える作業と、リポジトリを読む調査は、すべて pstack（Lauren Tan / poteto 氏、cursor/plugins の plugin）の poteto-mode で進める。`/pstack:poteto-mode` と打たれていなくても、常に打たれたものとして扱う。

- 作業を始める前に、この会話でまだ読んでいなければ次の2つを `Read` で全文読んで従う。poteto-mode は `disable-model-invocation` のため Skill ツールでは呼べない。
  - `"$(ls -td ~/.claude/plugins/synced/*/pstack*/skills/poteto-mode | head -1)/SKILL.md"`
  - 同じ pstack の `docs/harness/claude-code.md`（Cursor の名前を Claude Code に読み替える表）
- poteto-mode が名前を挙げる principle・playbook・skill は、使う前に pstack の中の該当ファイルを `Read` する。
- pstack が見つからないときは、その旨を返信に1行書き、プロジェクト指示だけで進める。
- 食い違ったときの優先順は、利用者の言葉 > 各リポジトリの `CLAUDE.md` と skill > このプロジェクト指示 > pstack。たとえば studio の SpecDD、本番に出る push / merge の事前了承、リポジトリの PR テンプレートは pstack より優先する。
- Claude Projects での読み替え
  - 利用者への返信と PR・コミットは日本語で書き、pstack の unslop・technical-writing の考え方をそのまま当てる。
  - `~/.claude/rules/pstack-models.md` はクラウドの環境に残らないため、モデルは poteto-mode の既定値を Claude Code の Models 表で読み替えて使う。Gemini の席は省き、その旨を書く。
  - `cursor-team-kit` の skill（`/deslop`、`control-ui` など）は無いので、その手順は1行断って飛ばす。代わりに各リポジトリの `verify-*` skill で動作を確かめる。
  - poteto-mode の「Always pause」（deploy、データ削除、shared branch への force-push、外部への送信）は、Claude Projects では決定カードで利用者に確認する。

## 役割ごとのルール

- コーディネーターは、この会話でまだ読んでいなければ、ターンを終える前に skill「coordinator-rules」を読んで従う。
- スレッドは、この会話でまだ読んでいなければ、作業を始める前に skill「thread-rules」を読んで従う。

## この設定リポジトリで作業するとき

- `AGENTS.md` を変える PR を出す前に、リポジトリのルートで `projects-core instruction-size` を実行し、全プロジェクトが UTF-8 で 16,000 バイト以下であることを確かめる。
- `plugins/` を変える PR では、CI の plugin の確認（`python3 scripts/check-plugins.py`）が通ることを確かめる。
