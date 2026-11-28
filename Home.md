# 紹介

IO_JPEG2000 は、JPEG 2000 の JP2 ファイルとコードストリーム (J2K) を解釈・編集する PHP ライブラリです。
JP2 のボックスと、コードストリームのマーカー・タイルパートを読み込み、ダンプ、値の書き換えをして、ファイルを作り直せます。
画像データの復号 (ウェーブレット・エントロピー符号) はしません。
バイナリの読み書きに [IO_Bit](https://github.com/yoya/IO_Bit) を使っています。

ライセンスは MIT です。

# 概要

## インストール

```
% composer require yoya/io_jpeg2000
```

PHP 7.1 以上と IO_Bit (`^4.0`) が必要です。

Composer で入れた場合は `vendor/autoload.php` を読み込み、`vendor/` のあるディレクトリで実行します ([[設計|Design]] の「既知の制限」)。
Composer を使わない場合は、IO_JPEG2000 と IO_Bit のディレクトリを include_path に入れます。

```
% git clone https://github.com/yoya/IO_Bit.git
% git clone https://github.com/yoya/IO_JPEG2000.git
% php -d include_path=.:IO_JPEG2000:IO_Bit IO_JPEG2000/sample/jp2info.php IO_JPEG2000/test/rgb.jp2
```

## できること

- JP2 (JPX) のボックスを読む。スーパーボックス (jp2h, res など)、XLBox (64 ビット長)、LBox 0 (ファイル末尾まで) も扱う
  - 解釈するボックス: jP, ftyp, ihdr, bpcc, colr, pclr, cmap, cdef, resc, resd, xml, uuid, ulst, url
  - これ以外はバイト列のまま持つ
- コードストリーム (JP2 の jp2c の中か、生の J2K) を、メインヘッダのマーカー、タイルパート (ヘッダのマーカーとビットストリーム)、EOC に分けて読む
  - 解釈するマーカー: SIZ, COD, COC, QCD, QCC, RGN, POC, TLM, CRG, COM, SOT, CAP
  - これ以外 (PLT, PLM, PPT, PPM など) はバイト列のまま持つ
- 途中で切れたファイル (読めたところまでを木にし、警告を残す)
- 構造のダンプと要約 (サイズ、色空間、コンポーネント、タイル、分解レベル、レイヤ、プログレッション順、ウェーブレット、量子化、コメント)
- 編集と作り直し: 値の書き換え、色空間の差し替え (ICC プロファイルか列挙型)、コメントの追加と削除。タイルパートの Psot を直す。編集しなければ元と同じバイト列になる
- コードストリームと ICC プロファイルの取り出し、コードストリームを JP2 に包み直す

# ページ一覧

| ページ | 内容 |
|---|---|
| [設計](https://github.com/yoya/IO_JPEG2000/wiki/Design) | クラスの構成、ボックスとマーカーの持ち方、fields のキー、parse / build の流れ、既知の制限 |
| [利用方](https://github.com/yoya/IO_JPEG2000/wiki/Usage) | ボックス・コードストリームを読む・編集して書き出す・JP2 に包むコード例 |
| [サンプル一覧](https://github.com/yoya/IO_JPEG2000/wiki/Samples) | `sample/` のスクリプト (jp2dump, jp2info, jp2colr, jp2extract, jp2wrap, jp2comment, jp2rebuild) の使い方 |
| [機能](https://github.com/yoya/IO_JPEG2000/wiki/API) | クラスごとのプロパティとメソッドの一覧 |
| [JPEG 2000 形式](https://github.com/yoya/IO_JPEG2000/wiki/Format) | JPEG 2000 の構造の解説 (入門から実務まで、図付き) |

# 関連ライブラリ

| ライブラリ | 関係 |
|---|---|
| [IO_Bit](https://github.com/yoya/IO_Bit/wiki) | バイト・ビット単位で読み書きする土台のライブラリ |
| [IO_ISOBMFF](https://github.com/yoya/IO_ISOBMFF/wiki) | 同じ形の box (大きさ + 種類) でできている |
| [IO_ICC](https://github.com/yoya/IO_ICC/wiki) | colr box に入る ICC プロファイル |

ほかの画像の形式: [IO_PNG](https://github.com/yoya/IO_PNG/wiki), [IO_JPEG](https://github.com/yoya/IO_JPEG/wiki), [IO_JPEGXR](https://github.com/yoya/IO_JPEGXR/wiki), [IO_GIF](https://github.com/yoya/IO_GIF/wiki), [IO_TIFF](https://github.com/yoya/IO_TIFF/wiki), [IO_WebP](https://github.com/yoya/IO_WebP/wiki), [IO_HEIF](https://github.com/yoya/IO_HEIF/wiki), [IO_AVIF](https://github.com/yoya/IO_AVIF/wiki), [IO_Exif](https://github.com/yoya/IO_Exif/wiki)。IO_* の全体は [IO_Bit の Wiki](https://github.com/yoya/IO_Bit/wiki) の一覧にあります。

# テスト

```
% php -d include_path=.:../IO_Bit tests/run.php
```

回帰テストです。IO_Bit は `vendor/` (composer install した場合) か include_path から読みます。失敗すると終了コード 1 を返します。
`test/` のファイル (合成画像を opj_compress で符号化したもの) が parse → build で元と同じバイト列になることも確かめます。
