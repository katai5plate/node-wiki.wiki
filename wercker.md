- wercker.yml 和訳
```yml
# これは、デフォルトのnodejsコンテナを参照します。
# Dockerハブ：https://registry.hub.docker.com/_/node/
# Nodesourceのコンテナが必要な場合は、ノードソース/ノードを参照します
# デベロッパーセンターのコンテナについてもっと読む
# http://devcenter.wercker.com/docs/containers/index.html
box: node
# ビルドパイプラインです。 パイプラインはwerckerの核心です
# デベロッパーセンターのパイプラインについてもっと読む
# http://devcenter.wercker.com/docs/pipelines/index.html

# データベースなどのサービスも使用できます。 私たちの開発センターでもっと読む：
# http://devcenter.wercker.com/docs/services/index.html
# services:
    # - postgres
    # http://devcenter.wercker.com/docs/services/postgresql.html

    # - mongo
    # http://devcenter.wercker.com/docs/services/mongodb.html
build:
  # ビルド時に実行されるステップ
  # ステップはあなたのパイプラインでアクションを構成します
  # デベロッパーセンターの手順についてもっと読む：
  # http://devcenter.wercker.com/docs/steps/index.html
  steps:
    # `npm install`コマンドを実行するステップ
    - npm-install
    # `npm test`コマンドを実行するステップ
    - npm-test

    # カスタムスクリプトステップ、名前値がUIで使用されます
    # コード値には実行されるコマンドが含まれています
    - script:
        name: echo nodejs information
        code: |
          echo "node version $(node -v) running"
          echo "npm version $(npm -v) running"
```