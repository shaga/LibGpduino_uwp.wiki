# GPduinoManagerクラス

GPduino内のkonashiと接続して、各種コマンドを送信したり、受信した結果を受けるためのクラス。KonashiManagerからの派生クラスです。

## プロパティ

### ``double BatteryVoltage``

Rev3のボードで利用可能なバッテリー電圧読み込み機能の結果、算出される電圧値が格納される。

### ``ServoSetting[] ServoSetting``

Rev3のボードで利用可能なサーボ設定読み出しの結果、サーボの設定が格納される。Rev3では3つのサーボに対応しているので、配列の要素は3つまで。

#### ServoSettingクラス

以下の3つのプロパティを持つ。

1. ``bool Polarity`` : サーボの極性。``true``なら正転、``false``なら反転
1. ``int Offset`` : サーボのオフセット値。 
1. ``int Amplitude`` : サーボの振幅

## メソッド

### ``async Task Init(DeviceInformation konashi, DeviceInformation battery)``

KonashiManager.Init()のオーバーライドメソッド。konashiと接続した上で、UARTの設定の初期化をする。

### ``async Task SendDriveCommand(int speed)``

Dコマンドを送信する。引数は速度。

### ``async Task SendTurnCommandRev2(int angle)``

Tコマンドを送信する。引数は旋回量。

### ``async Task SendTurnCommand(int angle, ETurnMode mode)``

Tコマンドを送信する。引数は旋回量と４WSモード。

### ``async Task SendMotorSepCommand(int idx, int speed)``

Mコマンドを送信する。引数はモーターのインデックスとその速度。

### ``async Task SendMotorAllCommand(int speed1, int speed2)``

Mコマンドを送信する。引数は各モーターの速度。

### ``async Task SendServoSepCommandRev2(int angle)``

Rev2ボードにおけるSコマンドを送信する。引数はサーボの角度。

### ``async Task SendServoSepCommand(int idx, int angle)``

Rev3ボードにおけるSコマンドを送信する。引数はサーボのインデックスとその角度。

### ``async Task SendServoPorarityRev2(bool polarity)``

Rev2ボードにおけるAコマンドでの極性設定を送信する。引数はサーボの極性。

### ``async Task SendServoPorarity(int idx, bool polarity)``

Rev3ボードにおけるAコマンドの極性設定を送信する。引数はサーボのインデックスとその極性。

### ``async Task SendServoOffsetRev2(int offset)``

Rev2ボードにおけるAコマンドのオフセット設定を送信する。引数はサーボのオフセット量。

### ``async Task SendServoOffset(int offset, int offset)``

Rev3ボードにおけるAコマンドのオフセット設定を送信する。引数はサーボのインデックスとそのオフセット量。

### ``async Task SendServoAmplitudeRev2(int amp)``

Rev2ボードにおけるAコマンドの振幅設定を送信する。引数はサーボの振幅。

### ``async Task SendServoAmplitude(int idx, int amp)``

Rev3ボードにおけるAコマンドの振幅設定を送信する。引数はサーボのインデックスとその振幅。

