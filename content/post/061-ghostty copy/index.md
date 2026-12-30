---
title: AIのモデルをHuggingfaceからダウンロードするためのDockarImageを作成して実際にダウンロードしてみた
date: 2026-12-30
slug: llm
categories:
    - LLM
    - AI
---

## dockerimage作成
huggihgface CLIを直接インストールしなくてもモデルデータをダウンロードしたいと思い、Geminiに相談してDockerImageを作る方法を教えてもらった

- Dockerfile
  - https://docs.astral.sh/uv/guides/integration/docker/#available-images
```
FROM ghcr.io/astral-sh/uv:python3.15-trixie-slim

ENV HF_HOME=/root/.cache/huggingface \
    PATH="/root/.local/bin:$PATH"

RUN uv tool install --no-cache huggingface_hub

WORKDIR /workspace

ENTRYPOINT ["hf"]
CMD ["--help"]
```

- compose.yaml
```
services:
  hf:
    build:
      context: .
      dockerfile: Dockerfile
    environment:
      - HF_TOKEN=${HF_TOKEN:-}
      - HF_HOME=/root/.cache/huggingface
    volumes:
      - ./hf_cache:/root/.cache/huggingface
      - ./workspace:/workspace
```

バージョンを確認してみる
```
sudo docker compose run --rm hf version
```

## docklerimageを更新する
内容を修正したりした場合はイメージをビルドし直す
```
sudo docker compose build --no-cache
```

## モデルのダウンロード
ダウンロードする前にどれくらいの容量か確認しておくと、ダウンロード中に容量不足になる等のトラブルを防げる

- 容量の確認をする
```
sudo docker compose run --rm hf download unsloth/gemma-4-26B-A4B-it-NVFP4 --dry-run
```
```
mao@mao (x86_64) : /home/mao/Public/nas-hdd/huggingface_docker 
> sudo docker compose run --rm hf download unsloth/gemma-4-26B-A4B-it-NVFP4 --dry-run
[+] run 1/1
 ✔ Container huggingface_docker-hf-run-30537575d629 Created                                      0.0s
Downloading bytes:                                                              |  0.00B            Warning: You are sending unauthenticated requests to the HF Hub. Please set a HF_TOKEN to enable higher rate limits and faster downloads.                                          | 0/10 [00:00<?, ?it/s]
[dry-run] Fetching 10 files: 100%|██████████████████████████████████| 10/10 [00:00<00:00, 26.47it/s]
Download complete:                                                              |  0.00B            [dry-run] Will download 10 files (out of 10) totalling 16.9G.           |  0.00B /  0.00B            
FILE                   SIZE 
---------------------- -----
.gitattributes         1.6K 
README.md              28.3K
chat_template.jinja    18.9K
config.json            22.6K
generation_config.json 204.0
model.safetensors      16.9G
processor_config.json  1.7K 
recipe.yaml            723.0
tokenizer.json         32.2M
tokenizer_config.json  2.7K 
Download complete:                                                              |  0.00B            
Reconstruction complete: |                                             |  0.00B /  0.00B            
mao@mao (x86_64) : /home/mao/Public/nas-hdd/huggingface_docker 
> 
```

- 実際にダウンロードしてみる
```
sudo docker compose run --rm hf download unsloth/gemma-4-26B-A4B-it-NVFP4 --local-dir /workspace/unsloth-gemma-4-26B-A4B-it-NVFP4
```
```
mao@mao (x86_64) : /home/mao/Public/nas-hdd/huggingface_docker 
> sudo docker compose run --rm hf download unsloth/gemma-4-26B-A4B-it-NVFP4 --local-dir /workspace/unsloth-gemma-4-26B-A4B-it-NVFP4
[+] run 1/1
 ✔ Container huggingface_docker-hf-run-7dfd534c06ec Created                                      0.0s
Downloading bytes: █████████████████████████████████████████████████████████████| 28.3kB            Warning: You are sending unauthenticated requests to the HF Hub. Please set a HF_TOKEN to enable higher rate limits and faster downloads.                                  | 1/10 [00:00<00:01,  4.74it/s]
Fetching 10 files: 100%|████████████████████████████████████████████| 10/10 [04:26<00:00, 26.69s/it]
Download complete: █████████████████████████████████████████████████████████████| 16.5GB, 56.4MB/s  ✓ Downloadedion complete: 100%|█████████████████████████████████████████| 16.9GB / 16.9GB,  435MB/s  
  path: /workspace/model
Download complete: █████████████████████████████████████████████████████████████| 16.5GB, 56.4MB/s  
Reconstruction complete: 100%|█████████████████████████████████████████| 16.9GB / 16.9GB,  435MB/s  
mao@mao (x86_64) : /home/mao/Public/nas-hdd/huggingface_docker 
> 
```
![](061-01.png)

- ダウンロードできたか確認
```
sudo docker compose run --rm hf cache ls
```
エラーになってしまう
```
No results found.
Warning: Found 1 cache inconsistencies. Re-run with `--show-warnings` to display them.
```

再度確認してみる
```
sudo docker compose run --rm hf cache ls --show-warnings
```
```
No results found.
Warning: Snapshots dir doesn't exist in cached repo: /root/.cache/huggingface/hub/models--unsloth--gemma-4-26B-A4B-it-NVFP4/snapshots. Repo ignored.
```

- 一度フォルダを削除する
```
sudo rm -rf ./workspace/unsloth-gemma-4-26B-A4B-it-NVFP4
```
もう一度ダウンロードしたが、同じエラーが表示される

cacheフォルダではないところに保存する設定をしたので参照できなくてエラーになっていた\
※AIに作成してもらったコードの中身を自分でよく読めば気付けた、AIの使い方として良くない使い方をしてしまった

- "--dry-run"コマンドで確認する
- すべてダウンロード済みの場合は"0B"と表示される
```
sudo docker compose run --rm hf download unsloth/gemma-4-26B-A4B-it-NVFP4 --dry-run
```
```
mao@mao (x86_64) : /home/mao/Public/nas-hdd/huggingface_docker 
> sudo docker compose run --rm hf download unsloth/gemma-4-26B-A4B-it-NVFP4 --dry-run        
[+] run 1/1
 ✔ Container huggingface_docker-hf-run-3206418c18ca Created                                      0.0s
Downloading bytes:                                                              |  0.00B            Warning: You are sending unauthenticated requests to the HF Hub. Please set a HF_TOKEN to enable higher rate limits and faster downloads.                                          | 0/10 [00:00<?, ?it/s]
[dry-run] Fetching 10 files: 100%|██████████████████████████████████| 10/10 [00:00<00:00, 26.27it/s]
Download complete:                                                              |  0.00B            [dry-run] Will download 10 files (out of 10) totalling 16.9G.           |  0.00B /  0.00B            
FILE                   SIZE 
---------------------- -----
.gitattributes         1.6K 
README.md              28.3K
chat_template.jinja    18.9K
config.json            22.6K
generation_config.json 204.0
model.safetensors      16.9G
processor_config.json  1.7K 
recipe.yaml            723.0
tokenizer.json         32.2M
tokenizer_config.json  2.7K 
Download complete:                                                              |  0.00B            
Reconstruction complete: |                                             |  0.00B /  0.00B            
mao@mao (x86_64) : /home/mao/Public/nas-hdd/huggingface_docker 
> 
```

- 容量を確認したらちゃんとあった
```
mao@mao (x86_64) : /home/mao/Public/nas-hdd/huggingface_docker 
> sudo ls -lh ./workspace/unsloth-gemma-4-26B-A4B-it-NVFP4           
total 16G
-rw-r--r-- 1 root root  28K Dec  9 23:25 README.md
-rw-r--r-- 1 root root  19K Dec  9 23:25 chat_template.jinja
-rw-r--r-- 1 root root  23K Dec  9 23:25 config.json
-rw-r--r-- 1 root root  204 Dec  9 23:25 generation_config.json
-rw-r--r-- 1 root root  16G Dec  9 23:27 model.safetensors
-rw-r--r-- 1 root root 1.7K Dec  9 23:25 processor_config.json
-rw-r--r-- 1 root root  723 Dec  9 23:25 recipe.yaml
-rw-r--r-- 1 root root  31M Dec  9 23:25 tokenizer.json
-rw-r--r-- 1 root root 2.7K Dec  9 23:25 tokenizer_config.json
mao@mao (x86_64) : /home/mao/Public/nas-hdd/huggingface_docker 
> 
```

## 他のモデルもダウンロードする
ダウンロードするモデル
- https://huggingface.co/nvidia/GLM-5.3-Flash-NVFP4

下記のコマンドで必要な容量を確認してから実際のダウンロードをする
```
sudo docker compose run --rm hf download nvidia/GLM-5.3-Flash-NVFP4 --dry-run
```
```
mao@mao (x86_64) : /home/mao/Public/nas-hdd/huggingface_docker 
> sudo docker compose run --rm hf download nvidia/GLM-5.3-Flash-NVFP4 --dry-run
[sudo: authenticate] Password:    
[+] run 1/1
 ✔ Container huggingface_docker-hf-run-b8a06d7339a1 Created                                      0.0s
Hint: A new version of huggingface_hub (2.7.0) is available! You are using version 2.6.0.
Hint: The `hf-cli` skill is not installed. Run `hf skills add -g` to teach your AI agents how to use the `hf` CLI.
Downloading bytes:                                                              |  0.00B            Warning: You are sending unauthenticated requests to the HF Hub. Please set a HF_TOKEN to enable higher rate limits and faster downloads.                                          | 0/44 [00:00<?, ?it/s]
[dry-run] Fetching 44 files: 100%|██████████████████████████████████| 44/44 [00:01<00:00, 39.17it/s]
Download complete:                                                              |  0.00B            [dry-run] Will download 44 files (out of 44) totalling 204.5G.          |  0.00B /  0.00B            
FILE                             SIZE  
-------------------------------- ------
.gitattributes                   1.6K  
.quant_summary.txt               616.6K
README.md                        10.2K 
chat_template.jinja              10.6K 
config.json                      16.8K 
generation_config.json           215.0 
hf_quant_config.json             8.1K  
model-00001-of-00033.safetensors 8.9G  
model-00002-of-00033.safetensors 8.9G  
model-00003-of-00033.safetensors 8.9G  
model-00004-of-00033.safetensors 6.0G  
model-00005-of-00033.safetensors 6.0G  
model-00006-of-00033.safetensors 5.9G  
model-00007-of-00033.safetensors 5.9G  
model-00008-of-00033.safetensors 5.9G  
model-00009-of-00033.safetensors 5.9G  
model-00010-of-00033.safetensors 5.9G  
model-00011-of-00033.safetensors 5.9G  
model-00012-of-00033.safetensors 5.9G  
model-00013-of-00033.safetensors 5.9G  
model-00014-of-00033.safetensors 5.9G  
model-00015-of-00033.safetensors 5.9G  
model-00016-of-00033.safetensors 5.9G  
model-00017-of-00033.safetensors 5.9G  
model-00018-of-00033.safetensors 5.9G  
model-00019-of-00033.safetensors 5.9G  
model-00020-of-00033.safetensors 5.9G  
model-00021-of-00033.safetensors 5.9G  
model-00022-of-00033.safetensors 5.9G  
model-00023-of-00033.safetensors 5.9G  
model-00024-of-00033.safetensors 5.9G  
model-00025-of-00033.safetensors 5.9G  
model-00026-of-00033.safetensors 5.9G  
model-00027-of-00033.safetensors 5.9G  
model-00028-of-00033.safetensors 5.9G  
model-00029-of-00033.safetensors 5.9G  
model-00030-of-00033.safetensors 5.9G  
model-00031-of-00033.safetensors 5.9G  
model-00032-of-00033.safetensors 5.9G  
model-00033-of-00033.safetensors 5.9G  
model.safetensors.index.json     16.3M 
processor_config.json            909.0 
tokenizer.json                   20.2M 
tokenizer_config.json            761.0 
Download complete:                                                              |  0.00B            
Reconstruction complete: |                                             |  0.00B /  0.00B            
mao@mao (x86_64) : /home/mao/Public/nas-hdd/huggingface_docker 
> 
```

下記コマンドで実際にダウンロードする
```
sudo docker compose run --rm hf download nvidia/GLM-5.3-Flash-NVFP4 --local-dir /workspace/nvidia-GLM-5.3-Flash-NVFP4
```
```
mao@mao (x86_64) : /home/mao/Public/nas-hdd/huggingface_docker 
> sudo docker compose run --rm hf download nvidia/GLM-5.3-Flash-NVFP4 --local-dir /workspace/nvidia-GLM-5.3-Flash-NVFP4
[+] run 1/1
 ✔ Container huggingface_docker-hf-run-be9d8d9f6c97 Created                                      0.0s
Downloading bytes:                                                              |  0.00B            Warning: You are sending unauthenticated requests to the HF Hub. Please set a HF_TOKEN to enable higher rate limits and faster downloads.                                          | 0/44 [00:00<?, ?it/s]
Fetching 44 files: 100%|████████████████████████████████████████████| 44/44 [30:33<00:00, 41.68s/it]
Download complete: █████████████████████████████████████████████████████████████|  198GB, 10.2MB/s  ✓ Downloadedion complete: 100%|█████████████████████████████████████████|  204GB /  204GB,  124MB/s  
  path: /workspace/nvidia-GLM-5.3-Flash-NVFP4
Download complete: █████████████████████████████████████████████████████████████|  198GB, 10.2MB/s  
Reconstruction complete: 100%|█████████████████████████████████████████|  204GB /  204GB,  124MB/s  
mao@mao (x86_64) : /home/mao/Public/nas-hdd/huggingface_docker 
> 
```

## コピーと削除
モデルデータが大きいので、別のストレージにコピーする
```
sudo rsync -ah --info=progress2 --partial ./workspace/unsloth-gemma-4-26B-A4B-it-NVFP4 /run/media/mao/wd-8tb/huggingface_docker/workspace
```

必要のないフォルダは削除する
```
sudo rm -rf ./workspace/unsloth-gemma-4-26B-A4B-it-NVFP4
```

## docker image save
今回のダウンロードに使用したDockerImgaeをエクスポートする場合の手順
```
sudo docker save -o huggingface_docker-hf.tar huggingface_docker-hf:latest
```
```
sudo mv huggingface_docker-hf.tar /run/media/mao/wd-8tb/huggingface_docker
```
```
sudo docker load -i huggingface_docker-hf.tar
```
