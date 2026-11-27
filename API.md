[[Home]] > [[機能|API]]

# 機能

クラスごとのプロパティとメソッドの一覧です。`fields` のキーは [[設計|Design]]、コード例は [[利用方|Usage]] にあります。
パス (`$path`) はボックスの種類を `/` でつないだものです (`jp2h/colr`, `jp2h/res /resc` など。種類の空白も含める)。

## IO_JPEG2000

`require_once 'IO/JPEG2000.php';`

| メソッド | 内容 |
|---|---|
| `parse($jp2data)` | JP2 (JPX) かコードストリーム (J2K) を読む。どちらでもなければ例外。読めなかった部分は `warnings` (コードストリームの分はその `warnings`) に記録する |
| `build()` | ファイルを作って返す。コードストリームを読んだときはコードストリームを返す |
| `dump($opts = array())` | ボックスとマーカーと `warnings` を表示する。`$opts['hexdump']` で中身を 16 進ダンプし、`$opts['verbose']` で xml ボックスの中身も表示する |
| `isJP2()` | JP2 (ボックスのある形式) を読んだか |
| `find($path)` / `findAll($path)` | 最上位からパスに合う最初のボックス / すべてのボックス。コードストリームを読んだときは `null` / 空の配列 |
| `getCodestream()` | `IO_JPEG2000_Codestream`。JP2 では最初に読めた jp2c のもの。無ければ `null` |
| `getICCProfile()` | jp2h の colr にある ICC プロファイルのバイト列。無ければ `null` |
| `setICCProfile($icc, $meth = 2)` | jp2h の最初の colr を、ICC プロファイルを持つもの (METH 2 か 3) にする。colr が無ければ足す。jp2h が無ければ例外 |
| `setEnumColourSpace($enumCS)` | 同じく、列挙型の色空間 (METH 1) にする |
| `setColr($fields)` | 同じく、`$fields` の colr にする |
| `getInfo()` | 要約の連想配列 (Format, ColourSpace, ICCProfile, Alpha, CaptureResolution, Width, Height, Components, Tiles, Levels, Layers, Progression, Wavelet, Quantization, TileParts, Comments など) |
| `IO_JPEG2000::buildJP2FromCodestream($codestreamData, $opts = array())` | コードストリームを JP2 に包んだバイト列を返す。`$opts['icc']` で ICC プロファイル、`$opts['alpha']` で最後のコンポーネントを不透明度にする。SIZ が無ければ例外 |

| プロパティ・定数 | 内容 |
|---|---|
| `_jp2data` | `parse()` に渡したデータ |
| `boxes` | 最上位のボックスの配列 (コードストリームを読んだときは `null`) |
| `codestream` | 生のコードストリームを読んだときの `IO_JPEG2000_Codestream` (JP2 では `null`) |
| `warnings` | parse で記録した警告の文字列の配列 |
| `IO_JPEG2000::JP2_SIGNATURE` | JP2 のシグネチャボックス (12 バイト) |
| `IO_JPEG2000::CODESTREAM_SIGNATURE` | `"\xFF\x4F\xFF\x51"` (SOC と SIZ) |

`parseBoxes()`, `parseBox()`, `dumpBox()`, `buildBoxes()`, `buildBox()` は parse / dump / build の中で使うものです。

## IO_JPEG2000_Box

| メソッド | 内容 |
|---|---|
| `__construct($type, $fields = null)` | ボックスを作る。種類が 4 文字でなければ例外。スーパーボックスなら `boxes` を空の配列にする |
| `find($path)` / `findAll($path)` | このボックスからの相対パスで探す |
| `buildContent()` | 中身のバイト列。`data` があればそれ、無ければ `fields` から作る (作れない種類なら例外) |
| `resolutionDPI()` | resc / resd の解像度を `['Horizontal', 'Vertical']` (dpi) で返す。それ以外の種類や分母が 0 なら `null` |
| `fieldsString()` | `fields` を 1 行の文字列にする (dump で使う) |
| `IO_JPEG2000_Box::isSuperBox($type)` | スーパーボックスとして中を読む種類か |
| `IO_JPEG2000_Box::parseContent($type, $data)` | 中身を解釈して `fields` の配列を返す。解釈しない種類は `null`、長さが合わなければ例外 |

| 静的プロパティ | 内容 |
|---|---|
| `$superBoxTypes` | スーパーボックスとして読む種類 |
| `$enumCSName` | colr の EnumCS の値 → 名前 (`sRGB`, `greyscale` など) |
| `$channelTypeName` | cdef の Typ の値 → 名前 (`colour`, `opacity` など) |

プロパティは [[設計|Design]] の「ボックス」にあります。

## IO_JPEG2000_Codestream

| メソッド | 内容 |
|---|---|
| `parse($data, $offset = 0)` | コードストリームを読む。`$offset` はファイルの中での位置 (dump の表示用)。先頭が SOC でなければ例外 |
| `build()` | コードストリームを作って返す。タイルパートの Psot を直す |
| `dump($opts = array(), $indent = '')` | マーカーとタイルパートと `warnings` を表示する |
| `getMarker($name)` | メインヘッダの、名前が `$name` (`'SIZ'` など) の最初のマーカー。無ければ `null` |
| `getComments()` | メインヘッダの COM の `Ccom` の配列 |
| `addComment($text, $rcom = 1)` | メインヘッダの終わりに COM を足す |
| `removeComments()` | メインヘッダの COM をすべて消し、消した数を返す |
| `getInfo()` | 要約の連想配列 (Profile, Width, Height, Components, TileWidth, TileHeight, Tiles, Progression, Layers, MCT, Levels, CodeBlock, Wavelet, SOP, EPH, Quantization, TileParts, Comments) |
| `getCsiz()` | SIZ の Csiz (SIZ が無ければ 0) |
| `parseFields($marker, $data)` / `buildFields($marker, $f)` | マーカーの中身と `fields` の変換。解釈しないマーカーの parse は `null`、作れないマーカーの build は例外 |
| `buildMarker($m)` | マーカー 1 個のバイト列 (マーカー、長さ、中身) |
| `IO_JPEG2000_Codestream::markerName($marker)` | マーカーの名前。知らないものは `0xFFxx` |
| `IO_JPEG2000_Codestream::hasNoSegment($marker)` | 長さと中身を持たないマーカー (SOC, SOD, EOC, EPH, 0xFF30〜0xFF3F) か |

| プロパティ・定数 | 内容 |
|---|---|
| `mainHeader` / `tileParts` / `eoc` / `trailing` / `warnings` | [[設計|Design]] の「コードストリーム」 |
| `SOC`, `SIZ`, `SOT`, `SOD`, `EOC` | マーカーの値 (0xFF4F など) |
| `$markerName` | マーカーの値 → 名前 |
| `$progressionName` | プログレッション順の値 → `LRCP` など |
| `$quantizationName` | 量子化の方式の値 → 名前 |

`parseMarker()`, `parseTilePart()`, `parseSPcod()`, `parseQuantization()`, `buildSPcod()`, `buildQuantization()`, `dumpMarker()` は parse / dump / build の中で使うものです。

## その他

| クラス | 内容 |
|---|---|
| `IO_JPEG2000_Exception` | IO_JPEG2000 の例外 (`Exception` の派生)。データが足りないときは IO_Bit の `IO_Bit_Exception` が出ることもある |
