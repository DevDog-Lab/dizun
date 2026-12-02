# DIZUN（ディズン）

[English](README.md)

**macOS向け 圧縮・解凍・画像最適化アプリ — 開発中・未配布**

DIZUN は、日本語ファイル名の文字化けと OS 間のファイル交換を静かに、確実に扱うための macOS ネイティブアプリです。テレメトリも広告もネットワーク通信もありません。

| 圧縮・解凍 | 設定 |
| :---: | :---: |
| <img src="Assets/readme-archive-ja-transparent.png" width="440" alt="DIZUN の日本語版圧縮・解凍画面"> | <img src="Assets/readme-settings-ja-transparent.png" width="344" alt="DIZUN の日本語版画像最適化設定"> |

> 「固める。開く。迷わない。」はタグライン候補であり、正式決定ではありません。

## 名前の仕掛け

小文字の **`unzip`** を180度回転させると **`dizun`** と読める——この視覚的な反転を名前の核にしています。回転が「逆の操作」を象徴するように、解凍（unzip）と圧縮（zip）の双方向をひとつの名前に込めています。

## 実装済みの機能

すべて下記の検証状況のとおり動作することを確認したものだけを記載します。

### ZIP 圧縮・解凍（独自エンジン）

- 圧縮: Store / Deflate、ZIP64、16MB超のストリーミング書き込み、既存ファイルの上書き防止付き排他作成
- 解凍: UTF-8フラグ優先・CP932自動検出・手動指定、Info-ZIP Unicode Path extra 対応、CRC・サイズ検証
- 文字コード: 圧縮時に UTF-8（NFC正規化）または CP932（Windows互換）を選択。CP932で表現できない名前は明確にエラー
- `__MACOSX/` 等の macOS ジャンクを圧縮・解凍の両面でスキップ
- 暗号化 ZIP: **AES-256（WinZip拡張）** と **ZipCrypto** に対応。暗号化圧縮ではエントリ名・構成が平文で見えないよう自動的に二重ZIP化し、DIZUNでは自動アンラップ
- 外部ツール交叉検証: 7-Zip 26.00・Info-ZIP unzip・ditto・python zipfile と双方向で内容一致を確認

### 多形式アーカイブ（tar・7z・RAR・LZH）

ZIP 以外の形式は、SHA 固定・依存完全固定でビルドした libarchive（+liblzma）を同梱して扱います。安全契約（パス検査・上書き禁止・サイズ上限・リンク無効化）は ZIP エンジンと同一です。

| 形式 | 作成 | 解凍 | プレビュー |
| --- | --- | --- | --- |
| TAR / TAR.GZ / TAR.BZ2 / TAR.XZ | ✓ | ✓ | ✓ |
| 7z | ✓ | ✓ | ✓ |
| RAR / RAR5 | — | ✓ | ✓ |
| LZH / LHA | — | ✓（CP932日本語名対応） | ✓ |
| 単体 .gz / .bz2 / .xz | — | ✓（中身がtarなら自動判別） | ✓ |

- 形式は拡張子でなく**中身（マジックバイト）で判定**。偽装拡張子はプレビューで通知
- 圧縮時の形式選択はポップアップで **ZIP 既定・セッション限り**（起動し直すと常に ZIP に戻る）
- 暗号化 7z/RAR・分割アーカイブ・SFX には対応せず、検出時に説明を表示（対応とは呼びません）
- Finder 統合（ダブルクリック・右クリックの「DIZUNで解凍」）も全対応形式に拡大

### 画像最適化

<img src="Assets/readme-images-ja-transparent.png" width="560" alt="DIZUN の画像最適化タブ。長辺上限、目標サイズ、元画像の設定">

- PNG: テキスト/EXIF系チャンク削除、IDAT再圧縮（スキャンラインはバイト完全一致）
- JPEG: EXIF/XMP/IPTC/COM削除、スキャンデータは逐語コピー（画素ビット完全一致）。orientation は事前に画素へ焼き込み
- 長辺上限リサイズ、JPEG目標サイズ（KB以下）探索、元画像のゴミ箱退避（設定可）
- 安全策: 必ず小さくなる場合のみ置換、一時ファイル→検証→アトミック置換

### Mac らしい操作

- ドロップレット窓: ファイルをドロップするだけ。ZIP は解凍、画像は最適化、ほかは圧縮
- Finder統合: `.zip` ダブルクリック解凍、右クリックサービス（DIZUNで圧縮 / 圧縮（暗号化）/ 解凍）、Dockアイコンへのドロップ（未起動ピン留めも対応）
- 解凍前プレビュー: 内容一覧・文字コード手動切替（自動判定結果つき）・暗号化/未対応方式の警告
- UI言語: 日本語 / English 切替（即時反映）
- CLI: `dizun pack / unpack / list / selftest`

### 安全性の設計

- Zip Slip 防御（絶対パス・`..`・ドライブ文字・バックスラッシュ）、symlink スキップ
- **既存ファイルは絶対に上書きしない**（衝突時は自動ユニーク名）
- zip bomb 対策: 膨張比上限・総量キャップ・件数リミット・事前容量バジェット
- キャンセル時は自己作成分をクリーンアップ、quarantine 属性は継承
- 通常解凍ではファイル本文のバイト列を変更しません（テキスト変換は別機能としてのみ構想中）

## 検証状況と互換性

| 項目 | 状況 |
| --- | --- |
| 独自テスト | XCTest 35シナリオ全合格（暗号化・文字化け・防御系・多形式ラウンドトリップを含む） |
| 同梱エンジンの上流テスト | libarchive を検証構成でビルドし、**上流テスト 1152/1152 合格**を確認 |
| Mac 上での相互運用 | 7-Zip / Info-ZIP unzip / ditto / python zipfile / macOS標準tar と双方向で内容一致を確認済み |
| **Windows 実機での相互試験** | **未検証**（ゲートD）。Windows 実機での開封・作成を保証する記述は、実機検証が完了するまで行いません |
| 配布 | 未実施（コード署名・notarization は未実施。現在はソースからビルドして利用） |

CP932 モードは「日本語環境の Windows 受信者」向けの前提です。7-Zip on Mac が CP932 ZIP の展開に失敗するのは Mac 側ロケールの制約であり、日本語ロケールの Windows では CP932 がシステム既定のため動作する系統です（実機検証は上表のとおり未実施）。

## 動作環境・ビルド

- macOS 14 以降、Apple silicon
- ビルド: Xcode 27.2 ツールチェーンで `./scripts/build-app.sh`（SwiftPM リリースビルド → `/Applications/DIZUN.app` へインストール。多形式エンジンの XCFramework が無い場合は `scripts/vendor/build-vendor.sh` が自動で生成します。前提として `research/` に監査済みクローン（xz v5.8.4・libarchive 固定SHA）が必要です）
- テスト: `swift test`

## プライバシー

実行時にテレメトリ・広告・解析・アップデート確認・外部API呼び出しは一切ありません。すべての処理がローカルで完結します。

## ドキュメント

- [ブランドコンセプト](docs/DIZUN_BRAND_CONCEPT.md)
- [製品仕様](docs/SPEC.md)
- [アーキテクチャ決定記録](docs/ARCHITECTURE_DECISION.md)
- [OSS監査](docs/OSS_AUDIT.md)
- [作業ログ](docs/WORK_LOG.md)
- [セキュリティ方針](SECURITY.md)
- [開発参加ガイド](CONTRIBUTING.md)
- [第三者ライセンス](THIRD_PARTY_NOTICES.md)

## 開発体制・ライセンス

Orca で統括し、Claude Code が調査・設計・実装・テスト・ローカルコミットを担当します。難所の調査・設計に限って Codex を利用します。

独自コードは MIT ライセンスで公開する方針です。ZIP エンジン（DizunCore）と画像最適化（DizunImage）は外部コードに依存しません。多形式対応のために libarchive（BSD系・ファイル単位の帰属）と liblzma（0BSD）を固定リビジョンから静的リンクしています。既存 OSS を利用する場合はそれぞれのライセンスと表示条件を守ります。[LICENSE](LICENSE)、[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) を参照してください。
