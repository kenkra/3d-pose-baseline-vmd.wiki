## 自動トレース精度改善 ver0.10a 

### 概略図 
※変更部分は赤字

![ver010a_](https://user-images.githubusercontent.com/23007499/51481713-daf25700-1dd7-11e9-965a-4e1d3983591a.png)

* **pos.txtのX,Yは3D化結果のX,Yでなく、OpenPoseのX,Yから計算で求める**
* **pos.txtでX, Y方向への移動が無視されていたのを、移動を含むように変更** 
* pos_gan.txtは精度が低いため基本的に使用しない
 （ただしコメントアウトはしていない）

***
### Baselineデータ変換フロー
※精度に影響する処理のみ記載、ファイル処理等は含まず
![baseline ver010a_](https://user-images.githubusercontent.com/23007499/51499155-7dc4c880-1e0c-11e9-8490-962555a85e1e.png)

1. confidenceが低い推定は誤認識が多いため使用しない。confidence < 0.3除去
2. 部位が隠れているなどでOpenposeが検出できなかった時間は線形で補間する
3. Spineの計算式が誤っていため修正。精度にはさほど影響なし
4. 教師データとスケールが大きく異なると精度が落ちるため、拡大縮小してスケールを合わせる
5. 2Dのxy値と3Dのxy値でスケール比率を計算
6. **2Dのxy値と3Dのz値を合成計算。**同時に前傾13度の補正を行う
7. Spine,Neck/Nose,HeadはOpenPoseの出力に含まれないため、今まで通り3Dの結果を使用
8. MMDで顔が上向きになる、肩から棘が生える対策。(TODO: VMD側で対応した方が設計上良い）
9. 足が地面についているときの足首の高さを基準(高さ=0)にする

***
### VMDデータ変換フロー
※精度に影響する処理のみ記載、ファイル処理等は含まず

![vmd ver010a_](https://user-images.githubusercontent.com/23007499/51499790-f4fb5c00-1e0e-11e9-9cc6-8d9d7f0acf1f.png)

1. 足のつま先や頭が不自然に回転するのを防ぐため、膝を2~10cm、頭を2cm前に移動する
2. pos.txtからセンターと足IKのXYを計算。直立フレームやsmooth.txtは使用しない
3. XYは計算済みのため、回転のみ計算

