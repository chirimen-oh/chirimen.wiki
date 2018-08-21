# Raspberry Pi 3

Raspberry Pi 3 の基本的な情報に関するメモページです。

## 公式情報
* [Configuration](https://www.raspberrypi.org/documentation/configuration/)
* [Usage](https://www.raspberrypi.org/documentation/usage/)
  * [GPIO](https://www.raspberrypi.org/documentation/usage/gpio/README.md)
    * ピンアサインを見やすくする紙はこちらを印刷すれば良い https://github.com/splitbrain/rpibplusleaf
    * ピンアサインは pinout コマンドでも出力できる
* [Hardware](https://www.raspberrypi.org/documentation/hardware/)
  * [GPIO](https://www.raspberrypi.org/documentation/hardware/raspberrypi/gpio/README.md)
    * GIOP ピンに 3.3V 以上の電圧をかけるとチップの GPIO 制御部分が壊れるので止めましょう

## その他の情報

* ツール・ラボ RaspberryPi電子工作入門
  * [第22回 Raspberry PiのGPIO概要](https://tool-lab.com/make/raspberrypi-startup-22/)
  * GPIO 2,3 番ピンは内部プルアップ抵抗が接続されているので注意
  * GPIO 出力制御時の電流量の制限は
    * GPIOピン1本あたりの最大電流は16mA
    * 複数本のGPIOピンを使用する場合、同時に流せる電流の合計は50mAまで (それ以上流してしまうと故障の原因)

* GPIO の入力電圧読み取り時の振る舞い:

電圧 | 読み取り値
--- | ---
0V〜0.8V | 0Vとして読み取る
0.8V〜1.3V | 不定
1.3V〜3.3V | 3.3Vとして読み取る

* GPIO 読み取り時のプルダウン・プルアップ抵抗
  * 内部プルダウン・プルアップ抵抗値は 50kΩ
  * 確認用コマンド: `sudo raspi-gpio funcs | less`
  * デフォルトでは
