このページでは、`UniVRM`へのコントリビュート方法について記述します。

## UniVRMの開発について

`UniVRM`はOSSとして開発されており、IssueやPull requestの管理はすべてGitHub上で行われています。  
そのため、バグ報告や改善の提案・修正などは以下の方法で行うことができます。これらはいつでも歓迎しています。

### Issues

バグ報告や改善の提案、実装の方針の相談などは、GitHubの[Issues](https://github.com/vrm-c/UniVRM/issues)より行うことができます。

* タイトルを見ただけで話題が分かるようにしてください
* ひとつのIssueの話題はひとつにしてください

[issueの作成はこちらから行えます](https://github.com/vrm-c/UniVRM/issues/new/choose)。

### Pull requests

バグ修正・改善の実装は、GitHubの[Pull requests](https://github.com/vrm-c/UniVRM/pulls)より行うことができます。

基本的にドキュメントやコードの変更は直接Pull requestで送っていただければと思います。  
しかし、新機能の追加や規格の制約の変更、実装の方針の相談があるものなどは、まずIssueの作成をしてください。

また、複数の範囲にわたる問題を解決する場合は、1つのPull requestに対して1つのトピックになるように分割し、なるべく小さな変更のみを含むように努めてください。

詳細は以下の[Pull requestの作成方法](#pull-requestの作成方法)を参考にしてください。

## Pull requestの作成方法

`UniVRM`を変更しGitHubでPull requestを作成する方法を紹介します。以下の2通りがあります。

### GitHub上で編集する

ドキュメントの小さな変更や、コメント中のtypoの修正などは、GitHub上での編集が便利です。  
[他のユーザーのリポジトリ内のファイルを編集する](https://docs.github.com/ja/github/managing-files-in-a-repository/editing-files-in-another-users-repository) を参考にしてください。

### ローカルで編集する

1. `vrm-c/UniVRM`をforkし、手元にcloneする
1. サブモジュールの準備を行う `git submodule update --init --recursive`
1. ブランチを作る `git checkout -b hogehoge`
1. 変更を加える
1. テストを追加して、テストが通ることを確認する（オプション）
1. 変更をコミットする＃
1. forkしたリポジトリにpushする
1. Pull Requestを送る

詳細は以下の[ローカルでの`UniVRM`の開発方法](##ローカルでの`UniVRM`の開発方法)を参考にしてください。

## ローカルでの`UniVRM`の開発方法

`UniVRM`のビルド方法やテスト方法など、ローカルでの`UniVRM`の開発方法を紹介します。

### `UniVRM`のビルド方法

`UniVRM`は単体でUnityプロジェクトとして認識できるため、そのままリポジトリのあるディレクトリをUnityで開くことでビルドすることができます。

ビルドに関する注意点は以下の2点です。

- **submoudleを含んでいるため、`git submodule update --init --recursive`を初回に忘れないようにしてください。**
- **Unityのプロジェクトバージョンは`2018.4.25f1`としています。git commit時にバージョンに関する設定の変更を含まないようにしてください。**

### `UniVRM`のテスト方法

Unity Editorからは、(Unity `2018.4.25f1`では)メニューの``Window -> General -> Test Runner`からテストを実行することができます。

現時点ではPull requestを作成する前に、必ず全てのテストが通っていることを確認するようにお願いいたします。