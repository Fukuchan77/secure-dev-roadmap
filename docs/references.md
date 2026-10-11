# 参考リポジトリ一覧（2026-10-11 検証）

- 「最終コミット」は 2026-10-11 に既定ブランチの先頭コミットを取得して確認した日付です。メンテナンスが続いているかの目安にしてください。
- ⚠ は侵害歴・移転・非推奨などの注意事項があることを示します。

## 標準・ガイドライン

| リポジトリ | 用途 | 最終コミット | 備考 |
|---|---|---|---|
| [OWASP/Top10](https://github.com/OWASP/Top10) | Top 10:2025 | 2026-09-24 | 公開版：https://owasp.org/Top10/2025/ |
| [OWASP/API-Security](https://github.com/OWASP/API-Security) | API Security Top 10:2023 | 2026-09-21 | 2023年版が現行 |
| [OWASP/CheatSheetSeries](https://github.com/OWASP/CheatSheetSeries) | 実装の指針（REST Security、Authorization など） | 2026-10-08 | JPCERT の注意喚起でも参照されている |
| [OWASP/ASVS](https://github.com/OWASP/ASVS) | 検証要件 | 2026-10-05 | `v5.0.0_release` タグあり（ASVS 5.0） |
| [OWASP/masvs](https://github.com/OWASP/masvs) | モバイルアプリの検証要件 | 2026-09-21 | JPCERT ケース B（アプリ解析）への対策 |
| [owaspsamm/core](https://github.com/owaspsamm/core) | 組織の成熟度モデル（SAMM） | 2026-07-06 | – |

## 演習環境

| リポジトリ | 用途 | 最終コミット | 備考 |
|---|---|---|---|
| [juice-shop/juice-shop](https://github.com/juice-shop/juice-shop) | Web 脆弱性の総合演習 | 2026-10-08 | v20.2.0。`bkimminich/juice-shop` |
| [OWASP/crAPI](https://github.com/OWASP/crAPI) | API 脆弱性の演習 | 2026-09-09 | 手順が「リポジトリの zip を取得して `deploy/docker` で起動」に変わった |
| [digininja/DVWA](https://github.com/digininja/DVWA) | 基礎的な Web 脆弱性 | 2026-10-07 | – |
| [WebGoat/WebGoat](https://github.com/WebGoat/WebGoat) | 解説付きのレッスン | 2026-10-11 | – |
| [erev0s/VAmPI](https://github.com/erev0s/VAmPI) | REST API | 2026-04-07 | – |
| [dolevf/Damn-Vulnerable-GraphQL-Application](https://github.com/dolevf/Damn-Vulnerable-GraphQL-Application) | GraphQL | 2025-05-24 | 更新がやや少ない |
| [ReversecLabs/damn-vulnerable-llm-agent](https://github.com/ReversecLabs/damn-vulnerable-llm-agent) | LLM エージェントへのプロンプトインジェクション | 2025-06-25 | ⚠ 旧 WithSecureLabs から移転 |

## SCA・SBOM・依存の更新

| リポジトリ | 用途 | 最終コミット | 備考 |
|---|---|---|---|
| [pypa/pip-audit](https://github.com/pypa/pip-audit) | Python の SCA | 2026-09-25 | v2.10.1 |
| [astral-sh/uv](https://github.com/astral-sh/uv) | `uv audit`（プレビュー） | 2026-10-11 | ⚠ 偽陰性のバグ報告あり（#22102） |
| [pnpm/pnpm](https://github.com/pnpm/pnpm) | audit・sbom・クールダウン | 2026-10-11 | 12.12.x（npm の `latest` は 11 系） |
| [google/osv-scanner](https://github.com/google/osv-scanner) | 多言語の SCA | 2026-10-09 | Action：`google/osv-scanner-action` v2.6.0 |
| [anchore/syft](https://github.com/anchore/syft) / [anchore/grype](https://github.com/anchore/grype) | SBOM 生成と脆弱性照合 | 2026-10-09 | – |
| [renovatebot/renovate](https://github.com/renovatebot/renovate) | 依存の自動更新 | 2026-10-10 | `minimumReleaseAge` を設定する |

## SAST・シークレット・IaC

| リポジトリ | 用途 | 最終コミット | 備考 |
|---|---|---|---|
| [semgrep/semgrep](https://github.com/semgrep/semgrep) | SAST | 2026-10-07 | – |
| [github/codeql](https://github.com/github/codeql) | SAST（クエリ群） | 2026-10-09 | private リポジトリでは GitHub Advanced Security が必要 |
| [gitleaks/gitleaks](https://github.com/gitleaks/gitleaks) | シークレット検知 | 2026-07-22 | Action v3.0.0。組織アカウントではライセンスキーが必要 |
| [trufflesecurity/trufflehog](https://github.com/trufflesecurity/trufflehog) | シークレット検知（有効性も検証） | 2026-10-09 | – |
| [aquasecurity/trivy](https://github.com/aquasecurity/trivy) | コンテナ・IaC | 2026-10-09 | ⚠ **2026-03 に侵害歴あり**（GHSA-69fq-xp46-6x23）。修正後の版を SHA またはダイジェストで固定する |
| [bridgecrewio/checkov](https://github.com/bridgecrewio/checkov) | IaC | 2026-10-11 | ⚠ KICS の関連 Action にも 2026-03 に侵害が報告されている |

## CI/CD のハードニング

| リポジトリ | 用途 | 最終コミット | 備考 |
|---|---|---|---|
| [zizmorcore/zizmor](https://github.com/zizmorcore/zizmor) | GitHub Actions の静的監査 | 2026-10-07 | v1.30.1。Action：`zizmorcore/zizmor-action` v0.6.4 |
| [step-security/harden-runner](https://github.com/step-security/harden-runner) | ランナーの外向き通信の監視・制限 | 2026-10-07 | v2.22.1。既定は `egress-policy: block` |
| [ossf/scorecard](https://github.com/ossf/scorecard) | リポジトリの評価 | 2026-10-11 | Action v2.4.4 |
| tj-actions/changed-files | 反面教材 | – | ⚠ CVE-2025-30066。v46.0.1 以降で修正 |

## DAST

| リポジトリ | 用途 | 最終コミット | 備考 |
|---|---|---|---|
| [zaproxy/zaproxy](https://github.com/zaproxy/zaproxy) | DAST | 2026-10-08 | v2.17.0 |
| [zaproxy/action-baseline](https://github.com/zaproxy/action-baseline) / [action-api-scan](https://github.com/zaproxy/action-api-scan) / [action-full-scan](https://github.com/zaproxy/action-full-scan) | CI 用 Action | – | v0.15.0 / v0.10.0 / v0.13.0（node24） |

## AI・エージェント

| リポジトリ | 用途 | 最終コミット | 備考 |
|---|---|---|---|
| [microsoft/agent-governance-toolkit](https://github.com/microsoft/agent-governance-toolkit) | 実行時のガバナンス | 2026-10-08 | **MIT ライセンス**、v4.0.0。一部の構成要素は Preview |
| [microsoft/PyRIT](https://github.com/microsoft/PyRIT) | レッドチーミング | 2026-10-11 | ⚠ **Azure/PyRIT から移転**（旧リポジトリの更新は 2026-03 で止まっている） |
| [NVIDIA/garak](https://github.com/NVIDIA/garak) | LLM の脆弱性スキャン | 2026-10-10 | – |
| [promptfoo/promptfoo](https://github.com/promptfoo/promptfoo) | 評価・レッドチーミング（OWASP 向けプラグインあり） | 2026-10-10 | – |
| [NVIDIA/NeMo-Guardrails](https://github.com/NVIDIA/NeMo-Guardrails) | ガードレール | 2026-10-10 | – |
| [meta-llama/PurpleLlama](https://github.com/meta-llama/PurpleLlama) | LlamaFirewall・Prompt Guard | 2026-09-29 | – |

## 検知ルール

| リポジトリ | 用途 | 最終コミット | 備考 |
|---|---|---|---|
| [SigmaHQ/sigma](https://github.com/SigmaHQ/sigma) | SIEM 共通の検知ルール | 2026-10-06 | webserver カテゴリに Web シェル・スキャナの検知ルールがある |
