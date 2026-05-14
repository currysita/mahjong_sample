# mahjong_sample プロジェクト概要

## 目的

.NET 10 を使ってドメイン駆動設計（DDD）の開発プロセスを体得する。  
麻雀ゲームは学習の題材であり、完成させることはゴールではない。

## 開発方針

- アジャイル（スプリント駆動）で進める。スプリント期間は1週間
- 各スプリントの成果物は「動くコード」と「設計ドキュメント」
- DDD の各概念（値オブジェクト・エンティティ・集約・ドメインサービス・リポジトリ）を実践を通じて学ぶ

## 技術スタック

| 項目 | 内容 |
|------|------|
| 言語・フレームワーク | C# / .NET 10 |
| UI | Blazor WebAssembly（Sprint 002 で決定） |
| テスト | xUnit |
| 永続化 | SQLite（EF Core or Dapper）、JSON（System.Text.Json） |
| ソース管理 | Git / GitHub |
| シェル | PowerShell 7 |

## ソリューション構成

```
src/MahjongSample/
├── MahjongSample.slnx
├── MahjongSample/             ← Blazor WebAssembly層
├── MahjongSample.Application/ ← アプリケーション層（ITileRenderer等）
├── MahjongSample.Domain/      ← ドメイン層（他層に依存しない）
└── MahjongSample.Tests/       ← テスト層（xUnit）
```

依存方向：`Web → Application → Domain`、`Tests → Domain・Application`  
`Domain` は何にも依存しない。これがDDDの核心。

## ブランチ戦略

| ブランチ | 用途 |
|---------|------|
| `main` | 動くコードだけ置く（常に安定） |
| `develop` | 開発の主軸ブランチ |
| `feature/xxx` | 機能単位の作業ブランチ |
| `fix/xxx` | バグ修正ブランチ |
| `docs/xxx` | ドキュメント作業ブランチ |

作業完了後：`feature/xxx` → `develop` にマージ、動作確認後 `develop` → `main` にマージ。

タグはリリース時点のマークに使用する（開発作業には使わない）。

## ドメイン構成（未確定）

麻雀の主要なドメイン概念：

```mermaid
graph TD
    Tile[牌 Tile\n値オブジェクト]
    Hand[手牌 Hand\n集約候補]
    Wall[山牌 Wall\n集約候補]
    Player[プレイヤー Player\nエンティティ候補]
    Game[ゲーム Game\n集約ルート候補]

    Game --> Player
    Game --> Wall
    Player --> Hand
    Hand --> Tile
    Wall --> Tile
```

## スコープ

| 対象 | 方針 |
|------|------|
| AI対戦 | 対象外 |
| UI | Blazor WebAssembly（視覚的表現を重視） |
| 完全なゲームループ | 任意（DDD学習が主目的のため） |
| 永続化（SQLite / JSON） | 対象内（リポジトリパターン学習のため） |

## ディレクトリ構成

```
mahjong_sample/
├── Claude.md                          # このファイル
├── このディレクトリの目的.md
├── ビジョンと目標.md
├── ディレクトリ構成案.md
├── 教訓/
├── スプリント計画/
│   ├── スプリント計画の立て方/
│   ├── プロダクトバックログ.md
│   └── s001/ s002/ ...
├── 設計/
│   ├── 用語集/
│   ├── ドメインモデル/
│   └── レイアウト検討/
└── src/
    └── MahjongSample/
```

## ドキュメント規約

- ドキュメントは **Markdown** で記述する
- 図・関係図は **Mermaid** を使用する
- ファイル名・ディレクトリ名は **日本語可**（パスに日本語を含む環境で動作確認済み）

### 教訓ファイルの命名規則

`教訓/` ディレクトリのファイルは以下の形式で命名する：

```
教訓XX_タイトル.md
```

- `XX` は2桁の連番（01, 02, 03 ...）
- 連番により蓄積順と総数が一目でわかる
- タイトルは内容を端的に表す日本語

## 環境

- OS：Windows 11
- パス：日本語を含むパスを使用している（例：`OneDrive\プロジェクト\個人プロジェクト\mahjong_sample`）

### 使用可能なシェルとツール

| ツール | バージョン | 日本語パス | 用途 |
|--------|-----------|-----------|------|
| PowerShell | 7.6.1 | ✅ 安全 | ファイル操作・コマンド実行・全般 |
| Bash (WSL) | 5.2.21 | ❌ 文字化けリスク | 使用しない |
| dotnet CLI | 10.0 | ✅ 安全 | ビルド・テスト・プロジェクト管理 |
| git | 2.54.0 | ✅ 安全 | バージョン管理 |

### シェルの使い分けルール

- **シェルは PowerShell 7 のみ使用する**
- Bash は日本語パスを含むディレクトリ・ファイル名の操作で文字化けが発生するため使用しない
- PowerShell 7 の構文で記述すること（`$env:VAR`、バッククォートによる改行など）

### Claude Code ツールの日本語パス対応

| ツール | 日本語パス | 備考 |
|--------|-----------|------|
| Read | ✅ 安全 | |
| Write | ✅ 安全 | |
| Edit | ✅ 安全 | |
| Glob | ✅ 安全 | |
| Grep | ✅ 安全 | |
| PowerShell | ✅ 安全 | |
| Bash | ❌ 使用しない | 日本語パスで文字化けの既知バグあり |

## ⚠️ 重要：settings.local.json の管理ルール

**`/add-dir` コマンドを絶対に使用しないこと。**

`/add-dir` コマンドは `settings.local.json` の `additionalDirectories` に自動書き込みを行うが、日本語パスを正しく扱えずに文字化けする（Claude Code の既知バグ）。`settings.json` に書いても同様に文字化けする。ファイルの種類は関係ない。

- `additionalDirectories` の変更は **Write/Edit ツールで直接 JSON を編集する**
- ファイルが文字化けしていたら Write ツールで書き直す
- 詳細は [教訓001](教訓/教訓001_settings.local.jsonの文字化けに注意.md) を参照

## 参考リンク

- [ビジョンと目標](ビジョンと目標.md)
- [プロダクトバックログ](スプリント計画/プロダクトバックログ.md)
- [スプリント計画の立て方](スプリント計画/スプリント計画の立て方/スプリント計画の立て方.md)
- [牌表示方法検討](設計/レイアウト検討/牌表示方法検討.md)
- [コード用語対応表](設計/用語集/コード用語対応表.md)
- [GitHubリポジトリ](https://github.com/currysita/mahjong_sample)
