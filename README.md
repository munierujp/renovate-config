# renovate-config

Shareable Config Presets for Renovate

## Usage

```json
{
  "extends": [
    "github>munierujp/renovate-config"
  ]
}
```

## GitHub Actions・Dockerの固定と更新

既定の共通設定には、Renovate公式の次のプリセットを含みます。

- [`helpers:pinGitHubActionDigests`](https://docs.renovatebot.com/presets-helpers/#helperspingithubactiondigests): リポジトリを参照するActions・再利用可能ワークフローを完全なコミットSHAで固定する更新を提案します。
- [`docker:pinDigests`](https://docs.renovatebot.com/presets-docker/#dockerpindigests): Dockerイメージのdigest固定を提案します。適用範囲・例外は公式プリセットの仕様に従います。
- [`customManagers:githubActionsVersions`](https://docs.renovatebot.com/presets-customManagers/#custommanagersgithubactionsversions): 注釈付きの`*_VERSION`環境変数を更新します。

利用側で公式プリセットや独自の正規表現を重ねて指定する必要はありません。
リポジトリごとに現在のバージョンや参照先が異なっていても、その記載に基づいて更新を提案します。

Actionsは`uses: owner/action@<完全なSHA> # vX.Y.Z`の形式とし、コメントには完全なリリースバージョンを記載してください。
RenovateはSHAとバージョンコメントを更新します。メジャータグだけのコメントを完全なバージョンへ揃える処理は、このプリセットでは行いません。
Docker形式のActionsは`uses: docker://image:version@sha256:<digest>`で固定し、標準のGitHub Actionsマネージャーで更新します。
このリポジトリの検証CIもSHAと完全なバージョンコメントを使います。

タグの付け替えにより取得内容が勝手に変わることを防ぐため、[GitHubもActionsのSHA固定を推奨しています](https://docs.github.com/en/actions/reference/security/secure-use#using-third-party-actions)。
固定したコード・イメージ自体の安全性を保証する機能ではないため、更新PRでは参照先の変更とリリース内容を確認してください。
Renovate設定は更新提案のためのもので、GitHub側のSHA固定必須ポリシーを有効にするものではありません。

### 環境変数で指定するバージョン

ワークフロー内の`*_VERSION`環境変数の直前に`renovate:`コメントを付けると、その変数が更新対象になります。

```yaml
env:
  # renovate: datasource=github-tags depName=rhysd/actionlint extractVersion=^v(?<version>\d+\.\d+\.\d+)$
  ACTIONLINT_VERSION: 1.7.12
```

これは汎用の記述例です。注釈のない変数は、このプリセットの更新対象になりません。
バージョン変数の更新だけでは、外部スクリプトや配布物の内容固定・完全性検証は行いません。
ActionsやDockerの形式で参照できる場合は、それぞれSHA・digestを固定して標準マネージャーで更新できます。
利用側で`enabledManagers`を制限している場合、環境変数の管理には`custom.regex`も含めてください。
