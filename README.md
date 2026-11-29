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

## GitHub Actionsのバージョン管理

既定の共通設定には、Renovate公式の[`customManagers:githubActionsVersions`](https://docs.renovatebot.com/presets-customManagers/#custommanagersgithubactionsversions)を含みます。
利用側で公式プリセットや独自の正規表現を重ねて指定する必要はありません。

ワークフロー内の`*_VERSION`環境変数の直前に`renovate:`コメントを付けると、その変数が更新対象になります。
たとえば、actionlintを公式ダウンロードスクリプトで取得する場合は、次のように記述できます。

```yaml
env:
  # renovate: datasource=github-tags depName=rhysd/actionlint extractVersion=^v(?<version>\d+\.\d+\.\d+)$
  ACTIONLINT_VERSION: 1.7.12
```

取得URLのリリースタグには`v${ACTIONLINT_VERSION}`、本体のバージョン指定には`"$ACTIONLINT_VERSION"`を使うと、1か所の更新が両方へ反映されます。
各リポジトリのコメントに指定された参照先と現在の値を読み取るため、利用ツールや現在のバージョンが異なっていても利用できます。
特定のツールやバージョンへの固定は行いません。注釈のない環境変数は、このプリセットの更新対象になりません。

GitHub Actions等の対象ファイル・注釈の書式は公式プリセットの仕様に従います。
利用側で`enabledManagers`を制限している場合は`custom.regex`も含めてください。
