# local-llm

## 起動:

`docker compose up -d`

WebUIつきで起動:

`docker compose --profile webui up -d`

## モデルのインストール/確認

インストール

`docker exec -it ollama ollama pull <モデル名>`

インストール状態確認

`docker exec -it ollama ollama list`

## モデルのメモ

- gemma4:12b-it-qat
  - サイズ小さめなので最初に入れた
- qwen2.5-coder:1.5b-base
  - `Continue`の`autocomplete`担当になってたから入れた
- nomic-embed-text:latest
  - `Continue`の`embed`担当になってたから入れた

## 参考

- https://qiita.com/kkawaharanet/items/b80d7cde49364aa94963
- https://qiita.com/shibacorgi/items/219d0514da44e2feee60
