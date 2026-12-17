# XamDataGrid ExcelExporterを使用してExcelファイルにエクスポートする際に、ヘッダーやフッターを設定したい

XamDataGrid を Excel にエクスポートするときに、ヘッダーとフッターを設定するサンプルです。
`DataPresenterExcelExporter` の `ExportStarted` イベントで、ワークシートの `PrintOptions.Header` と `PrintOptions.Footer` に文字列を設定します。

詳しい解説は、KB 記事「[XamDataGrid ExcelExporterを使用してExcelファイルにエクスポートする際に、ヘッダーやフッターを設定したい](https://kb.jp.infragistics.com/?p=5970)」を参照してください。

## ポイント

- [MainWindow.xaml.cs](KB5970-SampleApp1/MainWindow.xaml.cs): `ExportStarted` のハンドラーで `CurrentWorksheet.PrintOptions` にヘッダーとフッターを設定し、ボタンのクリックで `ExportAsync` を呼んでいます。
- [MainWindow.xaml](KB5970-SampleApp1/MainWindow.xaml): エクスポート用のボタンと `XamDataGrid` です。

## 実行方法

Visual Studio でソリューション `KB5970-SampleApp1.sln` を開いて実行してください。
ターゲットフレームワークは .NET Framework v4.8 で、Infragistics WPF 20.2 のアセンブリを参照します。これらのアセンブリは NuGet ではなく、Infragistics 製品のインストールによる参照です。作成時点の版のまま保存してあります。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
