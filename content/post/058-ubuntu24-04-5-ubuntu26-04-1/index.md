---
title: メインPCで使用しているUbuntuDesktop24.04.5を26.04.1にアップグレードする
date: 2026-11-28
slug: ubuntu24-04-5-ubuntu26-04-1
categories:
    - Ubuntu
---

## アップグレード前
![](057-01.png)
![](057-02.png)

## アップグレード手順
パッケージ等を最新の状態にする
```
sudo apt update
sudo apt upgrade
```

アップグレードする
```
sudo do-release-upgrade
```
- 色々聞かれるので入力する

## アップグレード後
![](057-03.png)
![](057-04.png)

使わないアプリケーションの削除
```
sudo snap remove --purge thunderbird
```

気の所為かもしれないが、UI動作がなめらかな感じがする

新しいリソースモニターが24.04.05のときより色々見えるから便利かもしれない
![](057-05.png)
