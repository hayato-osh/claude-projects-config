# claude-projects-config

Claude Projects 用の設定リポジトリ（[projects-core](https://github.com/u-ichi/agent-plugins/tree/main/plugins/projects-core) 用、[projects-core-config-template](https://github.com/u-ichi/projects-core-config-template) から作成）。

- `AGENTS.md` → `projects/<project>/AGENTS.md` の順につないだものが、毎時プロジェクト指示に反映される
- `plugins/hayato-projects-rules/` は claude.ai に marketplace として足すと全プロジェクトの会話で使える skill（`coordinator-rules`・`thread-rules`）
- `AGENTS.md` を変える PR の前に `projects-core instruction-size` で 16,000 文字以下を確かめる

| ディレクトリ | Claude Projects のプロジェクト |
|---|---|
| `projects/personal-dev/` | 個人開発 |
