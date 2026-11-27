[[Home]] > [[サンプル一覧|Samples]]

# サンプル一覧

`sample/` にあるスクリプトです。composer で入れた場合は `vendor/yoya/io_jpeg2000/sample/` にあります。
ファイルを出力するものは、結果を標準出力に書くのでリダイレクトして使います。
例は IO_JPEG2000 のディレクトリで、`test/` のファイルを使って動かしたものです。`sRGB.icc` は 588 バイトの sRGB のプロファイルです。

| スクリプト | 使い方 | 内容 |
|---|---|---|
| `jp2dump.php` | `-f <file> [-h] [-v]` | ボックスとマーカーを表示する。`-h` で中身の 16 進ダンプも、`-v` で xml ボックスの中身も |
| `jp2info.php` | `<file>` | 要約を表示する |
| `jp2colr.php` | `-f <jp2> (-i <icc> \| -e <enumcs>)` | 色空間を ICC プロファイルか列挙型に差し替えた JP2 を出力する |
| `jp2extract.php` | `-f <jp2> (-c \| -i)` | コードストリームか ICC プロファイルを出力する |
| `jp2wrap.php` | `-f <j2k> [-i <icc>] [-a]` | コードストリームを JP2 に包んで出力する |
| `jp2comment.php` | `-f <file> [-d] [-a <text>]` | コメントの一覧。`-d` で消し、`-a` で足したファイルを出力する |
| `jp2rebuild.php` | `<file>` | parse して、そのまま build したファイルを出力する |

どれも JP2 と生のコードストリーム (J2K) の両方を受け付けます (jp2colr.php と jp2extract.php の `-i` は JP2 のみ)。

## jp2dump.php

```
% php sample/jp2dump.php -f test/rgb.jp2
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
(omit)
```

ボックスは位置 (`offset`) とヘッダを含む長さ (`length`)、マーカーは位置と長さ (マーカーの 2 バイトを除き、長さの 2 バイトを含む) を表示します。
タイル分割したファイルでは、タイルパートごとにマーカーとビットストリームのバイト数を表示します。

```
% php sample/jp2dump.php -f test/tiled.jp2
(omit)
    QCD(0xFF5C) offset:153 length:17
        Style:2 (scalar expounded) GuardBits:2
        StepSizes(exponent/mantissa): 19/1874 18/5 18/5 18/71 18/2003 18/2003 18/1890
    TLM(0xFF55) offset:172 length:64
        Ztlm:0 Stlm:0x50
        Ttlm:0 Ptlm:513
        Ttlm:0 Ptlm:686
(omit)
    COM(0xFF64) offset:238 length:20
        Rcom:1 IO_JPEG2000 test
    Tile-part offset:260
        SOT(0xFF90) offset:260 length:10
            Isot:0 Psot:513 TPsot:0 TNsot:3
        PLT(0xFF58) offset:272 length:12
        SOD(0xFF93) offset:286
        (bitstream 485 bytes)
(omit)
    EOC(0xFFD9)
```

`-h` を付けると、各ボックス・マーカーの後に中身の 16 進ダンプが入ります (位置は中身の先頭から)。

```
% php sample/jp2dump.php -h -f test/rgb.jp2
(omit)
    Box:colr offset:62 length:15
        METH:1 PREC:0 APPROX:0 EnumCS:16(sRGB)
             0  1  2  3  4  5  6  7   8  9  a  b  c  d  e  f  0123456789abcdef
0x00000000  01 00 00 00 00 00 10                                     
(omit)
```

## jp2info.php

```
% php sample/jp2info.php test/tiled.jp2
Format: JP2
Compatibility: jp2 
ColourSpace: sRGB
Profile: 0x0000
Width: 64
Height: 48
Component[0]: depth:16 subsampling:1x1
Component[1]: depth:16 subsampling:1x1
Component[2]: depth:16 subsampling:1x1
TileWidth: 32
TileHeight: 32
Tiles: 4
Progression: RPCL
Layers: 3
MCT: 1
Levels: 2
CodeBlock: 64x64
Wavelet: 9-7 irreversible
SOP: 1
EPH: 1
Quantization: scalar expounded
TileParts: 12
Comment: IO_JPEG2000 test
% php sample/jp2info.php test/rgba.jp2 | head -5
Format: JP2
Compatibility: jp2 
ColourSpace: sRGB
Alpha: opacity
Profile: 0x0000
```

生のコードストリームでは `Format: J2K (codestream)` になり、ボックスから得る項目 (ColourSpace など) はありません。
Profile は SIZ の Rsiz です。

## jp2colr.php

```
% php sample/jp2colr.php -f test/rgb.jp2 -i sRGB.icc > icc.jp2
% php sample/jp2dump.php -f icc.jp2 | grep -A1 'Box:colr'
    Box:colr offset:62 length:599
        METH:2 PREC:0 APPROX:0 ICC:588 bytes (mntr RGB )
% php sample/jp2colr.php -f icc.jp2 -e 16 > srgb.jp2
% php sample/jp2dump.php -f srgb.jp2 | grep -A1 'Box:colr'
    Box:colr offset:62 length:15
        METH:1 PREC:0 APPROX:0 EnumCS:16(sRGB)
```

ICC は METH 2 (JP2 の制限付き ICC) で書きます。`(mntr RGB )` はプロファイルのデバイスクラスと色空間です。

## jp2extract.php

```
% php sample/jp2extract.php -f icc.jp2 -i > out.icc
% cmp out.icc sRGB.icc && echo same
same
% php sample/jp2extract.php -f test/rgb.jp2 -c > rgb.j2k
% cmp rgb.j2k test/rgb.j2k && echo same
same
% php sample/jp2extract.php -f test/rgb.jp2 -i
Error: no ICC profile
```

エラーのときは終了コード 1 で終わります。

## jp2wrap.php

```
% php sample/jp2wrap.php -f test/rgb.j2k > rgb.jp2
% opj_decompress -i rgb.jp2 -o wrap.ppm > /dev/null
% opj_decompress -i test/rgb.jp2 -o orig.ppm > /dev/null
% cmp wrap.ppm orig.ppm && echo same
same
```

色空間は、`-i` で ICC を渡さなければ、コンポーネントが 2 個以下なら greyscale、それ以外は sRGB にします。
`-a` は最後のコンポーネントを不透明度にする cdef ボックスを足します。コンポーネントの数は確かめないので、アルファを持つコードストリームにだけ使ってください。

## jp2comment.php

```
% php sample/jp2comment.php -f test/tiled.jp2
IO_JPEG2000 test
% php sample/jp2comment.php -f test/tiled.jp2 -d -a 'new comment' > c.jp2
% php sample/jp2comment.php -f c.jp2
new comment
```

コメントはメインヘッダの終わりに足します。`-d` と `-a` を両方付けると、消してから足します。

## jp2rebuild.php

```
% php sample/jp2rebuild.php test/tiled.jp2 > out.jp2
% cmp out.jp2 test/tiled.jp2 && echo same
same
```

`test/` のファイルは、すべて元と同じバイト列になります。
