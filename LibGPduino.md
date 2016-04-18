# LibGPduinoの使い方

リポジトリをローカルにクローンした上で、LibGPduino/LibGPduino.sln をVisual Studio 2015で開き、ソリューションをビルドすると、``LibGPduino/LibGPduino/bin/(Debug|Release)/``内に ``LibGPduino.dll`` として生成されますので、開発するアプリのプロジェクトから ``LibGPduino.dll`` を参照設定をしてください。

## アプリケーションの設定について

UWPで、BluetoothLEを利用するにあたって、 ``Package.appxmanifest`` ファイルの ``Capabilities`` 要素に以下の内容を追加する必要があります。

｀｀｀
<DeviceCapability Name="bluetooth.genericAttributeProfile">
  <Device Id="any">
    <Function Type="serviceId:229bff00-03fb-40da-98a7-b0def65c2d4b" />
  </Device>
</DeviceCapability>
```

これは、アプリからkonashiのプライベートサービスへのアクセスを許可するためのものです。

## 利用するクラスについて

LibGPduinoに含まれるクラスの中で、主に3つのクラスを利用することになります。

1. KonashiScanner
1. KonashiManager
1. GPduinoManager

詳しくは各ページを見てください。