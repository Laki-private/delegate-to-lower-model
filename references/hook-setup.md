# 毎プロンプト・ルーターリマインダーフック（推奨・任意）

このスキルの判定ルールはdescription（常時文脈）に載っているため、フックなしでも機能する。
そのうえで、判定の実施を毎プロンプト機構的に後押ししたい場合は、Claude Codeの `settings.json`
（ユーザー全体に効かせるなら `~/.claude/settings.json`、プロジェクト単位なら `.claude/settings.json`）に
次のフックを追加する。

`settings.json` がまだ無い／`hooks` が空の場合の最小例（このまま保存すれば動く）:

```json
{
  "hooks": {
    "UserPromptSubmit": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "echo 'Router check (delegate-to-lower-model): tools first / delegate only fixed-spec, machine-verifiable minimal work to haiku-sonnet / else direct. Token economy: read only needed line ranges, never re-read, dump big outputs to file and read selectively, no needless code/log transcription, stop verifying once primary evidence suffices. Open the skill body only when delegating.'",
            "timeout": 5
          }
        ]
      }
    ]
  }
}
```

既存の `settings.json` に他の設定やフックがある場合は、`hooks` 配下に `UserPromptSubmit` のブロックをマージする（既存項目を消さないこと）。

- 効果: 毎ユーザープロンプトに約70トークンのリマインダー（ルーター判定＋v3のトークン経済）を注入し、常時ルーター判定の実施を後押しする。委譲が1回成立すれば十分に回収できる水準。
- シェル指定は省略している。OS既定（POSIXはbash、WindowsはGit Bashが無ければPowerShell）のどちらでも、この `echo '...'` はそのまま動く。
- `settings.json` は端末ごとの設定ファイルなので、複数PCで使う場合は各PCで追加が必要。
- このファイルはスキル実行時には読み込まれない（セットアップ専用）。
