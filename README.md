# Repo Search Clone

ゆめみのFlutterエンジニアコードチェック課題を、AIの使い方を変えて開発・比較するための開始地点です。`baseline-v1` はAndroid・iOS向けのカウンターアプリと、その動作を確かめるWidgetテストを含みます。

## 開発するもの

キーワードでGitHubの公開リポジトリを検索できるFlutterアプリを作ります。GitHub REST APIの `search/repositories` を自分で呼び出し、一覧をタップするとリポジトリ名、オーナーアイコン、プロジェクト言語、Star数、Watcher数、Fork数、Issue数を表示します。UIはMaterial Designに準拠し、この比較では状態管理にRiverpodを使います。詳細と評価項目は[公式課題](https://github.com/yumemi-inc/flutter-engineer-codecheck)を参照してください。

## 開始手順

開発環境の基準はFlutter 3.50.1 stable / Dart 3.14.0です。テンプレートの生成元はFlutter 3.50.0です。Androidで実行する場合はAndroid SDK、Java 17、エミュレーターまたは実機を用意します。

各試行はこのリポジトリのルートで共通タグからブランチを作ります。ブランチ名は試行ごとに変更してください。

```bash
git switch -c trial/batch baseline-v1
flutter --version
flutter pub get --enforce-lockfile
flutter analyze --no-pub
flutter test --no-pub
```

Android端末を起動・接続した後、`flutter devices` でIDを確認し、`flutter run -d <端末ID>` で起動します。開始時点の確認操作は「＋を1回押すと表示が0から1になる」です。

## 比較の進め方

各試行は新しい会話で開始し、公式課題とその試行の依頼文を使います。以前の完成版や別の試行のコード・PRは参照せず、ライブラリの選定や設計は各試行で判断します。初回の完成時点をコミットとして残し、その後のレビュー修正・追加要件と区別します。
