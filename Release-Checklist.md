# リリース作業時のチェックリストです
## githubリポジトリでのチェック
- [ ] release.shを実行し、zipファイルが更新されていること
## SDイメージが正しく動くこと
- [ ] zip化されたSDイメージの解凍
- [ ] SDイメージのSDへの焼きこみ
- [ ] 焼きこんだSDイメージの正常起動
- [ ] パーティションの自動拡張

## コンテンツ・外部リンクに誤りがないこと
- [ ] デスクトップ壁紙左下の日時が更新されていること
- [ ] ブックマークのリンクが正しくアクセスできること
  - [ ] Local Contents
  - [ ] Examples/JSBin (via r.chirimen.org)
  - [ ] tutorials/github (rawgit)
- [ ] Topコンテンツ
- [ ] Examplesインデックスコンテンツ(全てのExamplesへの正しくアクセスできるリンクがあること)
 - [ ] 回路図もしくは解説ページ
 - [ ] Local Examples
 - [ ] jsBin (via w.chirimen.org)

## Local Examplesが正しく動くこと
- [ ] GPIO 
  - [ ] Partial Test Pass : GPIO-Blink 及び GPIO-Button
  - [ ] Full Test Pass : 全てのExamplesが動作すること
- [ ] I2C
  - [ ] Partial Test Pass : 2C-ADT7410を含む少なくとも二つ以上のExamplesが動作すること
  - [ ] Full Test Pass : I2C-canzasi-blink及びI2C-arduino-steppingMotorを除く全てのExamplesが動作すること 
- 個別のページを一つずつ開くのは面倒なので http://localhost/testSet/testAll.html を開いてフルテスト専用ボード(@webDINO) を用いてテストを行うと良い
  - testAll.html は file:// で開くとセキュリティ制限で iframe 内の制御ができないため localhost でホストしている方を使うこと。