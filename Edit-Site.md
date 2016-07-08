1\. bundlerをインストール (Rubyが必要です)
```bash
$ [sudo] gem install bundler
```
2\. リポジトリへの更新アクセス権限がある場合
```bash
$ git clone git@github.com:moto-net/moto-net.github.com.git
```
3\. 依存関係の解決
```bash
$ cd moto-net.github.com
$ bundle install
```
4\. jekyllをサーバーモードで起動  
```bash
$ bundle exec jekyll serve -w
```

5\. ソースを修正する  
6\. ブラウザで[http://localhost:4000/](http://localhost:4000/)を開き確認  
7\. コミットし、pushする  