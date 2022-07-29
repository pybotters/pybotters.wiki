# Contributing

pybotters はオープンソースソフトウェアですので、どなたでも開発に参加できます。
当プロジェクトに参加する方法や選定しているツールなどの環境構築方法、リポジトリの運用方針を記載します。

<!-- ## Table of Content

- [Python](#python)
- [Poetry](#poetry)
- [Formatter, Linter](#formatter-linter)
- [Testing](#testing)
- [Branch Strategy](#branch-strategy)
- [Pull Request](#pull-request) -->

## TL;DR

<!-- **環境構築 (レガシー)**

1. Python 3.7 をインストールする
1. Poetry と依存関係をインストールする
1. 必要な場合、エディターに追加の設定をする

**環境構築 (VS Code - Dev Container)**

1. VS Code と Docker をインストールする
1. "Reopen in Container" で開発コンテナを起動する

VS Code の Dev Container 機能を利用することで、必要なソフトウェアから面倒な設定まで全て自動で構築されます✨ -->

**ワークフロー**

0. マシンをセットアップする (Python 3.7, Poetry, dependencies ...)
1. メンテナと先に議論が必要な場合、Issue を作成する
1. リポジトリを Fork して Clone する、または既にある場合 origin main を pull する
1. main ブランチを元に、変更する内容を表す名称のブランチを作成する
1. 素晴らしいアイディアをソースコードに反映する 💎💎
1. pytest, black, flake8 を実行して正しいコードかチェックする
1. Pull Request を作成して、変更内容を記載する
1. レビューを受け、必要なら修正を行う
1. あなたのソースコードがマージされます 🚀🚀

## Dev Container

pybotters は VS Code の [Dev Container](https://code.visualstudio.com/docs/remote/containers) を定義しています。
VS Code と Docker を利用している場合は、Dev Container の機能を用いることで以下の必要なソフトウェアや設定を自動で構築することが出来ます。

- Python 3.7
- Poetry
- 依存関係
- Formatter と Linster の設定

Dev Contaier を使用しない場合は、各項を参考にして必要なソフトウェアなどをインストールしてください。

## Python

pybotters は Python 3.7 以上を対象としています。
可能な限り最新の Python 3.7 でコーディングを行ってください。

**参考 Python 3.7 のインストール～仮想環境の作成方法**

```sh
# 1. Install build dependencies.
# See pyenv Wiki
# https://github.com/pyenv/pyenv/wiki#suggested-build-environment

# 2. Get latest Python 3.7 source, extract it.
wget https://www.python.org/ftp/python/3.7.13/Python-3.7.13.tgz
# See here for the latest Python 3.7.
# https://www.python.org/downloads/source/
tar -xf Python-3.7.13.tgz

# 3. Build, Install.
cd Python-3.7.13
./configure --prefix=${HOME}/.local && make && make altinstall

# 4. Create virtual environment, activate it.
~/.local/bin/python3.7 -m venv ~/.venv/pybotters
. ~/.venv/pybotters/bin/activate
```

## Poetry

[Poetry](https://python-poetry.org) は Python の依存関係管理とパッケージングを支援するツールです。
仮想環境に開発ライブラリをインストールする為に使用します。

**参考 Poetry のインストール～依存関係インストール**

```sh
# 1. Install Poetry
# See https://python-poetry.org/docs/#installation

# 2. Install dependencies.
# Activate venv.
. ~/.venv/pybotters/bin/activate
# Clone pybotters
git clone https://github.com/MtkN1/pybotters
cd pybotters
# Install.
poetry install
```

## Formatter, Linter

当プロジェクトではフォーマッターは [black](https://black.readthedocs.io/en/stable/), リンターは [flake8](https://flake8.pycqa.org/en/latest/) を採用しています。
(これらは Poetry によってインストールされます。)

コードをコミットする際にはこれらを適用してください。

**参考 black の適用方法**

```sh
# 手動で適用する場合
balck .

# VS Codeで自動適用を利用する場合
# .vscode/settings.json を編集
# {
#     "python.formatting.provider": "black",
#     "editor.formatOnSave": true
# }
```

**参考 flake8 の適用方法**

```sh
# 手動でチェックする場合(確認後、コードを修正してください)
flake8 .

# VS Codeで自動チェックする場合
# .vscode/settings.json を編集
# {
#     "python.linting.flake8Enabled": true,
#     "python.linting.enabled": true,
#     "python.linting.pylintEnabled": false
# }
```

## Testing

当プロジェクトではテストに [pytest](https://docs.pytest.org) を採用しています。
(ライブラリは Poetry によってインストールされます。)

実装したロジックに対するテストコードを作成してください。
また、テストは GitHub Actions によってリモートリポジトリコミット時に自動実行されます。

**テストの基準**

- 現状、DataStore に関するテストコードは省いています。(※開発速度優先の為。正式版リリースまでには対応する予定)
- それ以外の部分についてはテストを追加してください。
- 外部との通信部分はモック化してください。

**参考 pytestの実行方法**

```sh
pytest
```

## Branch Strategy

GitHub Flow ([日本語訳](https://gist.github.com/Gab-km/3705015)) に従います。

main ブランチが最新の開発ブランチです。
Fork 及び Clone したリポジトリの main からトピックブランチを作成して、main を対象に Pull Request を送信してください。

## Issue

メンテナと先に議論する必要がある場合は、Issue を作成してください。

小規模な変更の場合は恐らく不要でしょう。
大規模な変更の場合は Issue で要件を確認する方が賢明です。
またはメンテナは小規模な変更でもバックログとして Issue を作成することがあるので、そのように利用しても構いません。

あなたが Pull Request を行わない場合でも、Issue でバグ報告・伺い・提案として Issue を利用することもできます。

## Pull Request

Branch Strategy に記したように、main を対象に Pull Request を送信してください。

タイトル及び内容は、日本語または英語で記載してください。 (著者の規定言語は日本語の為、英語は DeepL によって翻訳されます)

各種 DataStore の変更の場合は、実環境でのテストコードを記載してください。 レビュアーはそれを実行して動作確認を行います。
それ以外の変更の場合は pytest による単体テストを追加してください。

Pull Request は *Squash-and-Merge* 戦略でマージされます。
*Squash-and-Merge* 戦略とは Pull Request の変更が複数のコミットあったとしてもマージ時に全て1つに押し潰されます。
- あなたが Git に不慣れな為に不用意なコミットが沢山あっても、コミットのやり直しは要求されません
- あなたが Git を心得ていて沢山の素敵なコミットメッセージを残したとしても、それらはメンテナに上書きされてしまいます

設計思想や細かい変数名のデザインなどは、レビューし修正コードを提案します。
お気軽にプルリクください！

OSS開発にご興味がある方、是非プロジェクトにご参加ください✨🍰✨