  1. bundlerをインストール (Rubyが必要です)

        $ [sudo] gem install bundler
  2. リポジトリをクローンします
    * vim-jp.github.com の push 権限が無い場合
      1. https://github.com/vim-jp/vim-jp.github.com.git を fork
      2. `$ git clone git@github.com:vim-jp.github.com.git`
    * vim-jp.github.com の push 権限がある場合
      1. `$ git clone git@github.com:vim-jp/vim-jp.github.com.git`
  3. 依存関係の解決

        $ cd vim-jp.github.io
        $ bundle install
  4. jekyllをサーバモードで起動します。

        $ bundle exec jekyll serve -w
  5. ソースを修正します。もちろんVimですね？分かります。
  6. ブラウザで<http://localhost:4000/>を開き確認します。 
  7. [online HTML5 validator](http://html5.validator.nu/)を使って検証します。
  8. リポジトリにpushし、更新権限の無い方はpull requestを送信します。