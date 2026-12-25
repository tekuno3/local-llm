# local-llm

ローカルLLM + Open WebUI + SearXNG(& MCP)

## 起動:

`docker compose up -d`

WebUIつきで起動:

`docker compose --profile webui up -d`

## モデルのインストール/確認@Ollama

インストール

`docker exec -it ollama ollama pull <モデル名>`

インストール状態確認

`docker exec -it ollama ollama list`

## 参考

- https://qiita.com/kkawaharanet/items/b80d7cde49364aa94963
- https://qiita.com/shibacorgi/items/219d0514da44e2feee60
