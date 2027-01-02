---
title: 記事を更新日時順にする
date: 2027-01-02
lastmod: 
slug: hugo-date-to-lastmod
categories:
    - Hugo
---

## 記事を作成日時順ではなく更新日時順で表示されるようにする
2種類のファイルを編集する

"lastmod:"の新しい順に表示される、記載がなければ作成日時順で表示される

- ./layouts/index.html
```
    {{ $pag := .Paginate ($filtered) }}
```
```
    <!-- 更新日時順へ変更 -->
    {{/*
    {{ $pag := .Paginate ($filtered) }}
    */}}
    <!-- 更新日時順へ変更 -->
    {{ $pag := .Paginate ($filtered.ByLastmod.Reverse) }}
```

- ./layouts/partials/data/title.html
```
    {{ $pag := .Paginate ($filtered) }}
```
```
    <!-- 更新日時順へ変更 -->
    {{/*
    {{ $pag := .Paginate ($filtered) }}
    */}}
    <!-- 更新日時順へ変更 -->
    {{ $pag := .Paginate ($filtered.ByLastmod.Reverse) }}
```
