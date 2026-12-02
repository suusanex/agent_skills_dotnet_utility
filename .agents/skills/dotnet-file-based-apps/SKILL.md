---
name: dotnet-file-based-apps
description: >
  C# の File-based apps を .csproj を作らず作成・修正・ビルド・実行するときに使う。
  dotnet run --file、#:package、#:include によるファイル分割、#:ref によるライブラリ参照について、使用 SDK に合った記法を選ぶ。
argument-hint: "[target.cs] [やりたいこと] [必要なNuGetパッケージ]"
user-invokable: true
disable-model-invocation: false
# Copyright (c) 2026 suusanex (GitHub UserName)
# SPDX-License-Identifier: CC-BY-4.0
# License: https://creativecommons.org/licenses/by/4.0/
# Source: https://github.com/suusanex/agent_skills_dotnet_utility
---

# File-based apps

## 作業前に SDK を確認する

File-based apps は、入口の C# ファイルを指定してビルド・実行する形式。新しい `.csproj` は作らない。コマンドを実行するディレクトリで `dotnet --version` を確認し、配布する場合は利用者の SDK でも読める記法を選ぶ。`global.json` は使用 SDK の選択に、`#:property TargetFramework=net10.0` はコンパイル対象に効く。

| 使用する正式版 SDK | 選べる構成 |
| --- | --- |
| 10.0.100 ～ 10.0.2xx | C# ソースは入口の 1 ファイルにまとめる。既存プロジェクトは `#:project` で参照できる。 |
| 10.0.300 以降の 10 系 | `#:include` でソースやリソースを取り込める。 |
| 11.0.100 以降の 11 系 | 上記に加え、`#:ref` で別の File-based app を参照できる。`#:include` でコンパイル済み DLL も参照できる。 |

互換性が不明なら、まず 1 ファイルで書く。SDK 11 のプレビューを対象にする場合、ソースの `#:include` が入ったのは Preview 3。後続の機能を使う場合は個別の対応を確認する。[File-based apps](https://learn.microsoft.com/en-us/dotnet/core/sdk/file-based-apps) · [Preview 3 リリースノート](https://github.com/dotnet/core/blob/main/release-notes/11.0/preview/preview3/sdk.md#file-based-apps-can-be-split-across-files)

## 入口ファイルと依存関係

最小の `app.cs` は次の 1 行。設定が必要になったら、各 `#:` ディレクティブを `using` や実行文より前に、1 行に 1 つずつ置く。

```csharp
Console.WriteLine("Hello!");
```

| 用途 | 記法と選び方 |
| --- | --- |
| NuGet パッケージ | `#:package Serilog@3.1.1` のようにバージョンを指定する。`#:package Serilog` と省略できるのは、中央パッケージ管理が有効で `Directory.Packages.props` に対応するバージョンがある場合。`@*` は更新を許す場合に使う。 |
| 既存プロジェクト | `#:project ../Shared/Shared.csproj`。プロジェクトを含むディレクトリも指定できる。 |
| SDK の種類 | 既定は `Microsoft.NET.Sdk`。ASP.NET Core を使う場合は `#:sdk Microsoft.NET.Sdk.Web`。 |
| MSBuild プロパティ | 例は `#:property PublishAot=false`。SDK 11 では空白を含む値を `#:property AssemblyTitle="Report Tool"` と書ける。プロパティ名に `:` は使えない。 |

NuGet 参照はソース内では常に `#:package` を使う。SDK 11 では CLI からも編集できる。例えば `dotnet package add Serilog@3.1.1 --file app.cs` は入口にディレクティブを追加する。同じ場所や親ディレクトリにある `Directory.Build.props`、`Directory.Build.targets`、`Directory.Packages.props`、`nuget.config` もビルドや復元に影響する。[公式のディレクティブ一覧](https://learn.microsoft.com/en-us/dotnet/core/sdk/file-based-apps#supported-directives)

## ソースを分割する

複数ファイルの例では入口の先頭に shebang を置き、ツールが入口を識別できるようにする。Unix で直接起動する場合は LF・BOM なしで保存し、実行権限を付ける。[CA2266](https://learn.microsoft.com/en-us/dotnet/fundamentals/code-analysis/quality-rules/ca2266)

### 同じアセンブリに取り込む（SDK 10.0.300 / 11）

入口以外の隣接する `.cs` は自動では取り込まれない。次の 2 ファイルを配置し、`dotnet run --file app.cs -- Ada` を実行すると `Hello, Ada!` と表示する。

**app.cs**

```csharp
#!/usr/bin/env -S dotnet --
#:include shared/Greeting.cs

Console.WriteLine(Greeting.For(args.FirstOrDefault() ?? "world"));
```

**shared/Greeting.cs**

```csharp
internal static class Greeting
{
    public static string For(string name) => $"Hello, {name}!";
}
```

- トップレベルの実行文は入口に置く。取り込む側と同じコンパイルに入るため、補助型は `internal` でも使える。
- パスのほか、`#:include shared/**/*.cs` や `#:include $(MSBuildProjectName).*.cs` も使える。glob を使うと File-based apps のビルドキャッシュが無効になる。対象が固定なら個別のパスを指定する。
- SDK は拡張子から MSBuild 項目を決める。`.cs` は `Compile`、`.resx` は `EmbeddedResource`、`.json` は `None`、`.razor` は `Content`。SDK 11 の `#:include libs/Shared.dll` は `Reference` になる。
- SDK 11 では、入口と取り込み先に同じ SDK・プロパティ・パッケージ指定があっても値が一致すれば共有できる。値が食い違う場合は参照元と共通ファイルの設定をそろえる。[SDK 11 の変更点](https://learn.microsoft.com/en-us/dotnet/core/whats-new/dotnet-11/sdk#include-dlls-in-file-based-apps)

### 別のアセンブリとして参照する（SDK 11）

ライブラリに独自のビルド設定や公開 API を持たせる場合は `#:ref` を使う。次の 2 ファイルを同じディレクトリに置き、`dotnet run --file app.cs` を実行すると `42` を表示する。

**app.cs**

```csharp
#!/usr/bin/env -S dotnet --
#:ref Numbers.cs

Console.WriteLine(Numbers.Double(21));
```

**Numbers.cs**

```csharp
#:property OutputType=Library

public static class Numbers
{
    public static int Double(int value) => value * 2;
}
```

`OutputType=Library` を置くのはエントリーポイントのない参照先。入口から使う型・メンバーを `public` にする。`dotnet reference add --file app.cs Numbers.cs` でも同じ参照を追加できる。参照先が `.csproj` なら CLI は `#:project` を追加する。

SDK 11 の `#:package`、`#:project`、`#:ref` には、パスやパッケージ指定の後ろに MSBuild メタデータを `Name=Value` 形式で追記できる。例えば `#:ref Numbers.cs Aliases=Calc` と書いた場合、入口側で `extern alias Calc;` を宣言し、`Calc::Numbers.Double(21)` で呼ぶ。複数のメタデータは空白で区切り、空白を含む値は二重引用符で囲む。[SDK 11 のメタデータ構文](https://learn.microsoft.com/en-us/dotnet/core/whats-new/dotnet-11/sdk#quoted-values-and-item-metadata-in-file-based-directives)

## 目的別の CLI

| 目的 | コマンド | 動作 |
| --- | --- | --- |
| 実行 | `dotnet run --file app.cs -- arg1 arg2` | `--` 以降をアプリに渡す。`dotnet run app.cs` はカレントにプロジェクトがあると、そちらを起動して `app.cs` を引数に渡すため、入口は `--file` で明示する。 |
| コンパイルの確認 | `dotnet build app.cs` | アプリを実行せずビルドする。通常は依存関係も復元する。 |
| 復元のみ | `dotnet restore app.cs` | パッケージの解決を単独で確認する。 |
| 配布用の発行 | `dotnet publish app.cs -o ./out` | 既定で Native AOT を使う。AOT が不要なら入口に `#:property PublishAot=false` を置く。 |
| .NET ツールのパッケージ化 | `dotnet pack app.cs` | 既定で `PackAsTool=true`。 |
| ビルド結果の削除 | `dotnet clean app.cs` | 指定したアプリのビルド出力を消す。 |
| 整形（SDK 11） | `dotnet format app.cs` | 入口のファイルを指定して整形する。 |
| プロジェクト形式への移行 | `dotnet project convert app.cs` | 利用者が変換を希望した場合に使う。元ファイルを残し、同名ディレクトリにソースのコピーと `.csproj` を作る。 |

Native AOT の発行には OS ごとのネイティブツールチェーンが必要。Windows では Visual Studio 2022 以降の「C++ によるデスクトップ開発」を既定コンポーネントとともに用意する。[Native AOT の前提条件](https://learn.microsoft.com/en-us/dotnet/core/deploying/native-aot/#prerequisites)

SDK 11 の CLI は、変更のないアプリを起動するときに Native AOT の CLI 経路から既存ビルド出力を再利用できる。リポジトリで SDK の artifacts レイアウトを有効にしている場合、出力はその artifacts ディレクトリに置かれる。場所を固定して受け渡すときは `-o` で指定する。[CLI リファレンス](https://learn.microsoft.com/en-us/dotnet/core/sdk/file-based-apps#cli-commands) · [SDK 11 のビルド出力再利用](https://learn.microsoft.com/en-us/dotnet/core/whats-new/dotnet-11/sdk#file-based-apps-reuse-native-aot-build-outputs)
