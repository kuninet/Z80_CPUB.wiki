# Z80 CPUボード (KZ80-CPUB)

![基板画像](img/KZ80-CPUB-1.jpg)

## 概要

- [SBC8080 SUBルーズキット](https://vintagechips.wordpress.com/2018/06/23/sbc8080-sub%E3%83%AB%E3%83%BC%E3%82%BA%E3%82%AD%E3%83%83%E3%83%88/)などとセットで動作するZ80 CPUボードです。SBC8080バスに接続して動作します。
  - [SBC8080 CPUルーズキット](https://vintagechips.wordpress.com/2018/06/24/sbc8080-cpu%e3%83%ab%e3%83%bc%e3%82%ba%e3%82%ad%e3%83%83%e3%83%88/)と完全互換ではありません。
    - 外部リセット(#RESETIN)が配線されていません。
    - DMAに対応していません。
      - #BUSREQ/#BUSACKに対応していません。
      - DMAに伴う#IOR/Wや#MEMR/Wのハイインピーダンス対応を実施していません。

☆CPUボード単体ではRAM/ROM/シリアル等のチップがないため動作確認ができません。

## 回路図について

- 回路図は[こちら](https://github.com/kuninet/Z80_CPUB/blob/master/img/Z80-CPUB.pdf)にあります。

## KiCADデータ等について

- [KiCADデータ等はこちら](https://github.com/kuninet/Z80_CPUB)にあります。参考にしてください。

## 組み付けする部品等について

- [部品表はこちら](https://github.com/kuninet/Z80_CPUB/blob/master/KiCAD/Z80-CPUB.ods)にあります。OpenOfficeなどの表計算ソフトデータとなっています。
- 本ボードで使用するZ80 CPUは Z84C0020PEC(CMOSタイプ)の稼働を確認しています。
- クロックに使用する水晶振動子は回路図上 7.3728MHzとしていますが、10MHz程度までは動作しました。(18MHzだとダメでした...)
- ロジックICは水晶振動子の発振に使用するインバータは必ずCMOSタイプを使用してください。数MHzなので74HC04で発振します。アンバッファードタイプのインバータ(74HCU04)の方が良いかもしれません。
  - 水晶発振用インバータ以外は74LSタイプでも動作すると思います。
- 電解コンデンサは極性がありますので注意してください。
  - タンタルコンデンサの使用も可能だと思いますが、その場合逆接続は大変危険(爆発の危険アリ)ですので十分確認してください。

### 部品組み付け例

![組み付け例](img/KZ80-CPUB-2.jpg)

## ソフトウェアについて

- [SBC8080データパック](http://www.amy.hi-ho.ne.jp/officetetsu/storage/sbc8080_datapack.zip)の機械語モニター、Tyny BASIC、Grant's BASIC等が動作します。
  - [SBC8080 SUBルーズキット](https://vintagechips.wordpress.com/2018/06/23/sbc8080-sub%E3%83%AB%E3%83%BC%E3%82%BA%E3%82%AD%E3%83%83%E3%83%88/)用にROMを焼く際は、EEPROM 28C256タイプはピンの互換性が無いため、そのままではつかえません。([下駄を自作](https://kuninet.wordpress.com/2018/07/09/sbc8080%e3%83%ab%e3%83%bc%e3%82%ba%e3%82%ad%e3%83%83%e3%83%88%e3%82%92%e7%b5%84%e3%81%bf%e7%ab%8b%e3%81%a6%e3%82%8b/)すればOKですが...)

## ライセンスについて

- [README.md](https://github.com/kuninet/Z80_CPUB/blob/master/README.md)にも書きましたが、この基板に関連するデータ等についてはMIT License のもとで公開します。[LICENSE.txt](https://github.com/kuninet/Z80_CPUB/blob/master/LICENSE.txt)を参照してください。

## 参考リンク

- [SBC8080 SUBボードへつなぐZ80 CPUボードの作成](https://kuninet.wordpress.com/2018/08/01/sbc8080-sub%e3%83%9c%e3%83%bc%e3%83%89%e3%81%b8%e3%81%a4%e3%81%aa%e3%81%90z80-cpu%e3%83%9c%e3%83%bc%e3%83%89%e3%81%ae%e4%bd%9c%e6%88%90/)
- [SBC8080 SUBルーズキット](https://vintagechips.wordpress.com/2018/06/23/sbc8080-sub%E3%83%AB%E3%83%BC%E3%82%BA%E3%82%AD%E3%83%83%E3%83%88/)
- [SBC8080 CPUルーズキット](https://vintagechips.wordpress.com/2018/06/24/sbc8080-cpu%e3%83%ab%e3%83%bc%e3%82%ba%e3%82%ad%e3%83%83%e3%83%88/)

