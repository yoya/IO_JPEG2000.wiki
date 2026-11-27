[[Home]] > [[利用方|Usage]]

# 利用方

プロパティとメソッドの一覧は [[機能|API]]、ボックスとマーカーの `fields` のキーは [[設計|Design]]、コマンドで使うときは [[サンプル一覧|Samples]] を見てください。
例は IO_JPEG2000 のディレクトリで、`test/` のファイルを使って動かしたものです。

## ボックスとコードストリームを読む

ボックスは `jp2h/ihdr` のように種類を `/` でつないだパスで探します。中身は `fields` で読みます。
コードストリームは `getCodestream()` で取り出し、`getMarker()` でメインヘッダのマーカーを探します。

```php
require_once 'IO/JPEG2000.php';

$jp2 = new IO_JPEG2000();
$jp2->parse(file_get_contents('test/rgba.jp2'));
foreach ($jp2->boxes as $box) {
    echo $box->type, (is_null($box->boxes) ? "" : " (superbox)"), PHP_EOL;
}
$ihdr = $jp2->find('jp2h/ihdr')->fields;
echo "ihdr: {$ihdr['WIDTH']}x{$ihdr['HEIGHT']} NC:{$ihdr['NC']}", PHP_EOL;
foreach ($jp2->find('jp2h/cdef')->fields['Channels'] as $c) {
    echo "cdef: Cn:{$c['Cn']} ", IO_JPEG2000_Box::$channelTypeName[$c['Typ']], PHP_EOL;
}
$cs = $jp2->getCodestream();
$cod = $cs->getMarker('COD')['fields'];
echo "levels:{$cod['Levels']} layers:{$cod['Layers']} ",
     IO_JPEG2000_Codestream::$progressionName[$cod['ProgressionOrder']], PHP_EOL;
echo count($cs->tileParts), " tile-part(s), ", strlen($cs->tileParts[0]['data']), " bytes", PHP_EOL;
```

```
jP  
ftyp
jp2h (superbox)
jp2c
ihdr: 64x48 NC:4
cdef: Cn:0 colour
cdef: Cn:1 colour
cdef: Cn:2 colour
cdef: Cn:3 opacity
levels:5 layers:1 LRCP
1 tile-part(s), 173 bytes
```

まとめて知りたいときは `getInfo()` が便利です ([[サンプル一覧|Samples]] の jp2info.php)。
生の J2K を読んだときは `boxes` が `null` で、`getCodestream()` (または `codestream`) にコードストリームが入ります。

## タイルパートを読む

```php
require_once 'IO/JPEG2000.php';

$jp2 = new IO_JPEG2000();
$jp2->parse(file_get_contents('test/tiled.jp2'));
$cs = $jp2->getCodestream();
foreach ($cs->tileParts as $tp) {
    $sot = $tp['markers'][0]['fields'];
    $names = array_map(function($m) { return $m['name']; }, $tp['markers']);
    echo "tile:{$sot['Isot']} part:{$sot['TPsot']}/{$sot['TNsot']} Psot:{$sot['Psot']} ",
         implode(',', $names), PHP_EOL;
    if ($sot['Isot'] === 1) {
        break;
    }
}
```

```
tile:0 part:0/3 Psot:513 SOT,PLT,SOD
tile:0 part:1/3 Psot:686 SOT,PLT,SOD
tile:0 part:2/3 Psot:1034 SOT,PLT,SOD
tile:1 part:0/3 Psot:528 SOT,PLT,SOD
```

`tiled.jp2` は 32x32 のタイル 4 枚を、解像度ごとに 3 つのタイルパートに分けたものです。ビットストリームは `$tp['data']` にあります。

## 編集して書き出す

色空間は `setICCProfile()` か `setEnumColourSpace()` で差し替えます。コメントは `removeComments()` と `addComment()` で編集します。
それ以外の値は `fields` を変えて、`data` を `null` にします。`build()` でそのボックス・マーカーだけが `fields` から作り直され、ほかは元のバイト列のまま書かれます。

```php
require_once 'IO/JPEG2000.php';

$jp2 = new IO_JPEG2000();
$jp2->parse(file_get_contents('test/rgb.jp2'));
$jp2->setICCProfile(file_get_contents('sRGB.icc'));  // colr を ICC に
$cs = $jp2->getCodestream();
$cs->removeComments();
$cs->addComment('edited by IO_JPEG2000');
$ihdr = $jp2->find('jp2h/ihdr');
$ihdr->fields['IPR'] = 0;   // fields を変えたら
$ihdr->data = null;         // data を null にして build で作り直す
$out = $jp2->build();

$jp2b = new IO_JPEG2000();
$jp2b->parse($out);
$info = $jp2b->getInfo();
echo strlen($out), " ", $info['ColourSpace'], " ", $info['ICCProfile'], " ", implode(',', $info['Comments']), PHP_EOL;
```

```
3803 ICC 588 bytes edited by IO_JPEG2000
```

`sRGB.icc` は 588 バイトの sRGB のプロファイルです (手元のものに置き換えてください)。元の `rgb.jp2` は 3231 バイトです。
JP2 では build のときにボックスの長さを、コードストリームではタイルパートの Psot を書き直します。

## コードストリームを JP2 に包む

`buildJP2FromCodestream()` は SIZ マーカーから ihdr (と、コンポーネントの深さが揃っていなければ bpcc) を作り、colr と一緒に JP2 にします。

```php
require_once 'IO/JPEG2000.php';

$jp2data = IO_JPEG2000::buildJP2FromCodestream(file_get_contents('test/rgb.j2k'));
$jp2 = new IO_JPEG2000();
$jp2->parse($jp2data);
foreach ($jp2->find('jp2h')->boxes as $box) {
    echo $box->type, ": ", $box->fieldsString(), PHP_EOL;
}
$raw = new IO_JPEG2000();
$raw->parse(file_get_contents('test/rgb.j2k'));
echo var_export($raw->isJP2(), true), " ", var_export($jp2->getCodestream()->build() === $raw->build(), true), PHP_EOL;
```

```
ihdr: HEIGHT:48 WIDTH:64 NC:3 BPC:15(16) C:7 UnkC:0 IPR:0
colr: METH:1 PREC:0 APPROX:0 EnumCS:16(sRGB)
false true
```

ICC プロファイルは `array('icc' => ...)`、最後のコンポーネントをアルファにするときは `array('alpha' => true)` を第 2 引数に渡します。
