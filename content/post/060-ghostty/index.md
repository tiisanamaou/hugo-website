---
title: ターミナルアプリGhosttyを使ってみた
date: 2026-12-28T11:40:00+09:00
slug: ghostty
categories:
    - Ghostty
---

## インストールせずに使用する
下記のページからAppImageをダウンロードする
- https://ghostty.org/
- https://github.com/pkgforge-dev/ghostty-appimage/releases

一度起動すると下記の場所に設定ファイルが作成される
- /home/mao/.config/ghostty/config.ghostty

ターミナルを半透明にする設定
- config.ghostty
```
background-opacity = 0.8
background-blur-radius = 10
```
- background-opacity 透明度
- background-blur-radius 背景ぼかし

![](060-01.png)
