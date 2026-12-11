# セキュリティの検査と、脆弱性の連絡

Cocat のコードと依存に入る脆弱性を、GitHub の仕組みで見つける。どの検査をいつ流すかと、脆弱性を見つけた人の連絡の方法を書く。

## 検査の一覧

| 検査 | 何を見るか | いつ流すか | 結果が出る所 |
| --- | --- | --- | --- |
| CodeQL（`.github/workflows/codeql.yml`） | 外から来た値が、エスケープされずに HTML やシェルのコマンドなどへ届く道 | PR、`main` への push、週に 1 回 | Security タブと、PR の行の注記 |
| Dependabot（`.github/dependabot.yml`） | 依存（npm・Maven・pip・Actions）の新しい版と、知られた脆弱性 | 週に 1 回。脆弱性はそのつど | 版を上げる PR |
| secret scanning と push protection | API キーなどの秘密情報 | push のとき | push を止める。すでに入ったものは Security タブ |

### CodeQL

- 調べる言語: TypeScript（アプリ）、Java（`server/opsin`）、Python（`tools`）、GitHub Actions のワークフロー
- どれも組み立てずに調べる（`build-mode: none`）
- 規則の集まり: `security-extended`（既定より広く探す）。設定は `.github/codeql/codeql-config.yml`
- 調べないもの: `tests/` と `e2e/`
- 指摘があっても、この検査で PR は落ちない。指摘は直すか、理由を書いて閉じる。閉じた理由は公開される

Cocat はブラウザだけで動き、利用者の AI のキーをブラウザの中に持つ。そのため、他人の作ったファイルや AI の答えから、ページの中でスクリプトが動くこと（XSS）を特に気にしている。

### Dependabot

- 小さい版上げ（minor・patch）は、種類ごとに 1 つの PR にまとめる
- 大きい版上げ（major）は 1 つずつ別の PR になる
- 版上げの PR もふだんの PR と同じ CI（型チェック・単体テスト・E2E・ビルド）を通してからマージする

## 脆弱性を見つけたとき

公開の Issue には書かず、リポジトリの Security タブの「Report a vulnerability」から知らせてください。報告は作者と報告した人にしか見えません。

個人で作っているので、返事に時間がかかることがあります。
