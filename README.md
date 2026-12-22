# local-llm

ローカルLLM + Open WebUI + SearXNG(& MCP) + Continue拡張機能コンフィグ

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

### Continue

拡張機能がコンフィグとルールを参照できるようにする

```
ln -s ~/local-llm/continue-global ~/.continue
ln -s ~/local-llm/.env ~/local-llm/continue-global/.env
```

## 参考

- https://qiita.com/kkawaharanet/items/b80d7cde49364aa94963
- https://qiita.com/shibacorgi/items/219d0514da44e2feee60

## TODO

- [ ] 別リポジトリでここの設定を使う方法の検討
  1. 拡張機能のホスト？ -> WSL(Windows) vs Dev Containers
  2. Dev Containersを使うならLLMのアクセス先を変えないといけない(環境変数)
- [ ] Clineに変更
  - なんとなくでContinueにしたがClineの方がメジャーっぽい
  - よりメジャーなものを選ぶと情報が多くて色々やりやすいと思うので
