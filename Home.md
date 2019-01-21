## 自動トレース改善 ver0.10a 

### 概略図 変更点は赤字
![ver010a_](https://user-images.githubusercontent.com/23007499/51481713-daf25700-1dd7-11e9-965a-4e1d3983591a.png)

* pos.txtのX,Yは3D化結果のX,Yでなく、OpenPoseのX,Yから計算で求める
* pos.txtでX, Y方向への移動が無視されていたのを、移動を含むように変更 
* pos_gan.txtは精度が低いため基本的に使用しない
 （ただコメントアウトはしていない）

***
### Baselineデータ変換 
※精度に影響する処理のみ記載、ファイル処理等は含まず
![baseline ver010a_](https://user-images.githubusercontent.com/23007499/51498898-9a143580-1e0b-11e9-90ee-b59faee8f4ad.png)

1. confidenceが低い推定は誤認識が多いため使用しない。confidence < 0.3除去
2. 部位が隠れているなどでOpenposeが検出できなかった時間は線形で補間する
3. Spineの計算式が誤っていため修正。精度にはさほど影響なし
4. 教師データとスケールが大きく異なると精度が落ちるため、拡大縮小してスケールを合わせる
5. 2Dのxy値と3Dのxy値でスケール比率を計算
6. 2Dのxy値と3Dのz値を合成計算。同時に前傾13度の補正を行う
7. Spine,Neck/Nose,HeadはOpenPoseの出力に含まれないため、今まで通り3Dの結果を使用
8. MMDで顔が上向きになる、肩から棘が生える対策。(TODO: VMD側で対応した方が設計上良い）
9. 足が地面についているときの足首の高さを基準(高さ=0)にする
