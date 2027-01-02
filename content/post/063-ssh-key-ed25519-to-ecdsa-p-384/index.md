---
title: SSHキーをEd25519からECDSA P-384へ変更する
date: 2027-01-02
slug: ssh-key-ed25519-to-ecdsa-p-384
categories:
    - Ubuntu
    - SSH
---

## ssh-keyを変える理由
秘密鍵のアルゴリズムはEd25519を使用していたがNISTの発表等を受けて、別のにしてみようと考えた
移行候補としては下記で、耐量子暗号(PQC)へはもう少し色々対応が進んでからの予定

- RSA-4096
- ECDSA P-384
- ECDSA P-521

今回はECDSA P-384を使用する

## ssh-keygen(ECDSA P-384)
下記コマンドで秘密鍵と公開鍵を作成する
```
ssh-keygen -t ecdsa -b 384 -N "" -f ~/.ssh/ssh-key-ecdsa-p-384 -C ""
```
- "-t ecdsa -b 384":暗号方式の指定
- "-N """:パスフレーズを空にする
- "-f ~/.ssh/ssh-key-ecdsa-p-384":ファイル場所とファイル名を指定
- "-C """:コメント

公開鍵を登録する
```
ssh-copy-id -i ~/.ssh/pve-vm100-ecdsa-p-384.pub mao@VM100
```

## サーバー側
新しいキーでSSH接続ができるのが確認できたら、古い公開鍵を削除する
