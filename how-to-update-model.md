# モデルの更新手順

- 学習データを更新して、デプロイするまでの手順。

### 1. 学習データの更新

- スプレッドシートを開き、データを更新する。

### 2. 学習マシンにデータをダウンロード

- `python3 script/master/get_tools.py`を実行
- `script/data/selected_item_list.tsv`にデータをダウンロードする。

### 3. jupyter notebookの実行

```
$ cd notebook
$ ./vendor/bundle/bin/jupyter notebook
```

### 4. 学習の実行

- 上からすべて実行することで、学習のモデルを作成する
- notebookをすべて実行すると、
  `item_corpus.tsv`と`item_model.h5`が作成される。

### 5. サーバにファイルを転送

- `item_corpus.tsv`と`item_model.h5`をサーバに転送する

```
$ scp script/data/item_corpus.tsv [サーバ名]:/home/ec2-user
$ scp notebooks/model/item_model.h5 [サーバ名]:/home/ec2-user
```

### 6. Flask配下にデータを設置

```
ssh [サーバ名]
```

```
# cp ~/item_corpus.tsv /var/www/doraemon-tools/flask/data/v1/item_corpus.tsv
# cp ~/item_model.h5 /var/www/doraemon-tools/flask/model/item_model.h5
```

### 7. apacheの再起動

```
# service httpd restart
```