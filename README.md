# renovate-config

Renovate の共通プリセットです。

## 使い方

利用先の `renovate.json` に追加します。

```json
{
  "extends": ["github>munierujp/renovate-config"]
}
```

## 主な設定

- [`config:best-practices`](https://docs.renovatebot.com/presets-config/#configbest-practices) を継承します。GitHub Actions の SHA 固定、Docker の digest 固定、npm パッケージの公開後3日待機などが含まれます。
- メジャーバージョンごとに更新 PR を分け、パッチ更新もマイナー更新と分けます。
- ワークフロー内の `renovate:` コメント付き [`*_VERSION` 環境変数](https://docs.renovatebot.com/presets-customManagers/#custommanagersgithubactionsversions) を更新します。
- [npm・pnpm・Yarn の待機設定](https://docs.renovatebot.com/key-concepts/minimum-release-age/) を Renovate の更新判定に反映します。同期は利用先で `npm.minimumReleaseAgePackageManagerSync` を `false` にすると無効にできます。
