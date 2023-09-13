# 「拡張編集微調整」アドイン

拡張編集のタイムライン描画を微調整します。<br>
ただし、タイムラインアイテムに対する微調整はpatch.aulのグラデーション描画を無効にしている場合のみ有効になります。<br>

![綺麗にグラデーション](https://user-images.githubusercontent.com/96464759/152974130-bcda58c8-fdab-43fa-96fa-bfbe091975f2.png)

## 設定方法

AviUtlを起動する前にExEditTweaker.iniをテキストエディタで編集してください。<br>
カラーは`#rrggbb` `#rgb` `r, g, b`のいずれかの形式で指定できます。<br>

```ini
[Config]
; グラデーション描画を変更する場合は1を指定します。
gradientFill=0

; アイテム矩形内側の枠の色。
gradientFill.inner.color=255,255,255

; アイテム矩形内側の枠の横幅。0以下なら枠の左右は描画しない。
gradientFill.inner.size.cx=1

; アイテム矩形内側の枠の縦幅。0以下なら枠の上下は描画しない。
gradientFill.inner.size.cy=1

; アイテム矩形外側の設定。指定の仕方は内側と同じ。
gradientFill.outer.color=0,0,0
gradientFill.outer.size.cx=1
gradientFill.outer.size.cy=1

; 選択領域の色。
selection.fill.color=

; 選択領域端の色。
selection.edge.color=

; 選択領域外の色。
selection.background.color=

; レイヤー枠の左側の色。
layer.bound.left.color=

; レイヤー枠の右側の色。
layer.bound.right.color=

; レイヤー枠の上側の色。
layer.bound.top.color=

; レイヤー枠の下側の色。
layer.bound.bottom.color=

; レイヤーボタンとレイヤーの間の境界線の色。
layer.separator.color=
```
