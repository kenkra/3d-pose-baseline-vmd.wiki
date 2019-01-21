### 自動トレース改善 ver0.10a 

■概略図 赤字変更点
![ver010a_](https://user-images.githubusercontent.com/23007499/51481713-daf25700-1dd7-11e9-965a-4e1d3983591a.png)

* pos.txtのX,Yは3D化結果のX,Yでなく、OpenPoseのX,Yから計算で求める
* pos.txtでX, Y方向への移動が無視されていたのを、移動を含むように変更 
  (①を行うと必然的に②になる)
* pos_gan.txtは精度が低いため基本的に使用しない
 （ただコメントアウトはしていないため使用可能と思われる）

***
