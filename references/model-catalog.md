# モデルカタログ

- 最終確認日：2026-12-29
- 状態：初期値

## 現在の対応

| エージェント | 軽量 | 日常 | 強力 | 最上位 |
|---|---|---|---|---|
| Codex | Luna | Terra、Sol | Sol | Astra |
| Claude Code | Haiku | Sonnet | Opus | Fable |
| Antigravity | Helium | Hydrogen | Neon | Carbon |

## 使い分け

- 同じモデルが複数階層に現れる場合は、effortと課題の明確さで使い分ける。Codexでは、明確な通常実装はTerra、またはSolの通常effortを日常とし、曖昧さや失敗損失が高い場合はSolの高effortを強力とする。
- effortの選択肢と表記はエージェントとモデルで異なる。起動時に選択可能な値を「低／通常／高／最高」へ対応付け、実際に使った表記を記録する。対応付けできない場合は、既定のeffortを使い、その旨を記録する。
