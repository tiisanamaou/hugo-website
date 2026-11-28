### 環境
- hugo v0.148.2
- Ubuntu 26.04.1 LTS

### フォルダと画像ファイルの命名規則
- フォルダは3桁の連番+記事を英単語等にしたもの
    - 001-blog-name
- 画像ファイルは3桁の連番+2桁の連番
    - 001-01.png

### コマンド
ローカルで確認するとき
```
hugo server
```

ドラフトを含める場合は下記コマンド
```
hugo server -D
```

ビルドするとき
```
hugo
```

ドラフトを含める場合は下記コマンド
```
hugo -D
```

ビルドすると"public"フォルダにビルドされたファイルが生成される\
中身をコピーして"docs"フォルダに入れる
```
cp -rf ./public/* ./docs/.
```

その後pushをする\
Github Pagesで公開される

### サイトURL
- https://tiisanamaou.github.io/hugo-website/
