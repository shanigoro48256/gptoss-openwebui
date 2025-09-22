# gptoss-openwebui

## 概要

このリポジトリは **Ollama + OpenWebUI** を用いて、ブラウザ上のチャットUIから **gpt-oss** モデルを実行するサンプルコードです。
大規模言語モデルをローカル環境で動かし、Webインターフェース経由で手軽に利用できます。

---

## セットアップ

### リポジトリのクローン

```bash
git clone https://github.com/shanigoro48256/gptoss-openwebui.git
cd gptoss-openwebui
```

---

### コンテナ起動

```bash
docker compose up -d
```
#### docker-compose.yml

使用する `docker-compose.yml` は以下の通りです。

```yaml
version: "3.9"

services:
  ollama:
    image: ollama/ollama:latest
    container_name: ollama
    restart: unless-stopped
    ports:
      - "11434:11434"
    environment:
      - TZ=Asia/Tokyo
    gpus: all 
    volumes:
      - ollama:/root/.ollama

  open-webui:
    image: ghcr.io/open-webui/open-webui:main
    container_name: open-webui
    restart: unless-stopped
    depends_on:
      - ollama
    ports:
      - "3000:8080"
    environment:
      - TZ=Asia/Tokyo
      - OLLAMA_BASE_URL=http://ollama:11434
    volumes:
      - openwebui:/app/backend/data

volumes:
  ollama:
  openwebui:
```

---

### モデルのダウンロード

Ollama コンテナ内で `gpt-oss` モデルを取得します。

```bash
docker exec -it ollama ollama pull gpt-oss:120b
docker exec -it ollama ollama pull gpt-oss:20b
```

---

### WebUIへアクセス

ブラウザで以下にアクセスするとチャットUIが利用できます。
http://localhost:3000

---

### ハードウェア要件

* **GPU:** NVIDIA A100 80GB推奨
* **gpt-oss:120b** VRAM 63GB
* **gpt-oss:20b** VRAM 14GB

---

### License

This project is licensed under the **MIT License**.
Copyright (c) 2025 shanigoro48256

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the “Software”), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

> The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.
>
> THE SOFTWARE IS PROVIDED “AS IS”, WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.
> IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

### サードパーティ製コンポーネントについて

本プロジェクトで使用する外部ライブラリ、モデル、フレームワーク等については、それぞれの元のライセンスに従ってご利用ください。
各コンポーネントのライセンス情報は、該当する公式のドキュメントをご参照ください。

---


