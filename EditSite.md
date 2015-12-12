  1. [jekyll](http://jekyllrb.com/) と [redcarpet](https://github.com/vmg/redcarpet) をインストールします。`gem version >= 1.3.7`が必要です。

        $ gem install jekyll redcarpet
  2. [Pygments](http://pygments.org/) をインストールします。 (詳しくは[こちら](https://github.com/mojombo/jekyll/wiki/Install#pygments-installation)を参照)

        $ pip install Pygments

     または 

        $ easy_install Pygments
  3. リポジトリをクローンします
    * vim-jp.github.com の push 権限が無い場合
      1. https://github.com/vim-jp/vim-jp.github.com.git を fork
      2. `$ git clone git@github.com:vim-jp.github.com.git`
    * vim-jp.github.com の push 権限がある場合
      1. `$ git clone git@github.com:vim-jp/vim-jp.github.com.git`
  4. jekyllをサーバモードで起動します。

        $ jekyll serve --watch

     Bundlerを使う場合は

        $ bundle exec jekyll serve -w

     環境によっては jekyll がパスに通ったところにインストールされません。

        $ ln -s /usr/local/lib/ruby/gems/1.9.1/gems/jekyll-1.1.2/bin/jekyll /usr/local/bin/

     のようにシンボリックリンクを張るか、フルパスで起動します。
  5. ソースを修正します。もちろんVimですね？分かります。
  6. ブラウザで<http://localhost:4000/>を開き確認します。 
  7. [online HTML5 validator](http://html5.validator.nu/)を使って検証します。
  8. リポジトリにpushし、更新権限の無い方はpull requestを送信します。