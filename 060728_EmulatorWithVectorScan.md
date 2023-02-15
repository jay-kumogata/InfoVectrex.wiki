## ベクタースキャン方式のゲーム機エミュレータについて

### はじめに

ベクタースキャン方式のゲーム機として，光速船のエミュレータを開発しました．いままでのファミコンとか，ゲームボーイのようなラスタースキャン方式のゲーム機と違うこともありましたので，簡単にまとめておきます．

### グラフィックスのエミュレーション

最大にして，唯一といってよいのが，グラフィックスのエミュレーションです．

(a) ラスタースキャン方式の場合

　ラスタースキャン方式の場合には，以下のようなグラフィックス処理を実行します．

	for ( 走査線数だけ繰り返し ) {
	　走査線1本に対応するCPUクロック分だけ，CPUエミュレーション実行
	　走査線1本だけ，フレームバッファに描画
	}
	フレームバッファを画面へ転送

(b) ベクタースキャン方式の場合

これに対して，ベクタースキャン方式の場合には，以下のようなグラフィックス処理を実行することにしました．

	for ( 100ミリ秒に対応するCPUクロック分だけ繰り返し ) {
	　CPU1命令を実行（CPUクロック数を保存）
	　CPUクロック数分だけ，周辺装置(6522A VIA)の処理を実行
	　if ( ビームがONか ) {
	　　ビーム始点，ビーム輝度を保存
	　　CPUクロック数分だけ，ビーム移動
	　　ビーム終点を保存
	　}
	}
	フレームバッファをクリア
	保存されたビームの始点，終点，輝度に基づいて，フレームバッファにライン描画
	フレームバッファを画面へ転送

正解というわけではないと思いますが，[InfoVectrex](https://github.com/jay-kumogata/InfoVectrex)では，問題なく動作しています．他のエミュレータの構成法について情報があれば，教えて下さい．

### おわりに

この文書では，ベクタースキャンのエミュレータの構成法について，[InfoVectrex](https://github.com/jay-kumogata/InfoVectrex)で採用した方法を紹介しました．

### 参考文献

- [1] [コンソールエミュレータについて](https://github.com/jay-kumogata/InfoNES/blob/master/doc/011021_ConsoleEmulator.md)
（エミュレータ構成法について解説がある）
- [2] [光速船・Vectrexに関するコラム](http://vectrex.takuranke.com/vectrex_column.html)
（ベクタースキャン方式について解説がある）
- [3] [光速船(Vectrex HP3000)プログラミングノート](http://infones.up.seesaa.net/INTERNAL_J2.TXT)
- [4] [光速船BIOSソースリスト](http://www.playvectrex.com/designit/chrissalo/BIOS.ASM)
- [5] [R6522 VERSATILE INTERFACE ADAPTER](http://www.playvectrex.com/designit/chrissalo/via2.htm)

### 補遺

6809エミュレータを開発する時に，命令を実装する毎に，命令表を蛍光ペンで消していきました．
以下は，その命令表の写真です．

![](https://github.com/jay-kumogata/InfoVectrex/blob/master/screenshots/M6809_060728_1.JPG)
![](https://github.com/jay-kumogata/InfoVectrex/blob/master/screenshots/M6809_060728_2.JPG)