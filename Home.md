# <Crona環境構築まとめ>

## rubyの導入. 
* rbenvのインストール(バージョン管理をするため)<br>
  >> $sudo brew install ruby-­build
  >> $sudo rbenv install 2.2.3<br>
* railsのインストール<br>
  >> $sudo gem install rails
* gemインストール(デフォルトパッケージ)<br>
  >> $sudo gem install bundle
* rubyのバージョンが2.2.3p173であることを確認<br>
  >> $ruby-v

## テストサーバーにてapacheの設定
* passengerのインストール
 >> $gem install passenger

* Apacheモジュールのビルドとインストール
 >> $passenger-install-apache2-modulev

* returnを押す<br>
>> ![](/Users/takaya1019/Desktop/スクリーンショット 2017-12-25 11.25.26.png)

* passenger-install-apache2-moduleの最終段階の画面で"Please edit your Apache configuration file, and add these lines:"という指示とともにhttpd.confに追加すべき設定内容が表示されますので、httpd.confを修正

