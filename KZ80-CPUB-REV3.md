# Z80 CPUボード (KZ80-CPUB) REV3

## 概要

- [SBC8080 SUBルーズキット](https://vintagechips.wordpress.com/2018/06/23/sbc8080-sub%E3%83%AB%E3%83%BC%E3%82%BA%E3%82%AD%E3%83%83%E3%83%88/)などとセットで動作するZ80 CPUボードです。SBC8080バスに接続して動作します。
  - [SBC8080 CPUルーズキット](https://vintagechips.wordpress.com/2018/06/24/sbc8080-cpu%e3%83%ab%e3%83%bc%e3%82%ba%e3%82%ad%e3%83%83%e3%83%88/)と互換を目指しています。^^)>

- ☆CPUボード単体ではRAM/ROM/シリアル等のチップがないため、必ずSBC8080 SUBルーズキット、KZ80-IOB/1MSRAM等と合わせて動作確認ください。

## REV2からの改良点
- Intel 8259割り込みコントローラー用のINTA(割り込みアクノリッジ)信号の出力対応を実施しました。
- Z80制御信号(\M1、\RD、\WR、\IORQ、\MEMRQ...)用の専用バスを装備しました。KZ80-ZilogIOで使用します。

## 基板製造データ等

- プリント基板製造のためのKiCADデータ、ガーバーデータなどは以下にあります。
  - https://github.com/kuninet/Z80_CPUB/releases/tag/3.0

![](img/KZ80-CPUB-REV3.jpg)

## 回路について
- 回路図は[こちら](https://github.com/kuninet/Z80_CPUB/blob/master/img/Z80-CPUB.pdf)にあります。

![回路図](https://github.com/kuninet/Z80_CPUB/blob/master/img/Z80-CPUB.jpg)

- Z80 CPUのアドレスバス、データバス
  - Z80 CPUのアドレスバス、データバスはSBC8080バスへ直結しています。
  - データバスについては10kΩでプルアップしています。これはZ80 CPUの割込みモード0(ゼロ)での動作の際 FFhをデータバスへINPUTする(RST 38hを認識させる)ことを意図しています。
- メモリー読み・書き、I/O読み書き制御信号
  - メモリー読み・書き/I/O読み書き制御信号はZ80 CPUの#MEMREQ/#IOREQと#RD/#WRをORゲート(74HC32)へ入れて生成しています。
- 水晶振動子発振回路
  - 水晶振動子はインバータ(74HC04 or 74HCU04)で発振させています。
- リセット回路
  - リセット回路は抵抗器+電解コンデンサで構成した回路からシュミットトリガインバータ(74HC14)を通してZ80 CPUへ接続しています。
  - また、SBC8080バスへi8080系チップ用の正論理のリセット信号も出力しています。
  - REV2から外部からのリセット入力に対応しています。
- 割込み入力/出力
  - SBC8080バスの割込み入力は正論理のため、Z80 CPUの負論理リセット端子にインバータを通して接続しています。
  - 割り込みアクノリッジ信号(#INTA)は、Intel 8259割り込みコントローラーには対応する回路となっています。
- DMA関係
  - SBC8080バスのHOLD/HLDAとZ80 CPUをインバータ経由で接続しています。
  - またDMA対応としてHLDA信号がHレベルとなった際に#MEMR/W、#IOR/W信号をハイインピーダンスとするためSBC8080バスとの間に74HC125を配置しています。

## 組み付けする部品等について

- 本ボードで使用するZ80 CPUは Z84C0020PEC(CMOSタイプ)の稼働を確認しています。
- クロックに使用する水晶振動子は回路図上 7.3728MHzとしていますが、10MHz程度までは動作しました。(18MHzだとダメでした...)
- ロジックICは水晶振動子の発振に使用するインバータは必ずCMOSタイプを使用してください。数MHzなので74HC04で発振します。アンバッファードタイプのインバータ(74HCU04)の方が良いかもしれません。
  - 水晶発振用インバータ以外は74LSタイプでも動作すると思います。
- 電解コンデンサは極性がありますので注意してください。
  - タンタルコンデンサの使用も可能だと思いますが、その場合逆接続は大変危険(爆発の危険アリ)ですので十分確認してください。

## ソフトウェアについて

- [SBC8080データパック](http://www.amy.hi-ho.ne.jp/officetetsu/storage/sbc8080_datapack.zip)の機械語モニター、Tiny BASIC、Grant's BASIC等が動作します。
  - [SBC8080 SUBルーズキット](https://vintagechips.wordpress.com/2018/06/23/sbc8080-sub%E3%83%AB%E3%83%BC%E3%82%BA%E3%82%AD%E3%83%83%E3%83%88/)用にROMを焼く際は、EEPROM 28C256タイプはピンの互換性が無いため、そのままではつかえません。([下駄を自作](https://kuninet.wordpress.com/2018/07/09/sbc8080%e3%83%ab%e3%83%bc%e3%82%ba%e3%82%ad%e3%83%83%e3%83%88%e3%82%92%e7%b5%84%e3%81%bf%e7%ab%8b%e3%81%a6%e3%82%8b/)すればOKですが...)

## ライセンスについて

- [README.md](https://github.com/kuninet/Z80_CPUB/blob/master/README.md)にも書きましたが、この基板に関連するデータ等について MIT License のもとで公開します。[LICENSE.txt](https://github.com/kuninet/Z80_CPUB/blob/master/LICENSE.txt)を参照してください。

## 謝辞

- 本基板を作成するにあたり、いろいろな助言、アイデアをいただきました。ありがとうございます。
  - @vintagechips さま (SBCシリーズ原作)
  - @tendai22plus さま
  - @tomi9tw さま
  - @DAI_2040 さま
  - @mobi1255 さま
  - Twitterで助言頂いた皆々様

## 参考リンク

- KZ80-CPUB Rev.1
  - https://kuninet.wordpress.com/2018/10/18/kz80-cpub-rev-1/
- SBC8080 SUBボードへつなぐZ80 CPUボードの作成
  - https://kuninet.wordpress.com/2018/08/01/sbc8080-sub%e3%83%9c%e3%83%bc%e3%83%89%e3%81%b8%e3%81%a4%e3%81%aa%e3%81%90z80-cpu%e3%83%9c%e3%83%bc%e3%83%89%e3%81%ae%e4%bd%9c%e6%88%90/
- SBC8080 SUBルーズキット
  - https://vintagechips.wordpress.com/2018/06/23/sbc8080-sub%E3%83%AB%E3%83%BC%E3%82%BA%E3%82%AD%E3%83%83%E3%83%88/
- SBC8080 CPUルーズキット
  - https://vintagechips.wordpress.com/2018/06/24/sbc8080-cpu%e3%83%ab%e3%83%bc%e3%82%ba%e3%82%ad%e3%83%83%e3%83%88/
