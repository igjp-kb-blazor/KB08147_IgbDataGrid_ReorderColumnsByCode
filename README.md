# IgbDataGrid – C#コードで列順を変更する方法

IgbDataGrid の列順を、C# コードで変更するサンプルです。
列順を変えるには、IgbDataGrid の `ActualColumns` コレクションの要素を、`RemoveAt` と `Insert` で並べ替えます。

詳しい解説は、KB 記事「[IgbDataGrid – C#コードで列順を変更する方法](https://kb.jp.infragistics.com/?p=8147)」を参照してください。

## ポイント

- [Index.razor](KB8147_BlazorSampleApp1/Pages/Index.razor): ボタンのクリックで `Swap1and2columns` を呼び、`ActualColumns` から 0 列目の列を `RemoveAt` で取り除いて、1 の位置に `Insert` し直すことで、列順を入れ替えています。

## 実行方法

Visual Studio でソリューション `KB8147_BlazorSampleApp1.sln` を開いて実行してください。
ターゲットフレームワークは net6.0 で、NuGet パッケージ `IgniteUI.Blazor` 21.2.73 を使います。`IgbDataGrid` は非推奨のコントロールのため、記事の作成時点の版のまま保存してあります。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
