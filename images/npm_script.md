# NPM SCRIPT 設定

*package.json*には次の script を設定しています。

<dl>
  <dt>test</dt>
  <dd>Jestによる全テストを実行します。</dd>
  <dt>test:coverage</dt>
  <dd>Jestによる全テストを実行します。カバレッジの計測も行います</dd>
  <dt>sls:webpack</dt>
  <dd>Serverless Webpackプラグインによるトランスパイルを実行します。出力先.webpack ディレクトリ</dd>
  <dt>sls:package</dt>
  <dd>Serverless フレームワークによりデプロイパッケージを生成します。出力先は .serverless ディレクトリ</dd>
  <dt>sls:deploy</dt>
  <dd>develop環境にデプロイします。本番環境にデプロイする場合には  --stage=production をつけてください</dd>
  <dt>sls:dynamodb:start</dt>
  <dd>DynamoDB Localを起動します</dd>
  <dt>sls:dynamodb:install</dt>
  <dd>DynamoDB Localをインストールします。</dd>
  <dt>sls:dynamodb:remove</dt>
  <dd>DynamoDB Localをアンインストールします。</dd>
  <dt>ask:get-skill</dt>
  <dd>スキルマニフェストをダウンロードする。格納先は voice-model/skill.json</dd>
  <dt>ask:get-momdel</dt>
  <dd>スキルの対話モデルをダウンロードする。格納先は voice-model/model_ja-JP.json</dd>
  <dt>ask:update-momdel</dt>
  <dd>スキルの対話モデルmodel_ja-JP.jsonをアップロードします。上書きするので注意。</dd>
</dl>
