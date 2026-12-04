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

## 既定の更新方針

既定の共通設定は、Renovate公式の[`config:best-practices`](https://docs.renovatebot.com/presets-config/#configbest-practices)を継承します。
開発依存のバージョン固定、週次のロックファイルメンテナンス、Renovate設定の移行PR、長期間リリースのない依存の検出が有効になります。

## GitHub Actions・Dockerの固定と更新

`config:best-practices`には、次の固定用プリセットが含まれます。

- [`helpers:pinGitHubActionDigests`](https://docs.renovatebot.com/presets-helpers/#helperspingithubactiondigests): リポジトリを参照するActions・再利用可能ワークフローを完全なコミットSHAで固定する更新を提案します。
- [`docker:pinDigests`](https://docs.renovatebot.com/presets-docker/#dockerpindigests): Dockerイメージのdigest固定を提案します。適用範囲・例外は公式プリセットの仕様に従います。

共通設定では、バージョン環境変数の更新用プリセットも追加しています。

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

## パッケージ公開後の待機設定との同期

既定の共通設定では、`npm`マネージャーに対して`minimumReleaseAgePackageManagerSync`を有効にします。
このマネージャーはnpm・pnpm・Yarnを扱います。CargoやPoetryなど、ほかのマネージャーでは有効にしません。
この機能はRenovate公式で実験的とされており、今後仕様が変わる可能性があります。各パッケージマネージャーの設定を更新判定にも使う目的で採用します。

`config:best-practices`に含まれる[`security:minimumReleaseAgeNpm`](https://docs.renovatebot.com/presets-security/#securityminimumreleaseagenpm)により、通常のnpmパッケージ更新では公開後3日の待機が適用されます。
より長く待機させるには、たとえばnpmでは利用側の`.npmrc`に次のように記述します。

```ini
min-release-age=7
```

Renovateはこの日数を更新候補の判定にも使います。npm自身でこの設定を適用するにはnpm 11.10.0以降が必要です。
Renovateが参照するのは、ロックファイルと同じディレクトリの`.npmrc`またはRenovateの`npmrc`設定で、親ディレクトリの`.npmrc`を探索するものではありません。
pnpmは`pnpm-workspace.yaml`、Yarnは`.yarnrc.yml`など、それぞれの設定と対応バージョンに従います。
パッケージマネージャーによって日数・分数などの単位や対応範囲が異なるため、[Renovate公式の連携仕様](https://docs.renovatebot.com/key-concepts/minimum-release-age/)を確認してください。

Renovate側にも`minimumReleaseAge`を指定した場合、更新候補の判定ではパッケージマネージャーの設定との大きい方が適用されます。
この共通設定は、パッケージマネージャー独自の既定値や利用側の待機設定を無効化しません。
同期の有効化は待機の扱いだけでなく、ロックファイル更新に渡す設定やlock file maintenanceの動作にも影響します。
npmのlock file maintenanceで`--before`の期限により`ETARGET`が発生した場合、同期有効時は制限を外して再試行せず、artifact errorとして報告されます。通常の依存更新まで一律に再試行を止めるものではありません。

Renovateのセキュリティ更新は待機を省略しますが、npm等が自身の設定でインストールを拒否する場合は、利用側で緊急更新の例外手順を確認する必要があります。
また、待機日数は安全性を保証するものではありません。

利用側でこの同期を無効にする場合は、共通設定の参照に加えて次を指定します。

```json
{
  "extends": [
    "github>munierujp/renovate-config"
  ],
  "npm": {
    "minimumReleaseAgePackageManagerSync": false
  }
}
```

同期を無効にしても、`config:best-practices`による3日の待機と、各パッケージマネージャーが自身で適用する待機設定は引き続き有効です。
機能の状態と適用範囲は[公式の設定仕様](https://docs.renovatebot.com/configuration-options/#minimumreleaseagepackagemanagersync)で確認できます。
