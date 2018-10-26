Alexa スキル向けのテンプレートですが、実態は Lambda 関数のテンプレートなので Alexa スキル以外の用途にも使えます。

Alexa スキル以外の用途に使う場合には、次のモジュールは不要なので削除して構いません。

- ask-sdk
- ask-cli
- virtual-alexa
- ssml-builder

あとは必要に応じて、*API Gateway*や*CloudWatch*、*AWS SNS*などのイベントを設定してください。