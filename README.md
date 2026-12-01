# TSUBAME4 Agent Skills

TSUBAME4.0 の公式 AI エージェント利用ポリシーに沿って、AI エージェントが安全に HPC 作業を計画・実行するための非公式 Agent Skills です。

## Installation

プロジェクトのルートで実行してください（Node.js 22.20 以降）。

```bash
npx skills add assb-lab/tsubame4-agent-skills
```

Codex / Claude Code にグローバルインストールする例（ローカルPCで実行）:

```bash
npx skills add assb-lab/tsubame4-agent-skills -g -a codex -a claude-code --skill tsubame4-policy
```

インストール済みSkillの更新:

```bash
npx skills update
```

## Available skills

| Skill | Purpose |
| --- | --- |
| [tsubame4-policy](skills/tsubame4-policy/SKILL.md) | 最新の利用規則の確認、SSH、ジョブ投入・監視、資源・ストレージ利用、異常時対応の事前チェック |

## Usage

エージェントに「tsubame4-policy を使用して TSUBAME4 の公式利用ポリシーを確認し、それに従ってジョブスクリプトを作成して」と指示してください。ポリシーの確認を実行・委譲前に行います。

本Skillは公式ポリシー全文の固定コピーではありません。前回の確認から24時間以上経過している場合は最新版の確認が必要です。Skillの更新だけでは公式ポリシーの確認に代わりません。

- [公式AIエージェント利用ポリシー（日本語・正本）](https://www.t4.cii.isct.ac.jp/docs/handbook.ja/ai_policy/)
- [公式ドキュメント内の同ポリシー](https://www.t4.cii.isct.ac.jp/docs/all/handbook.ja/ai_policy/)
- [Agent Skills specification](https://agentskills.io/specification)
- [skills CLI](https://github.com/vercel-labs/skills)

## Scope and disclaimer

東京科学大学・TSUBAME4の公式配布物ではありません。公式ポリシーと関連規則を優先してください。Skillは指示の集合であり、分散ロックや利用制限を技術的に強制するソフトウェアではありません。ログインノード上でAIエージェント自体を実行しないでください。

## License

See [LICENSE](LICENSE). The official TSUBAME4 documentation is not relicensed by this repository.
