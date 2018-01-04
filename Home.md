# <Crona環境構築まとめ>

## sshローカルサーバーにログイン
 * cd var/www/vhosts/にパスしてcronaのディレクトーを作成（mkdir corn）

## ssh内にてrubyの導入. 
* rbenvのインストール(バージョン管理をするため)<br>
  >> $sudo brew install ruby-­build
  >> $sudo rbenv install 2.2.3<br>
* railsのインストール<br>
  >> $sudo gem install rails
* gemインストール(デフォルトパッケージ)<br>
  >> $sudo gem install bundle
* rubyのバージョンが2.2.3p173であることを確認<br>
  >> $ruby-v

## apacheの設定
* passengerのインストール
 >> $gem install passenger

* Apacheモジュールのビルドとインストール
 >> $passenger-install-apache2-modulev

* passenger-install-apache2-moduleの最終段階の画面で"Please edit your Apache configuration file, and add these lines:"という指示とともにhttpd.confに追加すべき設定内容が表示されますので、httpd.confを修正

## sshにATOMを同期させる

* Remote Syncのパッケージをインストール

