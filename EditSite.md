  1. jekyllをインストールします。`gem version >= 1.3.7`が必要です。

        $ gem install jekyll redcarpet

  2. Pygmentsをインストールします。 (詳しくは[こちら](https://github.com/mojombo/jekyll/wiki/Install#pygments-installation)を参照)

        $ easy_install Pygments 

  3. リポジトリへの更新アクセス権限がない場合は

        $ git clone https://github.com/vim-jp/vim-jp.github.com.git

  4. リポジトリへの更新アクセス権限がある場合は

        $ git clone git@github.com:vim-jp/vim-jp.github.com.git

  5. jekyllをサーバモードで起動します。

        $ jekyll --server --auto

  6. ソースを修正します。もちろんVimですね？分かります。
  7. ブラウザで`http://localhost:4000/`を開き確認します。
  8. [online HTML5 validator](http://html5.validator.nu/)を使って検証します。
  9. コミットし、更新権限の無い方はpull requestを送信します。(writer権限のある方はpush)
