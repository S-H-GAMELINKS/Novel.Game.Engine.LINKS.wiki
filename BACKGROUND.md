# **背景画像の描画の解説**

背景の描画には「B」ではじまるタグを使用します。タグは「B01」から「B99」まであります。

それぞれの番号に対応した立ち絵画像を呼び出すようになっています。「B01」で描画される立ち絵は「BG01.png」といったようにです。

例えば、単純に背景を描画したい場合

``B01``

![サンプル画面](https://github.com/S-H-GAMELINKS/LINKS-doc/blob/master/BG/B01.png)

と書くと背景画像のみが描画されます。


またセリフと一緒に描画したい場合は、

``B01``

``「こんにちは！」P ``

![サンプル画面](https://github.com/S-H-GAMELINKS/LINKS-doc/blob/master/BG/B01HELLOP.png)

といった記述でOKです。

また連続して複数の背景画像を描画していきたい場合は

``B01 W B02 W B03 W B04``

![サンプル動画](https://github.com/S-H-GAMELINKS/LINKS-doc/blob/master/BG/LINKSBGTEST.gif)

といった形で記述することで再現可能です。

基本的に「LINKS」では、先に描画したものがレイヤとして後ろに回ります。
先ほどの背景連続描画の場合、最終的にはB04の立ち絵画像しか画面には残りません。

またこの描画処理の関係で、背景と立ち絵を描画しつつ、セリフも表示させる場合

``
B01 C01
``

``
「こんにちは！」 P
``

![サンプル画面](https://github.com/S-H-GAMELINKS/LINKS-doc/blob/master/BG/B01C01HELLOPpng.png)

と記述する必要があります。