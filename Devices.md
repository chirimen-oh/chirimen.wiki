## CHIRIMEN for Raspberry Pi 3 で利用できるデバイス

TODO: gpio や i2c ディレクトリに examples が入っているモノの情報を書く。また、GPIO のコードをそのまま使って使える人感センサーとか各種のデバイスについても言及して、CHIRIMEN RPi3 で何ができるかイメージできるページにする。

* 未検証デバイスも含むがこちらも参考に: https://github.com/chirimen-oh/chirimen-oh.github.io/wiki/parts(ja)
* 本澤さんが確認されたステータス表: https://hackmd.io/s/HyMoDsZyf#

* CHIRIMEN 開発時に検証しながらリリースをし続けるデバイスは gc ディレクトリ内にあるもの (OS 標準ドライバみたいな位置づけ、他のものについては 3rd party ドライバみたいな位置づけ)
* このページでは gc ディレクトリにないデバイスについての動作例やサンプルドライバ、サンプルコードなどの情報へのリンク集。なるべく誰もが簡単に更新していけるように表形式よりも簡単な形式にして書く

### [MCP3425](http://akizukidenshi.com/catalog/g/gK-08018/)
記事: http://makaizou.blogspot.jp/2017/11/chirimen-rpi3.html

### [Grove - 気圧センサー](https://www.sengoku.co.jp/mod/sgk_cart/detail.php?code=EEHD-4YG6)
記事: http://makaizou.blogspot.jp/2017/11/chrimen-rpi3-grove.html

### [Grove I2C ADC](https://www.switch-science.com/catalog/1445/)
[Grove Light Sensor](https://www.seeedstudio.com/Grove-Light-Sensor-p-746.html)を接続してver.2017/10/17で動作確認(VDD 3.3V接続)

ドライバ: https://github.com/epli2/chirimen-raspi3-devices/tree/master/i2c/i2c-grove-adc  
サンプルコード: https://github.com/epli2/chirimen-raspi3-devices/blob/master/drivers/i2c-grove-adc.js  

### [I2C LCD Breakout](https://www.switch-science.com/catalog/1407/)
ver.2017/10/17で動作確認(VDD 5V接続)

ドライバ: https://github.com/epli2/chirimen-raspi3-devices/blob/master/drivers/i2c-lcd.js  
サンプルコード: https://github.com/epli2/chirimen-raspi3-devices/tree/master/i2c/i2c-lcd  
