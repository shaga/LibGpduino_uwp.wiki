# KonashiScannerクラス

Windowsにペアリング済みのkonashiの中で、アドバタイジング中のものを探すためのクラス。

## プロパティ

### ``bool IsScanning``

スキャンを実行中であるかどうかを表します。

* true: スキャン中
* false: スキャン中でない

## メソッド

### ``void StartScan()``

スキャンを開始します。スキャン中の場合は何も起きません。また、スキャンは自動的には停止しません。呼び出した側でタイマーなどを使って停止させてください。

### ``void StopScan()``

スキャンを停止します。スキャン中でない場合は何も起きません。

## イベント

### ``event EventHandler<KonashiInfo> FoundKonashi``

ペアリング済みのkonashiのアドバタイジングパケットを受信した時に呼び出されるイベントです。
引数である ｀｀KonashiInfo`` は次のようなプロパティを持ちます。

1. ``ulong Address``

    Bluetooth MACアドレス。

1. ``DeviceInformation Konashi``

    konashiサービスの ``DeviceInformation`` インスタンス。 KonashiManager または GPduinoManager で利用します。

1. ``DeviceInformation Battery``

    konashiのバッテリ情報サービスの ``DeviceInformation`` インスタンス。KonashiManager または GPduinoManager で利用します。

1. ``string DeviceName``

    デバイス名。実体は ``Konashi.Name``。

1. ``string MacAddress``

   :区切りの16進12桁のMACアドレス。

### ``event EventHandler FinishedScan``

``KonashiScanner.StopScan`` が呼ばれてスキャンが正しく停止されたタイミングで呼ばれます。