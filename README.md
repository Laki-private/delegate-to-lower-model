# delegate-to-lower-model

Codex 5.6 Sol の判断品質を維持したまま、実装や定型作業を必要な範囲だけ下位モデルへ任せ、総トークン消費を抑える常時ルーターです。

> 非公式のコミュニティスキルです。OpenAIによる公式配布物ではありません。

## 主な動作

- 5.6 Solを使う全タスクで、ユーザーの指定がなくても最初に発動します。
- 「決定的なツールで処理」「5.6 Solが直接処理」「下位モデルへ限定委譲」の3通りから選びます。
- 仕様、設計、根本原因、リスク、権限、最終合否は5.6 Solが保持します。
- 品質を維持でき、指示・実行・検収・手戻りを含む総トークンが明確に減る場合だけ委譲します。
- 下位モデルを実際に指定または確認できない環境では、下位モデルを使ったとは扱いません。

## インストール

### macOS / Linux

```bash
git clone https://github.com/Laki-private/delegate-to-lower-model.git
mkdir -p ~/.codex/skills
cp -R delegate-to-lower-model/skills/delegate-to-lower-model ~/.codex/skills/
```

### Windows PowerShell

```powershell
git clone https://github.com/Laki-private/delegate-to-lower-model.git
New-Item -ItemType Directory -Force "$env:USERPROFILE\.codex\skills" | Out-Null
Copy-Item -Recurse -Force ".\delegate-to-lower-model\skills\delegate-to-lower-model" "$env:USERPROFILE\.codex\skills\"
```

インストール後、新しいCodexタスクを開始してください。

## 構成

```text
skills/delegate-to-lower-model/
├── SKILL.md
├── agents/openai.yaml
└── references/delegation-playbook.md
```

常時読む判断規則は `SKILL.md` に絞り、詳しい委譲手順は必要な場合だけ `references/delegation-playbook.md` から読み込みます。

## 制約

- 実行環境が下位モデルの選択機能を提供していない場合、スキルだけでその機能を追加することはできません。
- プラットフォーム内部の非公開な推論トークン数を直接測定・制御するものではありません。
- 外部への送信、push、デプロイなどの承認境界は変更しません。

## License

[MIT License](LICENSE)
