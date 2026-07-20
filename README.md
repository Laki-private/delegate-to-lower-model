# delegate-to-lower-model

Claude Code 用スキル（OpenAI Codex CLI でも利用可）。上位モデル（Fable / Opus など）が主担のセッションに**常時委譲ルーター**を組み込み、機械的な作業だけを下位モデル（Haiku / Sonnet）へ切り出して総トークン消費を抑えます。品質の下限は「上位モデル単独で処理した場合と同等」に固定することを設計目標とし、そのための検収ゲートをスキル側に持たせています。

> 非公式のコミュニティスキルです。Anthropic / OpenAI の公式配布物ではありません。

*English summary: [see below](#english-summary).*

## 何をするスキルか

毎タスクの作業前に、次の3択を無言で判定します。

1. **ツール** — 検索・整形・テスト実行など、決定的ツールで済む部分はモデルより先にツールで処理
2. **委譲** — 「仕様固定・実行中の判断ゼロ・機械判定可能な合格条件・可逆・総トークン（指示+文脈+実行+検収+手戻り）が直接処理より明確に小」を全て満たす最小部分だけを Haiku / Sonnet へ
3. **直接** — それ以外すべて。意図・仕様確定・設計・根因認定・リスク判断・法的判断・対外文面・最終検収は、条件を満たしても委譲しない絶対除外

僅差・不明なら委譲しません。誤る方向を常に「品質安全側（=直接処理）」に倒す設計です。

さらに v3（2026-07-21）で、委譲の有無に関わらず**上位モデル自身の読み書きを節約するトークン経済ルール**を常時層（description）に追加しました。Read は必要な行範囲のみ・同一内容の再読禁止・長いコマンド出力はファイル経由で必要部分のみ・応答へのコード/ログ転載は file:line 参照で代替・検証は一次証拠が揃い次第停止・結論だけ要る広範な読解は Explore(Haiku) を検討。委譲先へ渡す文脈も、ファイルの中身を貼らずパス＋行範囲を渡す方式です。

## 設計 — 3層構造でスキル自体のトークン税を抑える

Claude Code のスキルは、description（frontmatter）が常時システムプロンプトに載り、本文は Skill ツール発動時に初めて読み込まれます。本文を毎ターン読み込むと、それだけで1,000トークンを超える固定費になります。そこで：

| 層 | 読み込まれるタイミング | 役割 |
|---|---|---|
| description | 常時（それ自体が数百トークンの固定費。毎ターン本文をロードするより安い、という比較で採用） | 3択の判定ルールと絶対除外＋上位自身のトークン経済（v3）。日常の判定はここで行う |
| SKILL.md 本文 | 委譲を実行すると決めた時のみ | 委譲の手順書（モデル選択・渡す仕様・検収）と、委譲実行時の追加除外（commit・デプロイ・自動パイプラインが読むファイル等） |
| references/delegation-playbook.md | 大量定型（目安 N≥10）のみ | 大量並列の手順（canary・判定器の健全性確認など） |

委譲時は必ず本文を開く設計なので、本文側の追加除外が判定から漏れることはない、という分担です。

## 品質を守るゲート（抜粋）

- **対外文面・法的判断は形を問わず委譲しない** — 「契約書N通に同じ修正」のような同型展開の見た目でも対象外
- **対象リスト（母集団）の確定は委譲しない** — 上位が grep 等の機械的手段で件数を固定してから渡す。探索エージェントの結果は候補扱い
- **検収は自己申告を信用しない** — `git diff` の機械列挙が起点。下位の `changed:` 申告は突合にのみ使い、申告外の差分が1件でもあれば不合格
- **非ファイル成果（抽出・要約・コマンド結果）は原典と突き合わせるまで採用しない**
- **大量定型は「判定器のNGテスト → canary 1〜2件 → 全件機械照合」の順** — 照合スクリプト自体の誤全緑（false green）と、仕様誤読のN件波及を先に潰す
- **エスカレーションの終端** — Sonnet で能力不足なら直接処理へ切替。上位モデルのサブエージェントへの再委譲はしない

## インストール

```bash
# macOS / Linux
git clone https://github.com/Laki-private/delegate-to-lower-model.git ~/.claude/skills/delegate-to-lower-model
```

```powershell
# Windows
git clone https://github.com/Laki-private/delegate-to-lower-model.git "$env:USERPROFILE\.claude\skills\delegate-to-lower-model"
```

インストール後、新しい Claude Code セッションからスキル一覧に載ります。ユーザーが言及しなくても判定が走る設計です。

### OpenAI Codex CLI で使う場合

インストール先を `~/.codex/skills/delegate-to-lower-model` に読み替えてください。発動導線は `agents/openai.yaml` です。Codex側でも判定ルールは同じで、上位モデル（5.6 Sol など）が判定を行い、下位モデルを指定・確認できない環境では委譲扱いにしない設計です。なお v1（2026-07-13公開）は Codex 専用の構成でしたが、v2 でリポジトリ直下にスキル一式を置く構成へ変更しました。clone 先をスキルフォルダに直接指定すれば追加のコピー作業は不要です。

### 推奨: 毎プロンプトのリマインダーフック（任意）

判定の実施を毎プロンプト機構的に後押しする軽量フック（約70トークン/プロンプト。ルーター判定＋トークン経済のリマインダー）を用意しています。設定方法は [references/hook-setup.md](references/hook-setup.md) を参照してください。

## 検証について

実業務を模した12種類のタスク（条文引用・クライアント向け文書・511件の一括変換・障害の原因調査・自動パイプラインが読むファイルへの追記など）で、スキルの記載（description＋本文）だけを判断材料にしたルーティング模擬試験を実施しています。委譲/直接/ツールの振り分けが意図どおりであること、本文ロードが委譲時のみに限定されること、境界ケースが品質安全側（直接処理）に倒れることを確認しました。

## 動作環境・注意

- 本文中の Agent tool／Workflow／Explore は、いずれも Claude Code のサブエージェント実行機能を指します（公式ドキュメント: https://code.claude.com/docs ）。Workflow が使えない環境では Agent tool の並列起動で代替できます
- 本文中のツール仕様（Agent tool の `model` パラメータ、Workflow の `agent()` オプション、`subagent_type: 'Explore'` 等）は Claude Code v2.1.186 時点で実仕様との一致を確認しています。将来のバージョンで変わる可能性があります
- スキル本文は日本語です（判定ルール・手順とも）
- OpenAI Codex CLI とスキルフォルダを共用する場合、`agents/openai.yaml` が発動導線になります。委譲先モデルを指定・確認できない環境では委譲扱いにしない設計です
- 削減幅はタスク構成に依存します。委譲が成立しないタスクでは削減は生じません

## English summary

A Claude Code skill that adds an **always-on delegation router** to sessions driven by top-tier models (Fable / Opus). Before every task it silently picks one of three routes: deterministic **tools** first; **delegate** only the minimal portion that is fully specified, requires zero in-flight judgment, has machine-checkable pass criteria, is reversible, and clearly costs fewer total tokens; otherwise the top model handles it **directly**. Intent, specs, design, root-cause analysis, risk and legal judgment, client-facing text, and final acceptance are never delegated. Ties resolve toward direct handling — the quality-safe side.

To keep the skill's own token overhead low, the three-way routing rules and hard exclusions live in the frontmatter description (always in context); the skill body — delegation-time guardrails, model selection, and acceptance gates — is loaded only when actually delegating, and the bulk-operations playbook only for large repetitive jobs (N≥10). Acceptance is grounded in primary evidence: `git diff` enumeration instead of the delegate's self-report, source-text cross-checks for extractions, and seeded-failure tests for verification scripts. v3 adds an always-on token-economy clause for the top model itself: read only the needed line ranges, never re-read, route long command outputs through files, cite file:line instead of transcribing code, stop verifying once primary evidence suffices, and hand files to delegates by path + line range rather than pasted content. The skill text itself is in Japanese.

## License

[MIT](LICENSE)
