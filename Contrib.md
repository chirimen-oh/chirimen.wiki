# 公式な検証前の、コミュニティメンバーが開発し個人的に確認したサンプルやデバイスの登録方法
* /gc/contrib/ に登録する
* /gc/contrib/ 下への追加は[リリース手順](Release)に依らず行って構いません。
* /gc/top/examples/index.html#advanced　下への追加サンプルの項目追加についても同様です。
  * /gc/top/examples/index.html　はgithub pagesとして公開され、リリースされたCHIRIMEN SDイメージのExamplesページからも、INDEXの"Latest version of this page on chirimen.org"というリンクされていますので、登録したものがインターネット経由で参照可能になります。

## 公式検証済みデバイス・サンプルへの移行
公式検証済みへ移行するには、以下の手順を踏みます。
* 検証用ハード(今のところWebDINOに１台ある)にデバイスを追加する
* /gc/contrib/の内容を /gc/drivers/, /gc/gpio/, /gc/i2c/ など適切な場所に移動する。（相対リンクの修正も忘れずに）
* /gc/testSet　を整備し、テストを行う
* その後は[リリース手順](Release)に従う