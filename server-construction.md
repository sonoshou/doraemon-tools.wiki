# サーバ構築手順

## インストール

### 1. python3.6のインストール

- `python3.7`が最新だが、`tensorflow`が対応できていないので、`python3.6`をインストールする。（2018年10月）

### 2. pip3でモジュールのインストール

- `flask`内の`requirements.txt`のモジュールをインストールする。

### 3. httpdのインストール

```
# yum install httpd
# yum install httpd-devel
```

`httpd-devel`は`mod-wsgi`に必要となる。

### 4. mod-wsgiのインストール

```
# pip3 install mod-wsgi
```

エラーが生じる場合、適宜以下をインストール

```
# yum install gcc
# yum install python3-devel
```

### 5. yarnのインストール

```
# curl --silent --location https://dl.yarnpkg.com/rpm/yarn.repo | sudo tee /etc/yum.repos.d/yarn.repo
# curl --silent --location https://rpm.nodesource.com/setup_6.x | bash -
# yum install yarn
```

- [https://yarnpkg.com/ja/docs/install](https://yarnpkg.com/ja/docs/install) を参考に環境に合わせてインストールする。

## ソースコードのダウンロード

- `Document Root`に`doraemon-tools`のリポジトリをダウンロード

```
$ cd /var/www/
# git clone https://github.com/sonoshou/doraemon-tools.git
```

### vue.jsのbuildを実行

```
$ cd /var/www/doraemon-tools/vuejs
# yarn run build
```

## httpd.confの書き換え

`/etc/httpd/conf.d/`配下に以下のconfファイルを追加。


### flask.conf

```html
LoadModule wsgi_module /usr/local/lib64/python3.6/site-packages/mod_wsgi/server/mod_wsgi-py36.cpython-36m-x86_64-linux-gnu.so

<VirtualHost *:8080>
  ServerName [任意の名前]
  DocumentRoot /var/www/flask
  WSGIScriptAlias / /var/www/flask/adapter.wsgi
  <Directory "/var/www/flask/">
    options Indexes FollowSymLinks +ExecCGI
  </Directory>
</VirtualHost>
```

### vuejs.conf

```html
<VirtualHost *:80>
  ServerName [任意の名前]
  DocumentRoot /var/www/vuejs/dist/
  <Directory "/var/www/vuejs/dist/">
    options Indexes FollowSymLinks +ExecCGI
  </Directory>

  ProxyPass /api http://localhost:8080/
</VirtualHost>
```

## apacheの起動

```
# service httpd restart
```