# 事前準備

実行に必要なファイルは以下。

- word2vec（100次元）モデル
- scriptでひみつ道具を取得
  - Google スプレッドシートのURLを記入
- notebookで学習モデルの作成
  - `item_corpus.tsv`と`item_model.h5`の配置

以上を準備する必要がある。

## Word2Vec（100次元）モデルの設置

- ここでは作成手順は省略する。

### サーバ側

- `notebook/model`配下に設置する。

### 学習環境側

- `flask/model`配下に設置する。

## script

### スクレイピングの実行

- テレビ朝日のページより、ひみつ道具一覧を取得する。

```
$ python3 script/master/tools_scrape.py
```

### Google スプレッドシートにアップロード

- スクレイピングを実行し、得たデータを手動でGoogle スプレッドシートのウェブサイト上からアップロードする。

### データを作成する

- 取得した各ひみつ道具に対して、「悩み・要望」「道具による解決」「一言」のコメントを手動で記述する。

### Google App Script を記述する

- Google スプレッドシートで編集したファイルを取得するためのプログラムを作成する。（サーバ側）

```
function doGet() {
  var ss = SpreadsheetApp.getActiveSpreadsheet();
  var sheet = ss.getSheetByName('ひみつ道具');
  var lastRow = sheet.getLastRow();
  var range = sheet.getRange(2, 1, lastRow, 6);

  return ContentService.createTextOutput(JSON.stringify(range.getValues()));
}
```

### Google スプレッドシートのURLを指定

- `script/master/config.yml`を作成する
- Google スプレッドシートのスクリプトのURLを記述する。

```
url:
  spread_sheet: 'https://script.google.com/macros/s/［hogefuga］/exec'
```

### 学習用データの作成

- Google スプレッドシートで編集したファイルを取得して（クライアント側）、学習用にファイルを加工する。

```
$ python3 script/master/get_tools.py
```

## notebook

- 上からすべて実行することで、学習のモデルを作成する
- notebookをすべて実行すると、
  `item_corpus.tsv`と`item_model.h5`が作成される。

## データの配置

- `item_corpus.tsv`は`flask/data/v1/item_corpus.tsv`に配置
- `item_model.h5`と`word2vec`のモデルは`flask/model`に配置

