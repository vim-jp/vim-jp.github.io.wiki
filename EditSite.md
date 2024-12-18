1. Dockerをインストール
2. リポジトリをクローンします
    * vim-jp.github.com の push 権限が無い場合
        1. https://github.com/vim-jp/vim-jp.github.io を fork
        2. `$ git clone git@github.com:${your_github_account}/vim-jp.github.io`
    * vim-jp.github.com の push 権限がある場合
        1. `$ git clone git@github.com:vim-jp/vim-jp.github.com.git`
3. jekyllをサーバモードで起動します。

        $ ./_scripts/docker_jekyll_serve -w

    詳しくは [README](https://github.com/vim-jp/vim-jp.github.io/blob/master/README.md#%E3%83%AD%E3%83%BC%E3%82%AB%E3%83%AB%E3%81%A7%E3%83%93%E3%83%AB%E3%83%89%E7%A2%BA%E8%AA%8D%E3%81%99%E3%82%8B%E6%96%B9%E6%B3%95) を参照してください

4. ソースを修正します。もちろんVimですね? 分かります。
5. ブラウザで <http://localhost:4000/> を開き確認します。 
6. [online HTML5 validator](http://html5.validator.nu/)を使って検証します。
7. リポジトリにpushし、更新権限の無い方はpull requestを作成します。