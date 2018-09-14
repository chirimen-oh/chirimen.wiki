以下の手順でChromiumの代わりにFirefox(ESR)を使えるようになるようです。

- `sudo apt-get update`
- `sudo apt-get install firefox-esr`
- インストール後Firefoxを起動
- ブックマークのインポートなどが自動で走るので、完了を待つ
- Firefoxが Polyfill.jsが使っている、GPIO,I2C操作用のローカルNodeサーバ `wss://localhost:33330/`にアクセスできるようにする
  - URL入力欄に　`https://localhost:33330/`　といれ、アクセスする
  - エラーのページが表示されるので、[Advanced]　から Exceptionを追加する


以下参考ISSUE:
https://github.com/chirimen-oh/chirimen-raspi3/issues/2