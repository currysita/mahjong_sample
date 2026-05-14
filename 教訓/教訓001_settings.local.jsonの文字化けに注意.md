# settings.local.json の文字化けに注意

## 発生した問題

`.claude/settings.local.json` の `additionalDirectories` に日本語パスが文字化けして書き込まれた。

```json
"c:\\Users\\YasudaTadashi\\OneDrive\\プロジェクト\\個人プロジェクト\\mahjong_sample\\スプリント計画"
```

が以下のように化けた：

```json
"c:\\Users\\YasudaTadashi\\OneDrive\\?v???W?F?N?g\\?l???v???W?F?N?g\\mahjong_sample\\?X?v?????g?v??"
```

## 原因

`/add-dir` コマンドが実行されると `.claude/settings.local.json` の `additionalDirectories` に自動追記される。  
この自動追記処理が日本語パスを正しくUTF-8で扱えない。これはClaude Codeの既知バグ（Issue #36464）。

## 教訓

- `/add-dir` コマンド実行後は `settings.local.json` が文字化けして上書きされる
- 日本語パスを含むプロジェクトでは `additionalDirectories` を自動書き込みに任せてはいけない
- **`allow` への自動追記も同じバグが発生する**。コマンドを実行するたびに `allow` に追記され、その際に `additionalDirectories` も文字化けして上書きされる
- `settings.local.json` は手動管理を基本とし、変更があったら即確認する

## 対処法

**`/add-dir` コマンドを絶対に使わない。**  
`settings.local.json` でも `settings.json` でも、自動書き込みが発生した瞬間に文字化けする。ファイルの種類は関係ない。

### allow の管理

個別コマンドを許可すると `allow` に自動追記が発生し、その都度文字化けする。  
**ワイルドカード形式で許可することで自動追記を防ぐ。**

```json
{
  "permissions": {
    "allow": [
      "PowerShell(*)"
    ]
  }
}
```

### additionalDirectories の管理

Write/EditツールでJSONファイルを直接編集する。  
Claude CodeのWrite・Editツール自体はUTF-8で正しく書き込める。

### 文字化けが発生したら

Write/Editツールでファイルを直接書き直す。

## 参考

- [Issue #36464: UTF-8 surrogate encoding error on Windows with non-ASCII directory paths](https://github.com/anthropics/claude-code/issues/36464)
- [Issue #14097: /add-dir replaces additionalDirectories instead of appending](https://github.com/anthropics/claude-code/issues/14097)
