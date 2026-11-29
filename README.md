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

## actionlintプリセット

公式ダウンロードスクリプトでactionlintを取得する場合は、任意のプリセットを追加できます。
既定のプリセットには含まれないため、利用するリポジトリで明示的に指定します。

```json
{
  "extends": [
    "github>munierujp/renovate-config",
    "github>munierujp/renovate-config:actionlint"
  ]
}
```

`.github/workflows/`直下の`.yml`・`.yaml`を対象に、次の取得形式からスクリプトのコミットSHAと本体バージョンを1つの依存として抽出します。
Renovateが`rhysd/actionlint`の正式な`vX.Y.Z`タグを参照し、バージョンと対応するSHAを同じPRで更新します。

```yaml
- name: Download actionlint
  id: get_actionlint
  shell: bash
  run: |
    curl --fail --silent --show-error --location https://raw.githubusercontent.com/rhysd/actionlint/914e7df21a07ef503a81201c76d2b11c789d3fca/scripts/download-actionlint.bash --output "$RUNNER_TEMP/download-actionlint.bash"
    bash "$RUNNER_TEMP/download-actionlint.bash" 1.7.12 "$RUNNER_TEMP"
- name: actionlint
  shell: bash
  run: ${{ steps.get_actionlint.outputs.executable }} -color
```

バージョンとSHAは各リポジトリの記載から読み取るため、リポジトリごとに異なるリリースを使えます。
上記のSHAとバージョンは記述例であり、プリセットで特定のバージョンへ固定するものではありません。
各リポジトリに`allowedVersions`などの制約がある場合は、その制約も適用されます。

取得URLと直後の`bash`コマンドをまとめて検出するため、2つのコマンドの間には別の行を挟まず、スクリプトの保存先・実行パスは例と同じ形式にしてください。
別の変数・パス・引数の配置を使う取得形式は対象外です。ワークフローのファイル名は任意です。
利用側に同等の`customManagers`がある場合は、重複検出を避けるためプリセットの参照へ置き換えます。

更新PRでは公式リリースの内容とactionlintのCI結果を確認してください。
導入方法は[actionlint公式のGitHub Actions向け手順](https://github.com/rhysd/actionlint/blob/main/docs/usage.md#use-actionlint-on-github-actions)、共有方法は[Renovate公式のプリセット仕様](https://docs.renovatebot.com/config-presets/)を参照してください。
