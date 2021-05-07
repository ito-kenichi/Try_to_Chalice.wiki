Chalice & React & Cloud9参考情報

https://qiita.com/hiro-tech1192/items/6cff6aa94c52770c89f5

* Cloud9の設定は全てdefaultで環境構築
* IAMロールをXXXXで作成
* 作成したロールをEC2へ設定
* AMTCを無効化
* リージョンを設定
```
vi ~/.aws/config

以下を記載

----------
[default]
region = ap-northeast-1
----------
```

Cloud9のターミナルからChaliceの環境構築
```
sudo pip install chalice
chalice new-project helloworld
```

app.pyに以下を設定

```
from chalice import Chalice

app = Chalice(app_name='helloworld')
app.debug = True

@app.route('/', methods=['POST'], cors=True)
def index():
    return {'hello': 'world'}
```

以下コマンドでLambdaにデプロイ
```
cd helloworld/
chalice deploy
```

chaliceの後始末
```
chalice delete
```

Reactの環境構築（cloud9のコマンドで以下を実行）
```
npx create-react-app my-app
cd my-app
npm start
```