# convenience-vs-shrine 設計書

## ディレクトリ構成

```
convenience-vs-shrine/
├── PROMPT.md
├── README.md
├── CONVERSATION.md
├── Dockerfile
├── docker-compose.yml
├── nginx.conf
├── .gitignore
├── doc/
│   └── design.md
└── src/
    ├── index.html
    ├── summary.html
    ├── narration-script.json
    └── data/
        ├── prefectures.json       # 47都道府県のコンビニ数・神社数・人口
        ├── japan.geojson          # 日本地図 GeoJSON（フル解像度、13MB）
        └── japan-simple.geojson   # 日本地図 GeoJSON（簡略版、605KB）
```

## 使用ライブラリ

| ライブラリ | バージョン | 用途 |
|-----------|-----------|------|
| D3.js | v7 (CDN) | 日本地図SVGレンダリング、GeoJSON投影 |
| nginx | alpine | 静的ファイル配信 |

## コンテナレベルのデータフロー

```mermaid
graph LR
  Browser -->|HTTP GET :8888| Nginx
  Nginx -->|serve static| HTML[index.html / summary.html]
  Nginx -->|serve data| GeoJSON[japan-simple.geojson]
  Nginx -->|serve data| PrefData[prefectures.json]
  HTML -->|fetch| GeoJSON
  HTML -->|fetch| PrefData
```

## モジュールレベルのデータフロー

```mermaid
graph TD
  A[prefectures.json<br>47都道府県データ] --> B[buildMap<br>D3 SVGパス生成]
  A --> C[buildRanking<br>神社/10万人ランキング計算]
  D[japan-simple.geojson<br>地図データ] --> B
  B --> E[SVG地図表示<br>#map-svg]
  C --> F[ランキングDOM生成<br>#rank-list]

  G[requestAnimationFrame loop] --> H{elapsed time}
  H -->|t >= 1.6s| I[カウントアップ開始<br>conv: 10,384/s<br>shrine: 9,007/s]
  I -->|conv >= 57,109| J[LOCKEDエフェクト<br>convカウント停止]
  I -->|shrine > 57,109| K[OVERTAKE!フラッシュ演出]
  I -->|shrine >= 81,067| L[WIN!トリプルフラッシュ]
  L -->|t >= 12.3s| M[colorMap<br>都道府県カラーリング]
  M -->|t >= 14.3s| N[spawnDots<br>Canvasドットアニメーション]
  L -->|t >= 13.0s| F
```

## アニメーションタイムライン

| 時間 | フェーズ | 内容 |
|------|---------|------|
| 0.0s | INTRO | タイトル・副題フェードイン |
| 1.6s | RACE | コンビニ(10,384/s)・神社(9,007/s)カウントアップ開始 |
| 7.1s | CONV_END | コンビニ 57,109 確定・LOCKED表示 |
| 7.9s | OVERTAKE | 神社がコンビニを追い抜く・フラッシュ演出 |
| 10.6s | SHRINE_END | 神社 81,067 確定・WIN!トリプルフラッシュ |
| 11.4s | MAP | 都道府県カラーリング（staggered, 47×40ms） |
| 13.4s | DOTS | Canvasドット描画開始（赤285個・青200個） |
| 12.1s | RANKING | ランキング表示（staggered, 7×150ms） |

## カラー設計

| 要素 | 色 | 意味 |
|------|-----|------|
| コンビニ | `#00BFFF` (シアン) | 現代・便利 |
| 神社 | `#FF4444` (赤) | 伝統・神聖 |
| コンビニ優勢県 | `#003a5c` / `#0059a0` | 都市部 |
| 神社優勢県 | `#3a0000` / `#7a0000` | 地方部 |
| WIN表示 | `#FFD700` (ゴールド) | 勝者 |
