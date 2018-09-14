## Tutorial

CHIRIMEN for Raspberry Pi 3 のチュートリアル集です。以下の Qiita の記事は [GitHub 上の Tutorial 専用リポジトリ](https://github.com/chirimen-oh/tutorials) にもコピー、更新されています。

* [SDカードへ CHIRIMEN for Raspberry Pi 3 環境を構築する](https://gist.github.com/tadfmac/527b31a463df0c9de8c30a598872344d)
  * 最新のSDイメージは[こちら](http://download.chirimen.org/release/raspberry_pi_3/)を確認してしてください。

* [CHIRIMEN for Raspberry Pi 3 Hello World](https://qiita.com/tadfmac/items/82817476615fdc7394b3)
  * [WebGPIO API](https://rawgit.com/browserobo/WebGPIO/master/) を使って `setInterval()` で定期的に LED を点滅するサンプルを動かしてみます
* [CHIRIMEN for Raspberry Pi 3 チュートリアル 1. GPIO編](https://qiita.com/tadfmac/items/ebd01cfe46e30de70f3d)
  * マウスクリックで操作するブラウザ画面のボタンと物理スイッチ (タクトスイッチ) の両方で LED やモーターを制御するサンプルで GPIO の基本を学びます
* [CHIRIMEN for Raspberry Pi 3 チュートリアル 2. I2C　基本編（ADT7410温度センサー）](https://qiita.com/tadfmac/items/36d5467f79b6fd3114fb)
  * 光センサーの値をドライバーを使う場合と WebI2C API を直接操作する場合の 2 パターンで読み取ることで、I2C デバイス操作の基本を学びます。
* [CHIRIMEN for Raspberry Pi 3 チュートリアル 3. I2C　応用編（その他のセンサー）](https://qiita.com/tadfmac/items/b17d8c6a35b31c495a36)
  * いろいろな I2C デバイスを接続したり、複数の I2C デバイスの同時操作について学びます。
* [CHIRIMEN for Raspberry Pi 3 チュートリアル 4. GPIO/I2C編 まとめ](https://qiita.com/tadfmac/items/d627f8d2fec3c5f8711b)
  * これまでの総括として GPIO と I2C の両方を組み合わせて温度センサー付き自動扇風機 (？) を作成します。

* [CHIRIMEN for Raspberry Pi 3 チュートリアル 5. WebBluetooth 編
](https://qiita.com/g200kg/items/28b3cc8c058bb49673a2#_reference-5b3ba776670a3c803896)
  * CHIRIMEN for Raspberry Pi 3 環境で Web Bluetooth API を制御するチュートリアルです。Web I2C API や Web Audio API と組み合わせて PLAYBULB (Bluetooth経由で制御可能なLEDライト) の制御を行います。 

* [CHIRIMEN for Raspberry Pi 3 チュートリアル 6. ステッピングモーター編](https://qiita.com/g200kg/items/cfb737c07b9b6edced3e#_reference-a02b2718a46f1b3c7f6f)
  * CHIRIMEN for Raspberry Pi 3 と Arduino を組み合わせてステップピングモーターを制御するチュートリアルです。I2C 接続した Arduino を利用することで μ 秒単位でモータードライバの制御を行います。

* [CHIRIMEN for Raspberry Pi 3 SDイメージ内のホームページ](https://cdn.rawgit.com/chirimen-oh/chirimen-raspi3/99305bf4/gc/top/index.html)　
  * [GPIO,I2Cデバイスを使うサンプル](https://cdn.rawgit.com/chirimen-oh/chirimen-raspi3/99305bf4/gc/top/examples/)
  * [ADCを使うサンプル](https://cdn.rawgit.com/chirimen-oh/chirimen-raspi3/99305bf4/gc/i2c/i2c-ADS1015/index.html)
