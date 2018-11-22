# Fix README.md to correctly build
Commands to correctly build https://github.com/ggreer/the_silver_searcher
```
yum -y groupinstall "Development Tools"
yum -y install pcre-devel xz-devel zlib-devel clang
git clone https://github.com/ggreer/the_silver_searcher.git
cd the_silver_searcher
./build.sh
```

# See to
* [grepやackよりも速いコード検索ツールのagをローカルビルドインストールする - Qiita](https://qiita.com/sifue/items/55d0c5c11a0571af3b8e)
* [ag による検索がヒットしない場合 - だるろぐ](https://web.archive.org/web/20170929112949/http://blog.hirafoo.net:80/2013/03/ag-not-hit.html)
* [ag(The Silver Searcher)でEUC-JP/Shift-JISのファイルも検索できるようにしてみた · THINKING MEGANE](http://blog.monochromegane.com/blog/2013/09/15/the-silver-searcher-detects-japanese-char-set/)
* [monochromegane/the_silver_searcher: A code-searching tool similar to ack, but faster.](https://github.com/monochromegane/the_silver_searcher)
