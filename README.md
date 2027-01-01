### 環境
- hugo v0.148.2
- Ubuntu 26.04.1 LTS

### フォルダと画像ファイルの命名規則
- フォルダは3桁の連番+記事を英単語等にしたもの
    - 001-blog-name
- 画像ファイルは3桁の連番+2桁の連番
    - 001-01.png

### 日付と更新について
記事を公開後修正等した場合、更新日時を記載する
- "lastmod: 2027-01-01"
```
---
title: タイトル
date: 2026-12-28
lastmod: 2027-01-01
slug: xxx
categories:
    - xxx
---
```

同じ日に2つの記事を追加した場合、名前順になってしまうので作成した日付と時間を記載する
- "12:00:00"に時間を記載する
```
---
title: タイトル
date: 2026-12-28T12:00:00+09:00
slug: xxx
categories:
    - xxx
---
```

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
