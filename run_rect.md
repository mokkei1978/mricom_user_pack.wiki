気象研究所でメンテナンスされている、テスト用矩形海モデルの動かし方。

### 準備

* 気象研究所にMRI.COM貸与申請を出す
* GitHubの「rectangleパッケージ」MRICOM-rect にアクセスできることを確認する (URLは気象研に聞く)
* 実行するマシンで git を使えると良い
* fortranのコンパイル・コマンドを確認しておく
* [GitHub にSSHで接続できる](https://github.com/kugi-ocean/public/wiki/GitHub)ようにしておくと便利（必須ではない）

### コード取得から実行まで

```bash
> git clone git@github.com:mri-ocean/MRICOM-rect.git
```
wget でzipパッケージとして取得することもできる。取得したら、README.md の「初期設定」と「実験の実行」を（分かりにくいけれども）頑張る。