1. jekyllをインストール (Rubyが必要です)
```bash
$ [sudo] gem install jekyll redcarpet
```
2. Pygmentsをインストール (Pythonが必要です)  
Ubuntu、Debainでは
```bash
$ sudo apt-get install python-pygments
```
ほかのOSでは[こちら](https://github.com/mojombo/jekyll/wiki/Install#pygments-installation)を参照
3. リポジトリへの更新アクセス権限がある場合
```bash
$ git clone git@github.com:moto-net/moto-net.github.com.git
```
4. jekyllをサーバモードで起動  
バージョン0.xでは、
```bash
$ jekyll --server --auto
```
バージョン1.xでは、
```bash
$ jekyll serve --watch
```
5. ソースを修正する
6. ブラウザで[http://localhost:4000/](http://localhost:4000/)を開き確認
7. コミットし、pushする