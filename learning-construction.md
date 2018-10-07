# 学習環境構築手順

- クライアントのGPUマシンを想定している。

## 環境の整備

### ソースコードのダウンロード

- `Document Root`に`doraemon-tools`のリポジトリをダウンロード

```
$ cd /var/www/
# git clone https://github.com/sonoshou/doraemon-tools.git
```

### python3環境の構築

```
$ cd notebooks
$ python3 -m venv vendor/bundle
```

### pip3の実行

```
$ cd notebooks
$ ./vendor/bundle/bin/pip3 install -r requirements.txt
```

## jupyter notebookの起動

```
$ cd notebooks
$ ./vendor/bundle/bin/jupyter notebook
```

# 事前準備

実行に必要なファイルは以下。

- word2vec（100次元）モデル
- scriptでひみつ道具を取得
  - Google スプレッドシートのURLを記入
- notebookで学習モデルの作成
  - `item_corpus.tsv`と`item_model.h5`の配置

以上を準備する必要がある。

## Word2Vec（100次元）モデルの設置

### サーバ側

- `notebook/model`配下に設置する。

### 学習環境側

- `flask/model`配下に設置する。