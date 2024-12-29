[kuromoji.jsを使用した単語数カウントアプリ](https://github.com/takyo-web/js-mini-app/tree/main/kuromoji-charactor-count) の詳細な作り方をご案内します。

https://github.com/user-attachments/assets/13b67069-003f-4fd2-a969-84de68e9b442

## 考え方の型
単語数をカウントするには、英語の場合は半角スペースで判別させられます。<br>
ただ日本語ですとどこまでが単語かの指示が必要ですので、<br>
形態素分析を使用して分かち書きさせる機能を利用します。

形態素分析できるライブラリ [kuromoji.js](https://github.com/takuyaa/kuromoji.js) をご用意いただいていますので、<br>
ありがたく拝借して早速作っていきましょう。

## 作り方

① Node.jsとnpmをインストールし、<br>
以下コマンドでインストールが成功したかを確認する
```
node -v
npm -v
```

② 以下コマンドで新規プロジェクトを作成・初期化する

```
mkdir kuromoji-project
cd kuromoji-project
npm init -y
```

③ [kuromoji.js](https://github.com/takuyaa/kuromoji.js) をnpmでインストールする
```
npm install kuromoji
```

④ 分かち書きの実装（[index.js](https://github.com/takyo-web/js-mini-app/blob/main/kuromoji-charactor-count/index.js) 参照）

⑤ 以下コマンドで分かち書きが成功しているか確認する
```
node index.js
```

⑥ ブラウザでNode.jsを使えるように、[browserify](https://browserify.org/) をインストールする
```
npm install --save-dev browserify
```

⑦ フロント用の各種ファイルを作成する

⑧ [browserify](https://browserify.org/) でバンドルする
```
npx browserify main.js -o bundle.js
```

⑨ ローカルサーバーを起動する
```
npx serve .
```

⑩ 案内に従い、[http://localhost:3000](http://localhost:3000) にアクセスする