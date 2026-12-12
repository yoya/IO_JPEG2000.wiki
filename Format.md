[[Home]] > [[JPEG 2000 形式|Format]]

# JPEG 2000 形式

JPEG 2000 のファイル (JP2) とコードストリーム (J2K) の中身がどう並んでいるかを、段階を追って説明します。
はじめての人は「レベル 1」から、形式を知っていて IO_JPEG2000 で読みたい人は「レベル 3」から読んでください。
IO_JPEG2000 での読み方は [[設計|Design]] と [[利用方|Usage]] にあります。

| レベル | 対象 | 内容 |
|---|---|---|
| 1. 入門 | JPEG 2000 の名前を聞いたことがある人 | JPEG 2000 とは何か、全体の形 |
| 2. 基礎 | バイナリを読んでみたい人 | ボックスとマーカーの見分け方、実際のバイト列 |
| 3. 詳細 | パーサを書く・直す人 | ボックスの全一覧 (JP2・JPX)、LBox の特別な値、マーカーの全一覧 (Part 1・2・8・11・15)、主なマーカーセグメントのフィールド、タイルパート、特別な値と決まり |
| 4. 実務 | 実際のファイルを扱う人 | 読む順序、拡張 (JPX など)、落とし穴、安全、有名な脆弱性、道具、うんちく |

例には、IO_JPEG2000 の `test/` にあるファイルを使います。

- `rgb.jp2`: 64x48、RGB 3 成分、各 16 ビット、可逆 (5-3)、タイル 1 個の JP2 (3231 バイト)。
- `rgb.j2k`: `rgb.jp2` のコードストリームだけを取り出したもの (3146 バイト)。
- `tiled.jp2`: 32x32 のタイル 4 個、レイヤ 3、SOP・EPH・TLM・PLT を使った JP2 (6864 バイト)。

# レベル 1: 入門

## JPEG 2000 とは

JPEG 2000 は、JPEG と同じ委員会が作った、ウェーブレット変換を使う画像の圧縮方式です。
同じファイルから解像度や画質を段階的に取り出せること、可逆 (ロスレス) と非可逆の両方を 1 つの方式でできること、大きな画像をタイルに分けて扱えることが特長です。

規格は ITU-T T.800 と、同じ内容の ISO/IEC 15444-1 (Part 1、コア符号化方式) です。ITU-T の今の版は 2024 年 7 月のものです。
デジタルシネマ、医用画像 (DICOM)、地図・衛星画像、PDF の中の画像 (JPXDecode) などで使われています。

ファイルの形は 2 通りあります。

| 形 | 拡張子 | 内容 |
|---|---|---|
| JP2 | `.jp2` | ボックスの列。画像の大きさや色空間を書いたボックスと、コードストリームを入れたボックスを持つ (T.800 の Annex I) |
| コードストリーム | `.j2k`, `.j2c` | マーカーの列だけ。色空間などは持たない (T.800 の Annex A) |

## 全体の形

JP2 は、長さと種類を持つ「ボックス」の列です。中にほかのボックスを入れるボックス (スーパーボックス) もあります。

![JP2 ファイルの全体像](https://raw.githubusercontent.com/wiki/yoya/IO_JPEG2000/images/jp2-overview.svg)

1. jP (シグネチャ): JPEG 2000 のファイルであることを示す 12 バイト。
2. ftyp (ファイルの種類): どの規格に従っているか。
3. jp2h (JP2 ヘッダ): 画像の大きさ (ihdr) と色空間 (colr) など。
4. jp2c (コードストリーム): 圧縮した画像。中は JPEG と似た、0xFF で始まるマーカーの列。

ボックスの形は、MP4 などの ISO ベースメディアファイル形式 ([IO_ISOBMFF の ISOBMFF 形式](https://github.com/yoya/IO_ISOBMFF/wiki/Format)) のボックスとほぼ同じです。ただし JP2 は ISOBMFF の上に作られた形式ではなく、使うボックスは T.800 が決めています。

# レベル 2: 基礎

## ボックスは長さと種類で読む

ボックスは、4 バイトの長さ、4 バイトの種類 (4 文字)、中身の順に並びます。長さは長さ・種類の 8 バイトを含みます。
種類を知らないボックスは、長さの分だけ読み飛ばせます。

## マーカーは 0xFF で始まる

コードストリームのマーカーは 2 バイトで、1 バイト目は 0xFF です。

| マーカー | 名前 | 内容 |
|---|---|---|
| `FF 4F` | SOC | コードストリームの始まり |
| `FF 51` | SIZ | 画像とタイルの大きさ、成分 |
| `FF 52` | COD | 符号化の方法 (既定) |
| `FF 53` | COC | 符号化の方法 (成分ごと) |
| `FF 5C` | QCD | 量子化 (既定) |
| `FF 5D` | QCC | 量子化 (成分ごと) |
| `FF 5E` | RGN | 関心領域 |
| `FF 5F` | POC | プログレッション順の変更 |
| `FF 55` | TLM | タイルパートの長さの一覧 |
| `FF 57` / `FF 58` | PLM / PLT | パケットの長さの一覧 (メインヘッダ / タイルパートヘッダ) |
| `FF 60` / `FF 61` | PPM / PPT | パケットヘッダをまとめたもの |
| `FF 63` | CRG | 成分の位置合わせ |
| `FF 64` | COM | コメント |
| `FF 90` | SOT | タイルパートの始まり |
| `FF 93` | SOD | データの始まり |
| `FF 91` / `FF 92` | SOP / EPH | パケットの始まり / パケットヘッダの終わり (ビットストリームの中) |
| `FF D9` | EOC | コードストリームの終わり |

SOC, SOD, EOC, EPH 以外は、マーカーの後に 2 バイトの長さと中身が続きます。長さは長さ自身の 2 バイトを含みます。ビットストリームの中に置く SOP も、長さ (いつも 4) を持ちます。

## 数はビッグエンディアン

ボックスの長さも、マーカーセグメントの中の数も、上の桁のバイトが先に来ます (ビッグエンディアン)。

## 実際のバイト列

`rgb.jp2` を `xxd` で見ると、先頭はこうなっています。

```
00000000: 0000 000c 6a50 2020 0d0a 870a 0000 0014  ....jP  ........
00000010: 6674 7970 6a70 3220 0000 0000 6a70 3220  ftypjp2 ....jp2 
00000020: 0000 002d 6a70 3268 0000 0016 6968 6472  ...-jp2h....ihdr
00000030: 0000 0030 0000 0040 0003 0f07 0000 0000  ...0...@........
00000040: 000f 636f 6c72 0100 0000 0000 1000 000c  ..colr..........
00000050: 526a 7032 63ff 4fff 5100 2f00 0000 0000  Rjp2c.O.Q./.....
```

- `0000 000c 6a50 2020 0d0a 870a` が 12 バイトのシグネチャボックス (`jP  ` と `0D 0A 87 0A`) です。
- `0000 0014 6674 7970` が 20 バイトの ftyp で、ブランド `jp2 `、版 0、互換 `jp2 ` です。
- `0000 002d 6a70 3268` が 45 バイトの jp2h で、中に 22 バイトの ihdr と 15 バイトの colr があります。
- 77 (0x4d) バイト目の `0000 0c52 6a70 3263` が 3154 バイトの jp2c で、その中身は `ff 4f` (SOC)、`ff 51` (SIZ) と続きます。

## IO_JPEG2000 で見る

`sample/jp2dump.php` は、ボックスの木とコードストリームのマーカーを表示します ([[サンプル一覧|Samples]])。

```
% php sample/jp2dump.php -f rgb.jp2
Box:jP   offset:0 length:12
    Signature:0x0D0A870A
Box:ftyp offset:12 length:20
    BR:jp2  MinV:0 CL:jp2 
Box:jp2h offset:32 length:45
    Box:ihdr offset:40 length:22
        HEIGHT:48 WIDTH:64 NC:3 BPC:15(16) C:7 UnkC:0 IPR:0
    Box:colr offset:62 length:15
        METH:1 PREC:0 APPROX:0 EnumCS:16(sRGB)
Box:jp2c offset:77 length:3154
    SOC(0xFF4F) offset:85
    SIZ(0xFF51) offset:87 length:47
        Rsiz:0x0000 Xsiz:64 Ysiz:48 XOsiz:0 YOsiz:0
        XTsiz:64 YTsiz:48 XTOsiz:0 YTOsiz:0 Csiz:3
        [0] depth:16 unsigned XRsiz:1 YRsiz:1
        [1] depth:16 unsigned XRsiz:1 YRsiz:1
        [2] depth:16 unsigned XRsiz:1 YRsiz:1
    COD(0xFF52) offset:136 length:12
        Scod:0 (precincts:0 SOP:0 EPH:0) Progression:LRCP Layers:1 MCT:1
        Levels:5 CodeBlock:64x64 CodeBlockStyle:0x00 Transformation:1 (5-3 reversible)
    QCD(0xFF5C) offset:150 length:19
        Style:0 (none) GuardBits:2
        StepSizes(exponent): 16 17 17 18 17 17 18 17 17 18 17 17 18 17 17 18
    COM(0xFF64) offset:171 length:37
        Rcom:1 Created by OpenJPEG version 2.5.4
    Tile-part offset:210
        SOT(0xFF90) offset:210 length:10
            Isot:0 Psot:3019 TPsot:0 TNsot:1
        SOD(0xFF93) offset:222
        (bitstream 3005 bytes)
    EOC(0xFFD9)
```

`rgb.j2k` のようなコードストリームだけのファイルも、同じスクリプトで読めます (先頭が SOC と SIZ なら、コードストリームとして読みます)。

# レベル 3: 詳細

## ボックス

![ボックスのバイト配置と ihdr・colr の中身](https://raw.githubusercontent.com/wiki/yoya/IO_JPEG2000/images/jp2-box.svg)

| 位置 | 大きさ | 内容 | IO_JPEG2000_Box |
|---|---|---|---|
| 0 | 4 | LBox: ボックス全体の長さ。0 ならファイルの終わりまで、1 なら XLBox を使う。2〜7 は予約 | `length`, `lboxZero` |
| 4 | 4 | TBox: 種類 (4 文字。空白も含む) | `type` |
| 8 | 8 | XLBox: LBox が 1 のときだけある 8 バイトの長さ | `headerLength` が 16 になる |
| 8 か 16 | 残り | 中身 | `data`、解釈したものは `fields`、スーパーボックスなら `boxes` |

![LBox の特別な値](https://raw.githubusercontent.com/wiki/yoya/IO_JPEG2000/images/jp2-lbox.svg)

- LBox が 0 のボックスは、ファイルの最後のボックスです。それがスーパーボックスの中にあれば、外のスーパーボックスの LBox も 0 にします。
- LBox が 1 なら、TBox の後の 8 バイト (XLBox) が本当の長さです。4 GB を超えなくても使えます。
- TBox は 4 バイトのビッグエンディアンの整数で、ISO/IEC 646 の文字として読んだものを名前にしています。仕様は空白を `\040` と書きます (`jP\040\040`)。

`tests/data/xlbox.jp2` は ftyp と jp2h に XLBox、jp2c に LBox 0 を使っています。

```
% php sample/jp2dump.php -f tests/data/xlbox.jp2 | grep Box:
Box:jP   offset:0 length:12
Box:ftyp offset:12 length:28 (XLBox)
Box:jp2h offset:40 length:53 (XLBox)
    Box:ihdr offset:56 length:22
    Box:colr offset:78 length:15
Box:jp2c offset:93 length:114 (LBox:0)
```

JP2 (T.800 の Annex I) が決めているボックスです。字下げはスーパーボックスの中にあることを表します。

| 種類 | 名前 | 必須 | 内容 |
|---|---|---|---|
| `jP  ` | シグネチャ | 必須 | 中身は `0D 0A 87 0A`。ファイルの先頭に 1 個だけ置く (下の「うんちく」) |
| `ftyp` | ファイルの種類 | 必須 | ブランド、版、互換の一覧。シグネチャの直後に 1 個だけ置く |
| `jp2h` | JP2 ヘッダ (スーパーボックス) | 必須 | 下の ihdr〜res を入れる。ftyp より後、jp2c より前に 1 個だけ。最初の子は ihdr |
| ・`ihdr` | 画像ヘッダ | 必須 | 大きさ、成分の数、ビット数 |
| ・`bpcc` | 成分ごとのビット数 | | ihdr の BPC が 0xFF のとき |
| ・`colr` | 色の指定 | 必須 | 列挙型の色空間か ICC プロファイル |
| ・`pclr` | パレット | | |
| ・`cmap` | 成分の対応 | | パレットと成分の対応 |
| ・`cdef` | チャンネルの定義 | | 色か不透明度か |
| ・`res ` | 解像度 (スーパーボックス) | | `resc` (撮影時)、`resd` (表示の既定) |
| `jp2c` | コードストリーム | 必須 | |
| `jp2i` | 知的財産権の情報 | | |
| `xml ` | XML | | |
| `uuid` | ベンダーの情報 | | 16 バイトの UUID とデータ |
| `uinf` | UUID の情報 (スーパーボックス) | | `ulst` (UUID の一覧)、`url ` |

この表にない TBox の値は、すべて ISO の予約です。IO_JPEG2000 はこの表のボックスのうち `jp2i` と `jp2c` 以外の中身を `fields` に直し (`jp2c` はコードストリームとして読む)、`jp2i` はバイト列のまま持ちます。

### JPX (Part 2) で増えるボックス

T.801 (Part 2) の M.11 が、JP2 のボックスに加えて次のものを決めています。JP2 のボックスもそのまま使えます。

| 種類 | 名前 | スーパーボックス | 内容 | IO_JPEG2000 |
|---|---|---|---|---|
| `rreq` | Reader Requirements | | 読むのに要る機能の一覧 | バイト列 |
| `jpch` | Codestream Header | ○ | コードストリーム 1 個ごとの ihdr, bpcc, pclr, cmap など | 子を読む |
| `jplh` | Compositing Layer Header | ○ | 合成レイヤ 1 個ごとの色 (cgrp)、opct, creg, res など | 子を読む |
| `cgrp` | Colour Group | ○ | colr をまとめる | 子を読む |
| `opct` | Opacity | | 不透明度の持ち方 | バイト列 |
| `creg` | Codestream Registration | | 複数のコードストリームの位置合わせ | バイト列 |
| `dtbl` | Data Reference | | 外のファイルへの参照 (url の一覧) | バイト列 |
| `ftbl` | Fragment Table | ○ | 分けて置いたコードストリームの断片の表 (flst) | 子を読む |
| `flst` | Fragment List | | 断片の位置と長さ | バイト列 |
| `cref` | Cross-Reference | | 別の場所のボックスを参照する | バイト列 |
| `mdat` | Media Data | | 断片の置き場 | バイト列 |
| `comp` | Composition | ○ | 合成レイヤの重ね方 (copt, inst) | バイト列 (スーパーボックスとして読まない) |
| `copt` | Composition Options | | 合成の全体の大きさなど | バイト列 |
| `inst` | Instruction Set | | 合成の手順 | バイト列 |
| `asoc` | Association | ○ | メタデータを nlst, lbl などでまとめる | 子を読む |
| `nlst` | Number List | | asoc がどのコードストリーム・レイヤに関わるか | バイト列 |
| `lbl ` | Label | | 文字のラベル | バイト列 |
| `bfil` | Binary Filter | | 圧縮・暗号化したデータ | バイト列 |
| `drep` | Desired Reproductions | ○ | 望む再現のための変換 | バイト列 (スーパーボックスとして読まない) |
| `gtso` | Graphics Technology Standard Output | | 印刷・校正向けの出力の指定 | バイト列 |
| `roid` | ROI Description | | 関心領域の説明 | バイト列 |
| `chck` | Digital Signature | | ファイルの一部のチェックサムや電子署名 | バイト列 |
| `mp7b` | MPEG-7 Binary | | MPEG-7 (BiM) のメタデータ | バイト列 |
| `free` | Free | | 使っていない領域 | バイト列 |

JPX では、colr の METH に 3 (どの ICC プロファイルでもよい) と 4 (ベンダー独自の色) が増え、PREC と APPROX が意味を持ちます。ftyp のブランドと互換の一覧には `jpx ` を入れ、JPX の基本機能 (baseline) だけで正しく表示できるファイルは互換の一覧に `jpxb` も入れます。JP2 ヘッダボックスは、JPX では jp2c の後ろにも置けます (いつも最上位)。

ftyp:

| 位置 | 大きさ | 内容 | IO_JPEG2000 の `fields` |
|---|---|---|---|
| 0 | 4 | ブランド (JP2 は `jp2 `) | `BR` |
| 4 | 4 | 版 (0) | `MinV` |
| 8 | 4 × n | 互換のブランドの一覧 | `CL` |

ihdr:

| 位置 | 大きさ | 内容 | `fields` |
|---|---|---|---|
| 0 | 4 | 高さ | `HEIGHT` |
| 4 | 4 | 幅 | `WIDTH` |
| 8 | 2 | 成分の数 | `NC` |
| 10 | 1 | ビット数 (下位 7 ビット + 1、最上位ビットは符号付き。0xFF は成分ごとに違う) | `BPC` |
| 11 | 1 | 圧縮方式 (7) | `C` |
| 12 | 1 | 色空間が不明なら 1 | `UnkC` |
| 13 | 1 | 知的財産権の情報があれば 1 | `IPR` |

colr:

| 位置 | 大きさ | 内容 | `fields` |
|---|---|---|---|
| 0 | 1 | 方式 (1: 列挙型, 2: 制限付きの ICC) | `METH` |
| 1 | 1 | 優先度 (0) | `PREC` |
| 2 | 1 | 近似の度合い (0) | `APPROX` |
| 3 | 4 | METH 1 のとき: 色空間 (16: sRGB, 17: グレー, 18: sYCC) | `EnumCS` |
| 3 | 残り | METH 2 のとき: ICC プロファイル ([IO_ICC の ICC プロファイル形式](https://github.com/yoya/IO_ICC/wiki/Format)) | `ICC` |

## コードストリーム

コードストリームは、メインヘッダ、1 個以上のタイルパート、EOC の順に並びます。

- メインヘッダ: SOC の後に SIZ を置き、COD と QCD を必ず持ちます。
- タイルパート: 画像をタイルに分けて符号化し、タイルのデータを 1 個以上のタイルパートに分けて並べます。

IO_JPEG2000 では、メインヘッダのマーカーを `mainHeader`、タイルパートを `tileParts` に持ちます。各マーカーは `marker`, `name`, `offset`, `data` (長さを除いた中身), `fields` の配列です ([[設計|Design]] の「コードストリーム」)。

## マーカーの全一覧

![JPEG 2000 のマーカーの割り当て](https://raw.githubusercontent.com/wiki/yoya/IO_JPEG2000/images/jp2-marker-map.svg)

「メイン」「タイルパート」は、そのヘッダに置けるか (T.800 表 A.2)。長さの列の「無し」は、マーカーの後に長さのフィールドが無いものです。

| マーカー | 名前 | 規格 | 長さ | メイン | タイルパート | 内容 | IO_JPEG2000 |
|---|---|---|---|---|---|---|---|
| `FF 30`〜`FF 3F` | (予約) | Part 1 | 無し | | | 将来の拡張用。デコーダは読み飛ばす | 長さ無しとして読み飛ばす |
| `FF 4F` | SOC | Part 1 | 無し | 必須 (先頭) | 不可 | コードストリームの始まり | 読む |
| `FF 50` | CAP | T.800 2019 年版, Part 15 | 有り | | | 拡張の機能 (Part 15 の HT など) | 値に直す |
| `FF 51` | SIZ | Part 1 | 有り | 必須 (SOC の直後) | 不可 | 画像・タイルの大きさ、成分 | 値に直す |
| `FF 52` | COD | Part 1 | 有り | 必須 | 任意 | 符号化の方法 (既定) | 値に直す |
| `FF 53` | COC | Part 1 | 有り | 任意 | 任意 | 符号化の方法 (成分ごと) | 値に直す |
| `FF 55` | TLM | Part 1 | 有り | 任意 | 不可 | タイルパートの長さの一覧 | 値に直す |
| `FF 57` | PLM | Part 1 | 有り | 任意 | 不可 | パケットの長さ (メインヘッダ) | バイト列 |
| `FF 58` | PLT | Part 1 | 有り | 不可 | 任意 | パケットの長さ (タイルパートヘッダ) | バイト列 |
| `FF 59` | CPF | Part 15 | 有り | | | 対応するプロファイル | 名前だけ、バイト列 |
| `FF 5A` | QPD | Part 2 | 有り | 任意 | 任意 | 量子化 (プリシンクトごと、既定) | 名前無し (`0xFF5A`)、バイト列 |
| `FF 5B` | QPC | Part 2 | 有り | 任意 | 任意 | 量子化 (プリシンクトごと、成分) | 名前無し、バイト列 |
| `FF 5C` | QCD | Part 1 | 有り | 必須 | 任意 | 量子化 (既定) | 値に直す |
| `FF 5D` | QCC | Part 1 | 有り | 任意 | 任意 | 量子化 (成分ごと) | 値に直す |
| `FF 5E` | RGN | Part 1 | 有り | 任意 | 任意 | 関心領域 (ROI) のシフト | 値に直す |
| `FF 5F` | POC | Part 1 | 有り | 任意 | 任意 | プログレッション順の変更 | 値に直す |
| `FF 60` | PPM | Part 1 | 有り | 任意 | 不可 | パケットヘッダをまとめたもの (メインヘッダ) | バイト列 |
| `FF 61` | PPT | Part 1 | 有り | 不可 | 任意 | パケットヘッダをまとめたもの (タイルパートヘッダ) | バイト列 |
| `FF 63` | CRG | Part 1 | 有り | 任意 | 不可 | 成分の位置合わせ | 値に直す |
| `FF 64` | COM | Part 1 | 有り | 任意 | 任意 | コメント | 値に直す |
| `FF 65` | SEC | Part 8 (JPSEC) | | | | JPSEC (セキュリティ) のマーカー | 名前無し。長さがあるものとして読み飛ばす |
| `FF 66`〜`FF 69` | EPB, ESD, EPC, RED | Part 11 (JPWL) | | | | JPWL (無線向けの誤り耐性) のマーカー | 名前無し。長さがあるものとして読み飛ばす |
| `FF 70` | DCO | Part 2 | 有り | 任意 | 任意 | 成分ごとの DC オフセット | 名前無し、バイト列 |
| `FF 71` | VMS | Part 2 | 有り | 任意 | 任意 | 視覚マスキング | 名前無し、バイト列 |
| `FF 72` | DFS | Part 2 | 有り | 任意 | 任意 | 間引きの係数の形 | 名前だけ、バイト列 |
| `FF 73` | ADS | Part 2 | 有り | 任意 | 任意 | 任意の分解の形 | 名前だけ、バイト列 |
| `FF 74` | MCT | Part 2 | 有り | 任意 | 任意 | 成分の変換の定義 | 名前だけ、バイト列 |
| `FF 75` | MCC | Part 2 | 有り | 任意 | 任意 | 成分の変換のまとまり | 名前だけ、バイト列 |
| `FF 76` | NLT | Part 2 | 有り | 任意 | 任意 | 非線形の点変換 | 名前だけ、バイト列 |
| `FF 77` | MCO | Part 2 | 有り | 任意 | 任意 | 成分の変換の順序 | 名前だけ、バイト列 |
| `FF 78` | CBD | Part 2 | 有り | 任意 | 任意 | 成分のビット数 | 名前だけ、バイト列 |
| `FF 79` | ATK | Part 2 | 有り | 任意 | 任意 | 任意のウェーブレットのカーネル | 名前だけ、バイト列 |
| `FF 90` | SOT | Part 1 | 有り | 不可 | 必須 (先頭) | タイルパートの始まり | 値に直す |
| `FF 91` | SOP | Part 1 | 有り (4) | 不可 | 不可 (ビットストリームの中) | パケットの始まりと通し番号 | ビットストリームの一部 |
| `FF 92` | EPH | Part 1 | 無し | PPM の中 | PPT の中かビットストリームの中 | パケットヘッダの終わり | ビットストリームの一部 |
| `FF 93` | SOD | Part 1 | 無し | 不可 | 必須 (最後) | ビットストリームの始まり | 読む |
| `FF 94` | INSEC | Part 8 (JPSEC) | | | | JPSEC のマーカー (ビットストリームの中) | ビットストリームの一部 |
| `FF D9` | EOC | Part 1 | 無し | | | コードストリームの終わり | 読む |

- Part 2 の番号は T.801 (2002) の表、CAP と CPF、Part 8・Part 11 の番号は OpenJPEG の `j2k.h` で確かめました。CAP は T.800 の 2019 年版と Part 15 に、CPF は Part 15 にあります。
- 知らないマーカーセグメントは、長さで読み飛ばす決まりです (T.800 A.1)。IO_JPEG2000 も、名前の無いマーカーを `0xFF5A` のように出して長さで読み飛ばします。
- `FF 00`, `FF 01`, `FF C0`〜`FF DF`, `FF FE` は T.81、`FF F0`〜`FF F6` は T.84、`FF F7`, `FF F8` は T.87 の定義で、JPEG 2000 では使いません (EOC だけは T.81 の EOI と同じ `FF D9`)。

## SIZ (画像とタイルの大きさ)

以下の位置は、長さのフィールドの直後を 0 とします。

| 位置 | 大きさ | 内容 | `fields` |
|---|---|---|---|
| 0 | 2 | 機能 (0: Part 1 だけ, 1: Profile 0, 2: Profile 1。Part 2 以降で追加) | `Rsiz` |
| 2 | 4 | 参照格子の幅 | `Xsiz` |
| 6 | 4 | 参照格子の高さ | `Ysiz` |
| 10 | 4 | 画像の左上の位置 (横) | `XOsiz` |
| 14 | 4 | 画像の左上の位置 (縦) | `YOsiz` |
| 18 | 4 | タイルの幅 | `XTsiz` |
| 22 | 4 | タイルの高さ | `YTsiz` |
| 26 | 4 | 最初のタイルの左上 (横) | `XTOsiz` |
| 30 | 4 | 最初のタイルの左上 (縦) | `YTOsiz` |
| 34 | 2 | 成分の数 | `Csiz` |
| 36 | 3 × Csiz | 成分ごとに、ビット数 (Ssiz: 下位 7 ビット + 1、最上位ビットは符号付き)、横・縦の間引き (XRsiz, YRsiz) | `Components` |

画像の大きさは Xsiz − XOsiz と Ysiz − YOsiz です。タイルの数は、横が ⌈(Xsiz − XTOsiz) / XTsiz⌉、縦も同じように求めます。

## COD (符号化の方法)

| 位置 | 大きさ | 内容 | `fields` |
|---|---|---|---|
| 0 | 1 | Scod (bit 0: プリシンクトの大きさを指定, bit 1: SOP を使う, bit 2: EPH を使う) | `Scod` |
| 1 | 1 | プログレッション順 (0: LRCP, 1: RLCP, 2: RPCL, 3: PCRL, 4: CPRL) | `ProgressionOrder` |
| 2 | 2 | レイヤの数 | `Layers` |
| 4 | 1 | 成分の変換 (0: 無し, 1: 成分 0〜2 に色変換) | `MCT` |
| 5 | 1 | ウェーブレットの分解レベルの数 | `Levels` |
| 6 | 1 | コードブロックの幅 (2^(値+2)) | `xcb` |
| 7 | 1 | コードブロックの高さ (2^(値+2)) | `ycb` |
| 8 | 1 | コードブロックの符号化の方法 (ビットごとのフラグ) | `CodeBlockStyle` |
| 9 | 1 | ウェーブレット (0: 9-7 非可逆, 1: 5-3 可逆) | `Transformation` |
| 10 | 分解レベル + 1 | Scod の bit 0 のときだけ、解像度ごとのプリシンクトの大きさ (4 ビットずつ) | `PrecinctSizes` |

プログレッション順の L はレイヤ (画質)、R は解像度、C は成分、P は位置 (プリシンクト) で、左のものほど外側の繰り返しです。
LRCP なら画質の順、RLCP や RPCL なら解像度の順にデータが並ぶので、ファイルの前の部分だけで粗い画像や小さい画像を作れます。

![プログレッション順のループ](https://raw.githubusercontent.com/wiki/yoya/IO_JPEG2000/images/jp2-progression.svg)

## QCD (量子化)

| 位置 | 大きさ | 内容 | `fields` |
|---|---|---|---|
| 0 | 1 | 上位 3 ビット: ガードビットの数、下位 5 ビット: 方式 (0: 量子化なし, 1: スカラー導出, 2: スカラー明示) | `GuardBits`, `Style` |
| 1 | 残り | サブバンドごとのステップサイズ。方式 0 は 1 バイト (上位 5 ビットが指数)、方式 1・2 は 2 バイト (指数 5 ビットと仮数 11 ビット) | `StepSizes` |

## SOT とタイルパート

![タイルパートと SOT マーカーセグメント](https://raw.githubusercontent.com/wiki/yoya/IO_JPEG2000/images/jp2-tilepart.svg)

| 位置 | 大きさ | 内容 | `fields` |
|---|---|---|---|
| 0 | 2 | タイルの番号 | `Isot` |
| 2 | 4 | SOT の先頭からタイルパートの終わりまでの長さ (0 なら最後のタイルパートで EOC まで) | `Psot` |
| 6 | 1 | そのタイルの中でのタイルパートの番号 (0 から) | `TPsot` |
| 7 | 1 | そのタイルのタイルパートの数 (0 なら不明) | `TNsot` |

SOT の後、SOD までがタイルパートのヘッダで、COD, COC, QCD, QCC, RGN, POC, PLT, PPT, COM を置けます。SOD の後がビットストリーム (パケットの列) です。
JPEG と違い、ビットストリームの終わりはマーカーを探さずに Psot で決めます。

`tiled.jp2` は 4 個のタイルを 3 個ずつのタイルパートに分けているので、タイルパートは 12 個あります。メインヘッダには TLM、各タイルパートには PLT が入っています。

```
% php sample/jp2dump.php -f tiled.jp2 | grep -E "TLM|Tile-part|SOT|PLT" | head -7
    TLM(0xFF55) offset:172 length:64
    Tile-part offset:260
        SOT(0xFF90) offset:260 length:10
        PLT(0xFF58) offset:272 length:12
    Tile-part offset:773
        SOT(0xFF90) offset:773 length:10
        PLT(0xFF58) offset:785 length:15
```

## COM (コメント)

| 位置 | 大きさ | 内容 | `fields` |
|---|---|---|---|
| 0 | 2 | 0: バイナリ, 1: ISO/IEC 8859-15 (Latin) の文字列 | `Rcom` |
| 2 | 残り | コメント | `Ccom` |

## 特別な値と決まり

T.800 の Annex A と Annex I から、特別な意味を持つ値や決まりを集めました。

| 場所 | 値・決まり | 意味 |
|---|---|---|
| シグネチャボックス | `00 00 00 0C 6A 50 20 20 0D 0A 87 0A` | 12 バイトの固定の列。ファイルの先頭に 1 個 |
| LBox | 0 / 1 / 2〜7 | ファイルの終わりまで / XLBox を使う / 予約 |
| ftyp の MinV | 0 | 0 でなければならないが、読む側は 0 でなくても読み続ける |
| ftyp の BR | `jp2 ` | メジャーバージョンに当たる。互換のない変更では別の値にする |
| ftyp の CL | `J2P0`, `J2P1` | 最初のコードストリームが Profile 0 / Profile 1 の制限に従う |
| ihdr の BPC、SIZ の Ssiz | 最上位ビット / 下位 7 ビット + 1 | 符号付きか / ビット数 (1〜38)。BPC の 0xFF は成分ごとに違う (bpcc を見る) |
| ihdr の C | 7 | 圧縮方式は JPEG 2000 だけ |
| colr の METH | 1, 2 以外 | JP2 の読み手は、その colr を丸ごと無視する |
| colr の PREC, APPROX | 0 | JP2 では 0 にし、読む側は値を見ない |
| cdef の Typ | 0 / 1 / 2 / 65535 | 色 / 不透明度 / 乗算済みの不透明度 / 不明 |
| cdef の Asoc | 0 / 65535 | 画像全体に関わる / どの色にも関わらない |
| SIZ の Csiz | 1〜16384 | 成分の数。RGN などの成分番号は Csiz が 257 未満なら 1 バイト、それ以上なら 2 バイト |
| SIZ の XRsiz, YRsiz | 1〜255 | 間引きの間隔 |
| SIZ の Rsiz | 0 / 1 / 2 | Part 1 だけ / Profile 0 / Profile 1 (2002 年版の値) |
| COD のレイヤの数 | 1〜65535 | |
| COD の分解レベル | 0〜32 | 0 はウェーブレット変換をしない |
| COD の xcb, ycb | 値 + 2 が指数、xcb + ycb ≤ 12 | コードブロックは 4〜1024、面積は 4096 まで |
| COD の Scod bit 0 が 0 | PPx = PPy = 15 | プリシンクトの大きさは 2^15 × 2^15 |
| QCD のガードビット | 0〜7 | Sqcd の上位 3 ビット |
| RGN の Srgn | 0 | 暗黙の ROI (maxshift) だけ。ほかは予約 |
| SOT の Isot | 0〜65534 | タイルの番号 |
| SOT の Psot | 0、または 14 以上 | 0 は最後のタイルパートで EOC まで。14 は SOT (12) と SOD (2) だけの最小 |
| SOT の TPsot / TNsot | 0〜254 / 0〜255 | TNsot の 0 は「数はこのヘッダでは分からない」 |
| SOP の Nsop | 0〜65535 | タイルの中のパケットの通し番号。65535 の次は 0 |
| COM の Rcom | 0 / 1 | バイナリ / ISO/IEC 8859-15 の文字 |
| 割り当ての無いビット (`x`) | 0 | 書く側は 0、読む側は無視する |
| PPM と PPT | どちらか一方 | 両方は使えない。パケットヘッダをビットストリームに置かないならどちらかが要る |
| ビットストリームの中の `FF` | 次のバイトは 0x8F 以下 | パケットヘッダは 0xFF の次のバイトの最上位ビットに 0 を詰める (ビットスタッフィング)。パケットヘッダの最後のバイトは 0xFF にしない |
| ヘッダの並び | SOC → SIZ → … / SOT → … → SOD | 区切りと SIZ の位置は決まり、そのほかのマーカーセグメントの順は自由 |

Profile 0 (Rsiz = 1) は、タイルを 128 × 128 か画像全体 1 個にし、コードブロックを 32 × 32 か 64 × 64 にし、PPM・PPT を使わず、COD などをメインヘッダだけに置く、などの制限を持ちます (T.800 表 A.45)。

# レベル 4: 実務

## 仕様どおりの読み方

1. 先頭 12 バイトがシグネチャボックスか、先頭が SOC (`FF 4F`) かで、JP2 かコードストリームかを決める。
2. JP2 なら、ボックスを長さで読み進め、jp2h の ihdr と colr、jp2c を探す。jp2h は jp2c より前にある。
3. コードストリームでは、SOC、SIZ、メインヘッダの残りを読み、SOT ごとに Psot の長さでタイルパートを読む。
4. 画素を得るには、パケットのヘッダとコードブロックを復号し、逆量子化、逆ウェーブレット変換、成分の逆変換を行う。

IO_JPEG2000 は 1〜3 までを行い、4 の復号はしません。

## Part 2 (JPX) などの拡張

| 部 | 名前 | 主な追加 |
|---|---|---|
| Part 1 | コア (T.800) | JP2、コードストリーム |
| Part 2 | 拡張 (T.801) | JPX (`.jpf`)。複数のコードストリーム、ラベル、色の指定の追加、MCT などのマーカー |
| Part 3 | Motion JPEG 2000 | 動画 |
| Part 15 | HTJ2K (T.814) | 速い符号化方式。CAP マーカーで示す |

JPX のファイルは、ftyp のブランドが `jpx ` で、互換の一覧に `jp2 ` があれば JP2 として読めます。
IO_JPEG2000 は JPX のボックスを読み書きしますが、複数のコードストリームは解釈しません。CAP 以外の Part 2・Part 15 のマーカーは名前だけを表示します。

## よくある落とし穴

- 色空間: コードストリームだけ (`.j2k`) では色空間が分かりません。成分の数から推測することになります。
- ICC の制限: JP2 の colr の METH 2 に入れられる ICC プロファイルは、グレーか 3 成分の行列・TRC 型に限られます。それ以外は JPX の METH 3 を使います。
- 成分の変換: COD の MCT が 1 なら、成分 0〜2 は RGB から変換されています (可逆なら RCT、非可逆なら ICT)。
- ビット数: 16 ビットや符号付きの成分があります。8 ビットだと決めて読まないようにします。
- LBox 0: 最後のボックス (多くは jp2c) は長さ 0 で「ファイルの終わりまで」と書かれることがあります。
- TLM の長さ: タイルパートの長さを変えたら、TLM の値も直す必要があります。

## 安全

JPEG 2000 を読むプログラムでは、次の点に気を付けます。

- 大きさの検査: 幅・高さは最大 2^32 − 1、成分の数は最大 16384、タイルの数も大きくなれます。メモリを取る前に上限を確かめます。
- 長さの検査: ボックスの LBox・XLBox、マーカーセグメントの長さ、Psot がファイルや親のボックスを越えないかを確かめます。
- 入れ子の深さ: スーパーボックスの入れ子が深すぎないかを確かめます。
- 値の組み合わせ: 分解レベルの数とタイルの大きさ、コードブロックの大きさ (xcb + ycb は 12 まで)、成分の番号が SIZ と合っているかを確かめます。

## 有名な脆弱性

JPEG 2000 は PDF の中の画像 (JPXDecode) としても読まれるので、PDF の表示ソフトも攻撃の経路になります。

| CVE | 対象 | 中身 |
|---|---|---|
| CVE-2016-8332 | OpenJPEG 2.1.1 | 細工した画像でバッファオーバーフローが起き、任意のコードを実行される。OpenJPEG を使う PDF の表示ソフトが攻撃の経路になる |
| CVE-2016-7163 | OpenJPEG | `pi.c` の `opj_pi_create_decode` の整数オーバーフロー。細工した JP2 で範囲外の読み書きになる |

## 道具

| 道具 | 使い方 |
|---|---|
| `opj_dump -i file.jp2` | OpenJPEG でメインヘッダとタイルの情報を出す |
| `opj_compress -i in.png -o out.jp2` | OpenJPEG で JP2 を作る (`-t 32,32` でタイル、`-r 20` で圧縮率など) |
| `opj_decompress -i in.jp2 -o out.png` | OpenJPEG で復号する |
| `xxd file.jp2` | バイト列をそのまま見る |
| `php sample/jp2dump.php -f file.jp2` | IO_JPEG2000 でボックスとマーカーを出す (`-h` で 16 進ダンプ付き) |
| `php sample/jp2info.php file.jp2` | IO_JPEG2000 で大きさ、色空間、タイル、分解レベルなどの要約を出す |

## IO_JPEG2000 でどこまで読めるか

- JP2 (と JPX) のボックスの木と、コードストリームのマーカー・タイルパートを読みます。
- 中身を解釈するボックスは jP, ftyp, ihdr, bpcc, colr, pclr, cmap, cdef, resc, resd, xml, uuid, ulst, url、マーカーは SIZ, COD, COC, QCD, QCC, RGN, POC, TLM, CRG, COM, SOT, CAP です。
- スーパーボックスとして子を読むのは jp2h, res, uinf, jpch, jplh, cgrp, ftbl, asoc です。JPX の comp と drep もスーパーボックスですが、IO_JPEG2000 はバイト列のまま持ちます。
- マーカーの名前の表には、Part 2 の DCO, VMS, QPD, QPC と、Part 8・Part 11 のマーカーがありません。どれも `0xFF70` のような番号で出し、長さで読み飛ばします。
- 画素の復号・符号化はしません。
- 何も変えなければ、元と同じバイト列に書き戻せます。

そのほかの制限は [[設計|Design]] の「既知の制限」にあります。

## 画像が 5 × 3 でも第 3 成分は 3 × 2

tests/data の `full.jp2` の SIZ では、参照格子の原点が (0, 0)、終端が (5, 3) です。第 3 成分の 3 バイトは `87 02 02` で、`0x87` の最上位ビットが符号付きを表し、下位 7 ビットの値 7 に 1 を足して精度は 8 ビットです。後の `02 02` は横・縦の間引きの間隔 (XRsiz, YRsiz) です。

原点が 0 なので、第 3 成分の大きさは `ceil(5/2) × ceil(3/2) = 3 × 2` です。原点が 0 でなければ、各軸で `ceil(終端/間隔) − ceil(原点/間隔)` を使います。画像の幅を間隔で割るだけの式では、格子の位相が消えてしまいます。同じ SIZ のタイルの大きさ 3 × 3 は参照格子の上の大きさで、成分ごとのサンプル数とは別です。

[テストデータ生成コード](https://github.com/yoya/IO_JPEG2000/blob/master/tests/data/make.php) · [テストの期待値](https://github.com/yoya/IO_JPEG2000/blob/master/tests/run.php)

## うんちく

- シグネチャの `0D 0A 87 0A` は、転送の事故を見つけるための並びです。CR LF は改行の変換を、最後の LF は逆向きの変換を、`0x87` は最上位ビットを落とす 7 ビットの転送を見つけます (T.800 I.5.1)。PNG のシグネチャ `89 50 4E 47 0D 0A 1A 0A` も同じ考えで、PNG はさらに `1A` (MS-DOS の EOF) を入れています。
- コードストリームのマーカーは、JPEG (T.81) と同じ「0xFF + 1 バイト」の作りで、番号の空間も共有しています。JPEG が使う番号は JPEG 2000 では予約にし、EOC だけは JPEG の EOI と同じ `FF D9` です。
- ビットストリームの中では 0xFF の後に 0x8F 以下のバイトしか来ないので、0x8F を超えればマーカーとして見分けられます (T.800 C.3.4)。ビットストリームの後に来る SOT (`FF 90`)、SOP (`FF 91`)、EOC (`FF D9`) はどれもこの範囲です。
- T.800 と T.801 の最初の版は、どちらも 2002 年 8 月 29 日に ITU-T で承認されました。
- ftyp の BR はメジャーバージョンの役で、互換のない変更をするときは別のブランドにする、と T.800 は決めています。JPX の `jpx ` がその例で、互換の一覧に `jp2 ` を入れれば JP2 の読み手にも読ませられます。

## 仕様

- [ITU-T T.800](https://www.itu.int/rec/T-REC-T.800) (Part 1。ISO/IEC 15444-1)
- [ITU-T T.801](https://www.itu.int/rec/T-REC-T.801) (Part 2。ISO/IEC 15444-2)
- [ITU-T T.800 (08/2002)](https://www.itu.int/rec/T-REC-T.800-200208-S) と [T.801 (08/2002)](https://www.itu.int/rec/T-REC-T.801-200208-S) (Annex A のマーカー、Annex I と M.11 のボックス。この頁の表の元)
- [ITU-T T.800 (06/2019) の目次](https://www.itu.int/dms_pubrec/itu-t/rec/t/T-REC-T.800-201906-S!!TOC-HTM-E.htm) (CAP マーカー)
- [OpenJPEG](https://www.openjpeg.org/) (オープンソースの実装) と [j2k.h](https://github.com/uclouvain/openjpeg/blob/master/src/lib/openjp2/j2k.h) (CAP, CPF, Part 8・Part 11 のマーカーの番号)
- [CVE-2016-8332](https://www.cve.org/CVERecord?id=CVE-2016-8332)、[CVE-2016-7163](https://www.cve.org/CVERecord?id=CVE-2016-7163) (OpenJPEG)
- [PNG 1.2 の Rationale](http://www.libpng.org/pub/png/spec/1.2/PNG-Rationale.html) (PNG のシグネチャの考え方)
