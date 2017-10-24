## Remote CHIRIMEN
Remote CHIRIMEN では CHIRIMEN for Raspberry をベースに、PC やスマートフォンから RPi3 に接続した GPIO/I2C デバイスを制御する環境を作り、それを使ってバーチャルな世界 (PC やスマホの画面) とリアルな世界 (センサーやアクチュエーター) を連携させるプロトタイピングを行えるようにしています。

NOTE: 元々の CHIRIMEN for Raspberry Pi 3 と異なりリモート接続になるため、フロントエンド (PC やスマホ側) の polyfill スクリプトとバックエンド (RPi3 側) の Node ブリッジサーバとの接続は単純な WebSocket で繋ぐだけでなく接続セッション管理などしっかりした対応をするのが望ましいが、まずは可能性を確認するため localhost 接続時と同様に単純に polyfill で remote 接続して利用する実装としています。

* Remote CHIRIMEN 用 polyfill 実装
  * https://github.com/akkyie/gc-vr

### Remote CHIRIMEN x A-Frame
PC 側の


* CHIRIMEN x A-Frame チュートリアル (CUI 編)
  * https://hackmd.io/s/Bk45dTXnZ
* CHIRIMEN x A-Frame チュートリアル (GUI 編)
  * https://hackmd.io/s/Bk45dTXnZ
* Remote CHIRIMEN (x A-Frame) L チカサンプル
  * https://fiddle.jshell.net/fwsjpq9t/8/
  * 実行結果 iframe だけを表示 (スマホ確認用)
    * https://fiddle.jshell.net/fwsjpq9t/8/show/

### 通常の CHIRIMEN for Raspberry Pi 3 との違い


### 使い方

