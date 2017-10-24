## Remote CHIRIMEN

Remote CHIRIMEN では CHIRIMEN for Raspberry をベースに、PC やスマートフォンのブラウザから RPi3 に接続した GPIO/I2C デバイスを制御する環境を作り、それを使ってバーチャルな世界 (PC やスマホのブラウザ画面) とリアルな世界 (センサーやアクチュエーター) を連携させるプロトタイピングを行えるようにしています。

* Remote CHIRIMEN 用 polyfill 実装
  * https://github.com/akkyie/gc-vr

NOTE: 元々の CHIRIMEN for Rpi3 と異なりリモート接続になるため、フロントエンド (PC やスマホ側) の polyfill スクリプトとバックエンド (RPi3 側) の Node ブリッジサーバとの接続は単純な WebSocket で繋ぐだけでなく接続セッション管理などしっかりした対応をするのが望ましいが、まずは可能性を確認するため localhost 接続時と同様に単純に polyfill で remote 接続して利用する実装としています。

### 通常の CHIRIMEN for Raspberry Pi 3 との違い

使い方やコードの書き方は基本的には通常の CHIRIMEN for Rpi3 と同じです。それについては [チュートリアル集](Tutorial) をご覧ください。但し、最初 (GIPO/I2C デバイスを操作する前) に接続先の RPi3 の IP アドレスを CHIRIMEN for Rpi3 用のライブラリでデフォルトとしている localhost からリモートの RPi3 へと `navigator.setPolyfillServerURL` で書き換える必要があります。具体例は [L チカサンプル](https://jsfiddle.net/fwsjpq9t/8/) をご覧ください。

```
// 事前に RPi3 の IP アドレスを調べておき、RPi3 の IP アドレスを指定して WebSocket 接続させる 
navigator.setPolyfillServerURL('ws://127.0.0.1/')
```

* Remote CHIRIMEN (x A-Frame) L チカサンプル
  * https://fiddle.jshell.net/fwsjpq9t/8/
  * 実行結果 iframe だけを表示 (スマホ確認用)
    * https://fiddle.jshell.net/fwsjpq9t/8/show/

こちらのサンプルをフォークして [チュートリアル集](Tutorial)

## Remote CHIRIMEN x A-Frame
PC やスマホ側のブラウザ画面で表示する HTML に [A-Frame](https://aframe.io/) を利用することで、容易に VR の世界とリアルな世界を組み合わせてインタラクションを行うことができるようになります。

* CHIRIMEN x A-Frame チュートリアル (CUI 編)
  * https://hackmd.io/s/Bk45dTXnZ
* CHIRIMEN x A-Frame チュートリアル (GUI 編)
  * https://hackmd.io/s/Bk45dTXnZ
* Remote CHIRIMEN x A-Frame L チカサンプル
  * https://fiddle.jshell.net/fwsjpq9t/8/
  * 実行結果 iframe だけを表示 (スマホ確認用)
    * https://fiddle.jshell.net/fwsjpq9t/8/show/
* more sample coming...
  * ...

## FAQ
良くある質問について以下にまとめます:


### Uncaught TypeError: navigator.setPolyfillServerURL is not a function と表示される
polyfill が読み込めていません。Mixed Content の許可をしているか確認してください。

### polyfill-mod.js:9 WebSocket connection to 'ws://127.0.0.1/' failed: Error in connection establishment: net::ERR_CONNECTION_REFUSED と表示される
手元の RPi3 の IP アドレスを調べてそのアドレスの 33330 版ボードに接続するようにしてください。例えば IP が 192.168.2.20 であれば
 `ws://192.168.2.20:33330` です。

### Firefox から接続しようとするとセキュリティエラーで接続できない 
コンソールに `SecurityError: The operation is insecure.` というエラーが表示されて接続できません。これは HTTPS のページ (jsfiddle など) から RPi3 のサーバ (HTTPS ではない) に接続しようとするときに Mixed Content (混在コンテンツ) に対するセキュリティ制限で繋がらないものです。

Chrome を利用する場合も同様のセキュリティ制限がありますが、簡単にセキュリティ制限の解除が可能です。Chrome を使って[チュートリアル](https://hackmd.io/s/Bk45dTXnZ)通りに接続許可してください。

TODO: 回避策を確認して追記。

### Chrome から接続しようとするとセキュリティエラーで接続できない
コンソールに `Mixed Content: The page at 'https://fiddle.jshell.net/...' was loaded over HTTPS, but attempted to connect to the insecure WebSocket endpoint 'ws://192.168...:33330/'. This request has been blocked; this endpoint must be available over WSS.` のようなエラーが表示されて接続できません。これは HTTPS のページ (jsfiddle など) から RPi3 のサーバ (HTTPS ではない) に接続しようとするときに Mixed Content (混在コンテンツ) に対するセキュリティ制限で繋がらないものです。

アドレスバーに表示されている盾アイコンをクリックしてセキュリティ制限を解除することで接続可能になります。詳しくは[チュートリアル](https://hackmd.io/s/Bk45dTXnZ9を参照してください。

### eduroam ネットワークでは RPi3 にネットワーク共有できない
ネットワーク側の仕様です。他のネットワークを外部インターネット向けに利用して接続してください。
