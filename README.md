# 声の広報 テキスト読み上げツール

自治体職員が「声の広報」原稿を読み上げ用に整え、住民向けに聞きやすい音声を再生・保存するための Windows デスクトップアプリです。
読み間違えやすい語句を辞書で補正し、確認したうえで再生、または MP3 / WAV / MP4（AAC）として保存できます。

通常の利用にインターネット接続は不要で、閉域の Windows 端末での運用を前提に作られています。

## 主な機能

- 原稿の入力・読込（直接入力、`.txt` の読込とドラッグ＆ドロップ、テンプレート挿入）
- 読み替え辞書（Aho-Corasick 照合、CSV 入出力、自治体業務向けサンプル辞書）と、正規表現による読みルール
- 辞書補正後のプレビュー（変換箇所の表示・比較表示）
- 読み上げ（再生・一時停止・再開・停止、選択範囲・段落・セクション単位、速度・音量、句読点での自動ポーズ）
- 読み上げ位置のハイライト（SAPI / WinRT、SSML ポーズ ON の間は無効）
- 音声保存（MP3 / WAV / MP4、複数形式の一括保存、保存プリセット）
- 読み上げキュー、読み上げ履歴、再生プロファイル
- 運用パック（辞書・テンプレート・設定の ZIP 書き出し／取り込み）
- 機微データの保存ポリシー（終了時の消去、監査ログ）

## 動作環境

| 項目 | 内容 |
|------|------|
| OS | Windows 10 / 11（WPF アプリのため Windows 専用） |
| ランタイム | 不要（リリース版は .NET ランタイム同梱の自己完結型 EXE） |
| 音声エンジン | Windows 標準の SAPI（既定）/ WinRT（OneCore）、または OpenJTalk（要セットアップ） |
| ネットワーク | 通常利用では不要。OpenJTalk の初回セットアップのみ外部取得が必要（下記） |

## 入手と起動

1. [Releases](https://github.com/YanTKYS/txt2voice/releases) から最新の `TxtToVoice-vX.X.X-win-x64.zip` をダウンロードします。
2. 任意のフォルダに展開し、`TxtToVoice.exe` を起動します。

ZIP には `TxtToVoice.exe`、`Data\`（サンプル辞書・読みルール）、`THIRD_PARTY_LICENSES.txt`、`操作手順書.md`（`docs/user-guide.md` と同内容）、`setup_openjtalk.ps1` が含まれます。

## 基本操作

1. 原稿を入力するか、「ファイルを開く」（Ctrl+O）で `.txt` を読み込みます。
2. 「辞書を適用してプレビュー更新」（Ctrl+P）で、読み替え結果を確認します。
3. 「読み上げ開始」（F5）で再生します。テキストを選択してから F5 を押すと、選択範囲だけを読み上げます。
4. 「音声保存」（Ctrl+S）で MP3 / WAV / MP4 として保存します。

詳しい操作、辞書・テンプレート・キュー・設定、ショートカット一覧は **[操作手順書（docs/user-guide.md）](docs/user-guide.md)** を参照してください。

## 重要な注意事項

### 音声エンジンと OpenJTalk

- 既定は SAPI です。WinRT / OpenJTalk へは「ファイル → 設定」で切り替えます（切替後は音声を選び直してください）。
- エンジンごとの違い（読み上げ位置ハイライトの対応など）は [操作手順書](docs/user-guide.md#音声エンジン) にまとめています。
- OpenJTalk は外部ファイル（`jtalk.dll`・MeCab 辞書・HTS 音声モデル）が必要です。ZIP 同梱の `setup_openjtalk.ps1` を EXE と同じフォルダで実行して配置します。
  - スクリプトは `jtalkdll` をビルドするため、**Git・CMake・MSVC C++ ビルドツールとインターネット接続**が必要です（前提と手順は [操作手順書](docs/user-guide.md#openjtalk-のセットアップ) と、スクリプト冒頭のコメントを参照）。
  - 音声モデル（`mei_normal.htsvoice`）はリリース asset としても配布しています（登録手順は [docs/bootstrap-voice-asset.md](docs/bootstrap-voice-asset.md)）。閉域端末でのセットアップ方法は本リポジトリの文書では確認できていないため、運用に合わせて検証してください。
  - 未セットアップ時に OpenJTalk を選ぶと、起動時にエラーで案内します。

### データの保存と機微データの扱い

- 設定・辞書・テンプレート・キュー・ログ等は既定で `%LOCALAPPDATA%\TxtToVoice\` に保存されます。EXE と同じフォルダに `portable.flag` を置くと、EXE フォルダ配下に保存するポータブルモードになります（書込不可なら通常モードへ自動切替）。一覧は [操作手順書](docs/user-guide.md#16-データ保存先とファイル構成) を参照してください。
- 原稿本文が前回テキスト・最近使ったファイル・読み上げ履歴・キューとして保存される場合があります。実業務データを扱う端末では、「ファイル → 設定 → 詳細」の機微データ保存ポリシー（終了時消去など）を確認してください。詳細は [操作手順書](docs/user-guide.md#機微データ保存ポリシー) を参照してください。

### 未検証・既知の制約

- UI・音声エンジンは Windows 上でのみ動作します。Linux 等で実行できるのは、辞書・設定などの純ロジック部分のテストのみです。
- 音声エンジンのテスト（`RequiresEngine`）は実ファイルが必要なため通常の CI から除外しています。OpenJTalk の動作は専用ワークフロー（手動実行＋週次）とリリース前確認で見る運用です（[リリース前チェックリスト](docs/release-checklist.md)）。
- 音声出力デバイスの選択、辞書エントリのカテゴリ／タグは 1.0 以降へ延期しています（[docs/backlog.md](docs/backlog.md)）。

### ライセンス・第三者権利

- OpenJTalk 関連の構成要素のうち、HTS Voice "Mei" は CC BY 3.0（© 2009-2015 名古屋工業大学、クレジット表示が必要）です。
- 配布物には必ず `THIRD_PARTY_LICENSES.txt`（`TxtToVoice/THIRD_PARTY_LICENSES.txt`）を同梱してください。jtalkdll・Open JTalk・MeCab・HTS Voice "Mei"・NAudio・System.Speech の各ライセンスは同ファイルに記載しています。

## ドキュメント

| 文書 | 内容 |
|------|------|
| [docs/user-guide.md](docs/user-guide.md) | 操作手順書（操作・辞書・設定・保存先・トラブルシューティング） |
| [docs/development.md](docs/development.md) | 開発者向け: 構成、ビルド・テスト・発行、CI |
| [docs/release-checklist.md](docs/release-checklist.md) | リリース前チェックリスト |
| [docs/backlog.md](docs/backlog.md) | 未着手・延期項目 |
| [docs/improvement-proposals.md](docs/improvement-proposals.md) | 改善提案と経緯 |
| [docs/speech-quality-improvement.md](docs/speech-quality-improvement.md) | 読み上げ品質改善の検討メモ |
| [docs/bootstrap-voice-asset.md](docs/bootstrap-voice-asset.md) | 音声モデルのリリース asset 初期登録手順 |
| [CHANGELOG.md](CHANGELOG.md) / [release-notes/](release-notes/) | 変更履歴（過去経緯はここを参照） |

## 開発を再開するとき

```powershell
# ビルド（.NET 8 SDK / Windows）
dotnet build TxtToVoice/TxtToVoice.csproj -c Release

# 純ロジックテスト（OS 非依存）
dotnet test TxtToVoice.Core.Tests/TxtToVoice.Core.Tests.csproj

# Windows 依存テスト（エンジン不要分のみ）
dotnet test TxtToVoice.Tests/TxtToVoice.Tests.csproj --filter "Category!=RequiresEngine"
```

- `TxtToVoice.Core/`: OS 非依存の純ロジック層（辞書・CSV・設定・SSML・ログ）
- `TxtToVoice/`: WPF アプリ本体（UI・音声エンジン）
- `TxtToVoice.Core.Tests/`, `TxtToVoice.Tests/`: 上記に対応するテスト
- `tools/`: OpenJTalk セットアップとアイコン生成スクリプト、`.github/workflows/`: CI・リリース

ソース構成の詳細、実行・発行手順、CI の内容は [docs/development.md](docs/development.md) を参照してください。リリース手順は [docs/release-checklist.md](docs/release-checklist.md) に従います。
