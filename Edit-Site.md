1. jekyllをインストール (Rubyが必要です)
```bash
$ [sudo] gem install jekyll redcarpet
```
2. Pygmentsをインストール (Pythonが必要です)  
Ubuntu、Debainでは
```bash
$ sudo apt-get install python-pygments
```
ほかのOSでは[Install · mojombo/jekyll Wiki](https://github.com/mojombo/jekyll/wiki/Install)を参考にしてください
3. リポジトリへの更新アクセス権限がある場合
```bash
$ git clone git@github.com:moto-net/moto-net.github.com.git
```
4. jekyllをサーバモードで起動
```bash
$ jekyll --server --auto
```
5. ソースを修正する
6. ブラウザで[http://localhost:4000/](http://localhost:4000/)を開き確認
7. コミットし、pushする