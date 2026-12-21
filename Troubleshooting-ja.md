# トラブルシューティング

**言語:** [English](https://github.com/studio-eaglestone/free-lift/wiki/Troubleshooting) · [한국어](https://github.com/studio-eaglestone/free-lift/wiki/Troubleshooting-ko) · [Tiếng Việt](https://github.com/studio-eaglestone/free-lift/wiki/Troubleshooting-vi) · 日本語 · [हिन्दी](https://github.com/studio-eaglestone/free-lift/wiki/Troubleshooting-hi) · [தமிழ்](https://github.com/studio-eaglestone/free-lift/wiki/Troubleshooting-ta) · [ไทย](https://github.com/studio-eaglestone/free-lift/wiki/Troubleshooting-th)

## 「アプリが既存のパッケージと競合するためインストールされません」

このエラーは、インストールされている FreeLift アプリとダウンロードした APK の署名キーが異なることを意味します。スマートフォンに古いデバッグビルドがインストールされているときによく起こります。リリース版 APK はすべてのバージョンで同じリリース署名キーを使うため、リリース版どうしの更新は通常どおりインストールできます。

1. インストールされている FreeLift アプリを開き、JSON バックアップを書き出します（**設定 > バックアップ > JSON を書き出す**）。
2. 古い FreeLift アプリをアンインストールします。アンインストールすると端末のローカルデータが削除されるため、先にバックアップを書き出してください。
3. [GitHub Releases](https://github.com/studio-eaglestone/free-lift/releases/latest) から最新の `FreeLift-v<version>.apk` をダウンロードしてインストールします。
4. FreeLift を開きます。ようこそ画面で **スキップして今すぐ始める** をタップします。**設定 > バックアップ > 履歴をインポート** を開き、バックアップファイルを選びます。ワークアウト履歴、カスタムプログラム、言語、重量単位、既定の休憩時間、ウォームアップ表示、ワークアウトフィードバックのスイッチ、回復サイクルと失敗ルール、ワークアウトごとの増量、種目ごとの増量、ワークアウトリマインダー設定が復元されます。ダウンロードした言語パックはバックアップに含まれません。保存された言語パックがインストールされていない場合、アプリはシステム言語に従います。古いバージョンのバックアップには設定が含まれないため、インポートしても現在の設定が維持されます。

デバッグビルドはアプリケーション ID `com.studioeaglestone.freelift.debug`、アプリ名 `FreeLift Debug`、バージョン名の接尾辞 `-debug` を使用します。別のアプリとしてインストールされ、リリース版の更新を妨げません。

## その他のインストール問題

Android がインストールを止める場合や、その他のインストール問題がある場合は、[インストール](https://github.com/studio-eaglestone/free-lift/wiki/Install-ja) または [よくある質問](https://github.com/studio-eaglestone/free-lift/wiki/FAQ-ja) を参照してください。

---

[ホームに戻る](https://github.com/studio-eaglestone/free-lift/wiki/Home-ja)
