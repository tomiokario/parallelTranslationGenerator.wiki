### アプリケーションをlocal環境で実行する

1. リポジトリをクローン or ダウンロード
2. 機械翻訳APIのアクセスキーを取得
3. .envファイルを作成し，APIのURLとKEYを記述
4. `main.py`を実行
5. ブラウザから， http://127.0.0.1:5000/ にアクセス
6. CTRL + C で終了

### .envファイルの作成方法
```
touch.env
```

```
API=[自前のAPIを使う場合，ここにURLを入力]
DEEPL_KEY=[DeepLを使う場合，DEEPLのAPIキーを入力]
```

### 必要パッケージのインストール

```
pip3 install flask
install flask_bootstrap
pip3 install requests
pip install python-dotenv
```