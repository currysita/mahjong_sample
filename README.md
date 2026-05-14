# mahjong_sample

.NET 10 を使ってドメイン駆動設計（DDD）の開発プロセスを体得するための学習プロジェクトです。  
麻雀ゲームは題材であり、ゴールではありません。

## 技術スタック

| 項目 | 内容 |
|------|------|
| 言語・フレームワーク | C# / .NET 10 |
| UI | Blazor WebAssembly |
| テスト | xUnit |
| 永続化 | SQLite / JSON |

## ソリューション構成

```
src/MahjongSample/
├── MahjongSample/             ← Blazor WebAssembly層
├── MahjongSample.Application/ ← アプリケーション層
├── MahjongSample.Domain/      ← ドメイン層
└── MahjongSample.Tests/       ← テスト層（xUnit）
```

## Credits / 使用素材

本プロジェクトでは、以下の素材を利用させていただいています。

- **麻雀牌画像**: [麻雀豆腐](https://majandofu.com/) 様
  - [麻雀画像の無料素材まとめ](https://majandofu.com/mahjong-images)
