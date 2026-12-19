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

## 使い方

Continue拡張機能がコンフィグとルールを参照できるようにする

```
ln -sf ~/local-llm/continue/config.yaml ~/.continue/config.yaml
ln -sf ~/local-llm/rules ~/.continue/rules
```

## 参考

- https://qiita.com/kkawaharanet/items/b80d7cde49364aa94963
- https://qiita.com/shibacorgi/items/219d0514da44e2feee60
