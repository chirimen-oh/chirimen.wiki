# コミュニティメンバーが開発したデバイスのドライバーの追加方法

[CHIRIMEN Drivers へのコントリビュート方法](https://chirimen.org/chirimen-drivers/CONTRIBUTING)を参照してください。

# 公式な検証前の、コミュニティメンバーが開発し個人的に確認したサンプルやデバイスの登録方法
* /gc/contrib/ に登録する
* /gc/contrib/ 下への追加は[リリース手順](Release)に依らず行って構いません。
* /gc/top/examples/index.html#advanced　下への追加サンプルの項目追加についても同様です。
  * github上のこれらのコンテンツはgithub pagesとして公開されます。そのためリリースされたCHIRIMEN SDイメージのExamplesページからも、INDEXの"Latest version of this page on chirimen.org"というリンクからアクセスできるようになります。

## 公式検証済みデバイス・サンプルへの移行
公式検証済みへ移行するには、以下の手順を踏みます。
* 検証用ハード(今のところWebDINOに１台ある)にデバイスを追加する
* /gc/contrib/の内容を /gc/drivers/, /gc/gpio/, /gc/i2c/ など適切な場所に移動する。（相対リンクの修正も忘れずに）
* /gc/testSet　を整備し、テストを行う
* その後は[リリース手順](Release)に従う