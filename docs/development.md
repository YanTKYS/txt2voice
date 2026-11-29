# 開発ガイド

開発を再開するときの入口です。利用者向けの操作は [user-guide.md](./user-guide.md)、リリース作業は [release-checklist.md](./release-checklist.md) を参照してください。

---

## 前提

- Windows 10 / 11（WPF アプリのビルド・実行は Windows のみ）
- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- OpenJTalk を試す場合は、`tools/setup_openjtalk.ps1` の前提（Git・CMake・MSVC C++ ビルドツール）

ソリューションファイル（`.sln`）はありません。プロジェクトごとに `.csproj` を指定して実行します（CI も同じ）。

## ビルド・実行

```powershell
dotnet restore TxtToVoice/TxtToVoice.csproj
dotnet build TxtToVoice/TxtToVoice.csproj -c Release
dotnet run --project TxtToVoice
```

成果物は `TxtToVoice\bin\Release\net8.0-windows10.0.19041.0\` に出力されます。
OpenJTalk のファイルが `TxtToVoice\Data\openjtalk\` に無い場合、Release ビルドで警告が出ます（`TxtToVoice.csproj` の `WarnOpenJTalkMissing`）。

## テスト

| プロジェクト | 対象 | 実行環境 |
|---|---|---|
| `TxtToVoice.Core.Tests` | 辞書・CSV・設定・ログ・SSML・前処理などの純ロジック（net8.0） | Windows / Linux（CI は ubuntu） |
| `TxtToVoice.Tests` | 音声エンジン系（SAPI / WinRT / OpenJTalk） | Windows のみ |

```powershell
dotnet test TxtToVoice.Core.Tests/TxtToVoice.Core.Tests.csproj -c Release
dotnet test TxtToVoice.Tests/TxtToVoice.Tests.csproj -c Release --filter "Category!=RequiresEngine"
```

`Category=RequiresEngine` のテストは `jtalk.dll`・MeCab 辞書・音声モデルの実ファイルが必要なため、通常は除外します（下記ワークフロー参照）。

## 発行（スタンドアロン配布）

```powershell
dotnet publish TxtToVoice/TxtToVoice.csproj -c Release -r win-x64 --self-contained true `
  -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true -o ./publish
```

リリース用ワークフロー（`release.yml`）は、上記に `-p:EnableCompressionInSingleFile=true -p:DebugType=none -p:DebugSymbols=false` を加えて発行し、`tools/setup_openjtalk.ps1` を `publish` に複製して ZIP 化します。

## CI / ワークフロー

| ワークフロー | トリガー | 内容 |
|---|---|---|
| `.github/workflows/build.yml` | `main` への push / PR | Core テスト（ubuntu）、リリースビルドと Windows 依存テスト（`RequiresEngine` 除外、windows） |
| `.github/workflows/release.yml` | `vX.Y.Z` タグ push / 手動実行 | ビルド・テスト確認後、自己完結型 EXE を発行して ZIP を作成し、GitHub Release に添付。`mei_normal.htsvoice` は前バージョンの asset を転用 |
| `.github/workflows/openjtalk-engine-test.yml` | 手動実行 / 毎週月曜 | OpenJTalk のセットアップを実行して `RequiresEngine` テストと音声品質評価用 WAV の生成を行う |

## ソース構成

```
TxtToVoice.Core/                OS 非依存の純ロジック層（net8.0）
  Models/                       AppSettings, DictionaryEntry, PlaybackProfile, QueueEntry,
                                SavePreset, Template, TextRule
  Services/                     DictionaryService（Aho-Corasick 照合）, CsvService, SsmlBuilder,
                                TextPreprocessor, TextRuleLoader, AppSettingsService,
                                PathConfig（通常/ポータブルモードの保存先）, Logger, AuditLogger,
                                OperationalPackService, 各種 Persistence/Service クラス,
                                TtvErrorCode（エラーコード）

TxtToVoice/                     WPF アプリ本体（net8.0-windows10.0.19041.0）
  MainWindow.xaml               メイン画面レイアウト
  MainWindow.*.cs               partial class を機能別に分割
                                （File / Dictionary / Editing / Playback / Queue / History / Settings）
  PlaybackState.cs              再生状態（Idle / Active / Paused）
  Dialogs/                      設定・テンプレート・読みルール・保存進捗などのダイアログ
  Services/                     音声エンジン（ISpeechEngine, SystemSpeechEngine, WinRtSpeechEngine,
                                OpenJTalkEngine, NativeJTalk（P/Invoke）, SpeechEngineFactory, SpeechService）
  Data/                         sample_dictionary.json, text_rules.json（出力先へコピーされる）
  THIRD_PARTY_LICENSES.txt      第三者ライセンス（配布物に同梱必須）

TxtToVoice.Core.Tests/          Core 層のテスト（Golden/ にゴールデンデータ）
TxtToVoice.Tests/               Windows 依存テスト（エンジン系）
tools/                          setup_openjtalk.ps1, create-icon.ps1
poc/OpenJTalkPoC/               OpenJTalk 導入前の技術検証（CI のビルド・テスト対象外）
docs/, release-notes/           文書類、バージョン別リリースノート
```

エンジン種別の定数は `TxtToVoice.Core/Services/SpeechEngineTypes.cs`（`SystemSpeech` / `WinRT` / `OpenJTalk`、既定は `SystemSpeech`）にあります。
`docs/user-guide.md` は `TxtToVoice.csproj` の設定により、配布物へ `操作手順書.md` として同梱されます。

## 保存先パス

保存先は `TxtToVoice.Core/Services/PathConfig.cs` が一元管理します。一覧は [user-guide.md の「データ保存先とファイル構成」](./user-guide.md#16-データ保存先とファイル構成) を参照してください。

## バージョンを上げるとき

[release-checklist.md](./release-checklist.md) の「バージョン・ドキュメント」に従い、`TxtToVoice.csproj` の `<Version>`、`release-notes/`、`CHANGELOG.md`、`docs/backlog.md` を更新します。
