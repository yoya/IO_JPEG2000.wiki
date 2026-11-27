[[Home]] > [[設計|Design]]

# 設計

使い方の例は [[利用方|Usage]]、プロパティとメソッドの一覧は [[機能|API]]、サンプルは [[サンプル一覧|Samples]] にあります。

## クラス

| クラス | 役割 |
|---|---|
| `IO_JPEG2000` | ファイル全体。JP2 のボックス木 (`boxes`) か生のコードストリーム (`codestream`) の parse / build / dump、パスでの検索、要約、色空間の差し替え、JP2 への包み直し |
| `IO_JPEG2000_Box` | ボックス 1 個。中身を解釈した `fields` と元のバイト列 `data`、スーパーボックスなら子 (`boxes`)、jp2c ならコードストリーム (`codestream`) |
| `IO_JPEG2000_Codestream` | コードストリーム。メインヘッダのマーカー (`mainHeader`)、タイルパート (`tileParts`)、EOC |
| `IO_JPEG2000_Exception` | IO_JPEG2000 の例外 |
| `IO_Bit` (別パッケージ) | バイト・ビット単位の読み書き |

## ボックス (`IO_JPEG2000_Box`)

| プロパティ | 内容 |
|---|---|
| `type` | ボックスの種類 (4 文字。`jp2h`, `colr`, `xml ` など。空白も含む) |
| `fields` | 中身を解釈したもの (下の表)。解釈しない種類では `null` |
| `data` | 中身の元のバイト列。`null` にすると build で `fields` から作り直す |
| `boxes` | 子のボックスの配列 (スーパーボックスのみ) |
| `codestream` | `IO_JPEG2000_Codestream` (jp2c のみ。解釈できなければ `null`) |
| `offset` / `length` / `headerLength` | parse したデータの中での位置、ヘッダを含む長さ、ヘッダの長さ (8 か、XLBox なら 16) |
| `lboxZero` | LBox が 0 (ファイル末尾まで) だった |
| `truncated` | ファイルの終わりで切れていた |

スーパーボックスとして中を読むのは jp2h, `res `, uinf, jpch, jplh, cgrp, ftbl, asoc です。

| 種類 | `fields` のキー |
|---|---|
| `jP  ` | `Signature` (0x0D0A870A) |
| `ftyp` | `BR` (4 文字), `MinV`, `CL` (4 文字の配列) |
| `ihdr` | `HEIGHT`, `WIDTH`, `NC`, `BPC` (下位 7 ビットが深さ − 1、最上位ビットが符号付き。0xFF はコンポーネントごとに違う), `C` (7), `UnkC`, `IPR` |
| `bpcc` | `BPC` (コンポーネントごとの配列) |
| `colr` | `METH`, `PREC`, `APPROX` と、METH 1 なら `EnumCS` (16: sRGB, 17: greyscale, 18: sYCC など)、METH 2・3 なら `ICC` (プロファイルのバイト列)、それ以外は `Data` |
| `pclr` | `NE`, `NPC`, `B` (列ごとの深さ), `Entries` (`NE` 行 × `NPC` 列の値) |
| `cmap` | `Channels`: `['CMP', 'MTYP', 'PCOL']` の配列 |
| `cdef` | `Channels`: `['Cn', 'Typ' (0: 色, 1: 不透明度, 2: 乗算済み不透明度), 'Asoc']` の配列 |
| `resc` / `resd` | `VR_N`, `VR_D`, `HR_N`, `HR_D`, `VR_E`, `HR_E` (1 メートルあたりの格子点 = N / D × 10^E)。`resolutionDPI()` で dpi にできる |
| `xml ` | `XML` |
| `uuid` | `UUID` (16 進の文字列), `Data` |
| `ulst` | `UUIDs` (16 進の文字列の配列) |
| `url ` | `VERS`, `FLAG`, `LOC` |

## コードストリーム (`IO_JPEG2000_Codestream`)

| プロパティ | 内容 |
|---|---|
| `mainHeader` | SOC から最初の SOT の手前までのマーカーの配列 |
| `tileParts` | タイルパートの配列。`['offset', 'markers' (SOT から SOD まで), 'data' (ビットストリームのバイト列)]` |
| `eoc` | EOC マーカーがあった |
| `trailing` | EOC の後ろのデータ、または読めなかったところから後ろのデータ。build でそのまま書く |
| `warnings` | parse で記録した警告 |

マーカーは `['marker' (0xFF51 など), 'name' ('SIZ' など), 'offset', 'data', 'fields']` の配列です。
`data` は長さの 2 バイトを除いた中身で、SOC, SOD, EOC のように中身の無いマーカーでは `null` です。`data` を `null` にすると build で `fields` から作り直します。

| マーカー | `fields` のキー |
|---|---|
| SIZ | `Rsiz`, `Xsiz`, `Ysiz`, `XOsiz`, `YOsiz`, `XTsiz`, `YTsiz`, `XTOsiz`, `YTOsiz`, `Csiz`, `Components`: `['Ssiz', 'XRsiz', 'YRsiz']` の配列 |
| COD | `Scod` (bit 0: プリシンクト指定, bit 1: SOP, bit 2: EPH), `ProgressionOrder` (0: LRCP 〜 4: CPRL), `Layers`, `MCT`, `Levels`, `xcb`, `ycb` (コードブロックの幅・高さ = 2^(値+2)), `CodeBlockStyle`, `Transformation` (0: 9-7, 1: 5-3), `PrecinctSizes` (`['PPx', 'PPy']` の配列。Scod の bit 0 のときだけ) |
| COC | `Ccoc`, `Scoc` と、COD の `Levels` 以降と同じキー |
| QCD | `Style` (0: なし, 1: スカラー導出, 2: スカラー明示), `GuardBits`, `StepSizes`: `['Exponent']` か `['Exponent', 'Mantissa']` の配列 |
| QCC | `Cqcc` と、QCD と同じキー |
| RGN | `Crgn`, `Srgn`, `SPrgn` |
| POC | `Changes`: `['RSpoc', 'CSpoc', 'LYEpoc', 'REpoc', 'CEpoc', 'Ppoc']` の配列 |
| TLM | `Ztlm`, `Stlm`, `TileParts`: `['Ttlm', 'Ptlm']` の配列 |
| CRG | `Components`: `['Xcrg', 'Ycrg']` の配列 |
| COM | `Rcom` (0: バイナリ, 1: Latin-1 の文字列), `Ccom` |
| SOT | `Isot`, `Psot`, `TPsot`, `TNsot` |
| CAP | `Pcap`, `Ccap` (16 ビットの配列) |

コンポーネントの番号 (`Ccoc`, `Cqcc`, `Crgn`, POC の `CSpoc`, `CEpoc`) は、SIZ の Csiz が 257 未満なら 1 バイト、それ以上なら 2 バイトで読み書きします。

## parse の流れ

1. 先頭 12 バイトが JP2 のシグネチャボックスなら JP2 として、先頭 4 バイトが SOC と SIZ マーカーならコードストリームとして読む。どちらでもなければ例外。
2. JP2 では、ボックスの長さと種類を読み、スーパーボックスなら中を続けて読み、それ以外は中身を `data` に入れて `fields` に解釈する。jp2c ならコードストリームとして読む。
   長さがファイルを越えていたら、ファイルの終わりで切って `truncated` にし、`warnings` に記録する。
3. コードストリームでは、最初の SOT までをメインヘッダとして読む。続いて SOT ごとに、SOD までのマーカーを読み、ビットストリームを Psot の長さ (0 なら EOC の手前まで) だけ読む。EOC か、SOT でないものが来たら終わる。
4. ボックスやマーカーの中身が解釈できなければ (長さが合わないなど)、`fields` を `null` にして `data` だけを持ち、`warnings` に記録する。

## build の流れ

1. JP2 では、ボックスを順に書く。スーパーボックスは子から、jp2c はコードストリームを build したものから、それ以外は `data` があればそのまま、無ければ `fields` から中身を作る。
   長さは中身から計算する。元が XLBox なら XLBox で書き、元が LBox 0 で最後のボックスなら 0 のまま書く。
2. コードストリームでは、メインヘッダのマーカー、タイルパート、EOC、`trailing` の順に書く。マーカーは `data` があればそのまま、無ければ `fields` から作る。
   タイルパートの Psot は、書いたタイルパートの長さに直す (元が 0 なら 0 のまま)。

何も変えなければ、元と同じバイト列になります。

# 既知の制限

- 画像データの復号・符号化はしない。
- ファイル全体をメモリに読み込む。
- Composer で入れた場合、`IO/JPEG2000/Box.php` と `Codestream.php` はカレントディレクトリの `vendor/autoload.php` を読み、無ければ include_path の `IO/Bit.php` を読む。`vendor/` の無いディレクトリで実行し、include_path にも IO_Bit が無いと読み込みに失敗する。
- `fields` から作り直せるボックスは jP, ftyp, ihdr, bpcc, colr, cdef, resc, resd, xml, uuid, url、マーカーは SIZ, COD, COC, QCD, QCC, RGN, COM, SOT。それ以外 (pclr, cmap, ulst, POC, TLM など) の `data` を `null` にすると build で例外になる。
- タイルパートのヘッダを変えて長さが変わっても、TLM マーカーの長さは直さない。
- `setICCProfile()` は METH 2 (JP2 の制限付き ICC) で書く。プロファイルがその制限 (グレーか、3 成分の行列・TRC 型) に合うかは確かめない。ICC を入れても ihdr の UnkC は変えない。
- JPX の複数コードストリームやフラグメント表などは、ボックスとして読み書きするだけ。`getCodestream()` は最初の jp2c を返す。
- Part 2 と Part 15 のマーカー (MCT, CBD, CAP など) は名前を表示するだけで、CAP 以外は解釈しない。
- `dump()` の `hexdump` は、ボックスやマーカーの中身の先頭を 0 とした位置で表示する (ファイルの中の位置ではない)。タイルパートのビットストリームはダンプしない。
- `buildJP2FromCodestream()` の `alpha` は、コンポーネントの数を確かめずに最後のコンポーネントを不透明度にする。色空間は ICC を渡さなければ、コンポーネントが 2 個以下なら greyscale、それ以外は sRGB にする。
