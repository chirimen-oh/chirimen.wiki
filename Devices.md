## CHIRIMEN for Raspberry Pi 3 で利用できるデバイス

TODO: gpio や i2c ディレクトリに examples が入っているモノの情報を書く。また、GPIO のコードをそのまま使って使える人感センサーとか各種のデバイスについても言及して、CHIRIMEN RPi3 で何ができるかイメージできるページにする。

* 未検証デバイスも含むがこちらも参考に: https://github.com/chirimen-oh/chirimen-oh.github.io/wiki/parts(ja)
* 本澤さんが確認されたステータス表: https://hackmd.io/s/HyMoDsZyf#

* CHIRIMEN 開発時に検証しながらリリースをし続けるデバイスは gc ディレクトリ内にあるもの (OS 標準ドライバみたいな位置づけ、他のものについては 3rd party ドライバみたいな位置づけ)
* このページでは gc ディレクトリにないデバイスについての動作例やサンプルドライバ、サンプルコードなどの情報へのリンク集。なるべく誰もが簡単に更新していけるように表形式よりも簡単な形式にして書く