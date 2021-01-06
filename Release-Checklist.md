# リリース作業時のチェックリストです
リリース手順全体の流れは [Release ページ](Release) を参照してください。このページではリリース前テストのチェックリストだけを掲載しています。

## gc.zip, _gc.zip の Netlify ビルドの確認
- [ ] release.sh で作成する [gc.zip](https://r.chirimen.org/gc.zip) と [_gc.zip](https://r.chirimen.org/_gc.zip) が [Netlify Deploy](https://app.netlify.com/sites/chirimen-raspi3-gc/deploys) で正しくビルドされていること
release.shを実行し、zipファイルが更新されていること
## SDイメージが正しく動くこと
- [ ] zip 化された SD イメージが OS 標準ツールで解凍できる
- [ ] SD イメージを [Etcher](https://www.balena.io/etcher/) で 16GB の micro SD に書き込める
- [ ] 焼きこんだ SD イメージを Raspberry Pi の 3B と 3B+ で起動できること
- [ ] 初回起動時にパーティションの自動拡張が行われること

## コンテンツ・外部リンクに誤りがないこと
- [ ] http://localhost/ のビルド日付 (env.version) が正しく表示されていること
- [ ] ブックマークのリンクにすべて正しくアクセスできること
- [ ] http://localhost/ のコンテンツに問題がないこと
  - [ ] Top
  - [ ] Examples (全てのExamplesへの正しくアクセスできるリンクがあること)
    - 回路図、ローカルデモ、JSBin, CSB (CodeSandbox)

## ローカル Examples が正しく動くこと
- [ ] Basic BPIO Examples
  - [ ] Partial Test : GPIO-Blink 及び GPIO-Button
  - [ ] Full Test : すべての Basic GPIO Examples が動作すること
- [ ] Basic I2C Examples
  - [ ] Partial Test : I2C-detect, I2C-SHT30, I2C-ADT7410 その他複数の Example が動作すること
  - [ ] Full Test : すべての Basic I2C Example が動作すること
- 個別のページを一つずつ開くのは面倒なので http://localhost/testSet/testAll.html を開いてフルテスト専用ボード (WebDINO オフィス保管) を用いてテストを行うと良い
  - testAll.html は file:// で開くとセキュリティ制限で iframe 内の制御ができないため localhost でホストしている方を使うこと。
  - RasPi4 では初期手作りフルテストボードはヒートシンクと干渉して使えないことに注意

## CHIRIMEN with micro:bit と連携できること
- [ ] Chromium の Web Bluetooth (about:flags の Experimental Web Features) がオンになっていること
- [ ] CHIRIMEN サポートプログラムの書き込まれた micro:bit とペアリング出来ること

## フルテストメモ用チェックリスト

- GPIO
  - [ ] GPIO blinkAll
  - [ ] GPIO buttonAll
- I2C 基礎
  - [ ] I2C detect
  - [ ] SHT30
  - [ ] ADT7410
- IoT Tinkering Sensor Box
  - [ ] ADS1115
  - [ ] AMG8833 (I2C アドレスに注意)
  - [ ] BH1750
  - [ ] BME280 (I2C アドレスに注意)
  - [ ] MLX90614
  - [ ] Neopixcel Driver + WS2812
  - [ ] PCA9685 + SG90
  - [ ] VL53L0X
- I2C
  - [ ] ADS1015
  - [ ] APDS9960
  - [ ] BMP180
  - [ ] BMP280
  - [ ] CCS811
  - [ ] INA219
  - [ ] MPU6050
  - [ ] MPU9250 (MPU6500 + AK8963)
  - [ ] PAJ7620U2 (= Grove Gesture)
  - [ ] PCF8591
  - [ ] S11059
  - [ ] TCS34725
  - [ ] VEML6070
  - [ ] VL53L1X
- I2C (other)
  - [ ] ARDUINO-STEPPING-MOTOR
  - [ ] CANZASI
  - [ ] GP2YOE03
  - [ ] SEESAW
  - [ ] TCA9548A
- Grove
  - [ ] Accelerometer
  - [ ] Light
  - [ ] Gesture (PAJ7620U2)
  - [ ] Touch
  - [ ] Oled Display (SSD1308)
- RasPi x micro:bit
  - [ ] 内蔵センサー
  - [ ] i2c detect
  - [ ] SHT30
  - [ ] ADT7410