# UUID Generator

- **スラグ**: uuid-generator
- **カテゴリ**: I:utility
- **配分バケット**: practical
- **スコア**: F=10 N=5 V=8 FUN=4 R=1 / 総合=8.1

## 機能要旨

`crypto.randomUUID` を用いた UUID v4 生成と、タイムスタンプ48bit + ランダム74bit の簡易 UUID v7 をブラウザ内で生成。個数 (1/10/50/100)・ハイフン有無・大文字小文字を切替え、一括コピー / 個別コピーに対応。直近5件の生成設定を localStorage に履歴保存する。

## 使い方

1. バージョン (v4 / v7)・個数・ハイフン有無・大小文字を設定
2. 「生成する」ボタン（または Ctrl+Enter）で結果一覧表示
3. 各行右の「コピー」または「全件コピー」でクリップボード転送
4. 履歴は自動で最新5件保存され、再起動時に最新設定を復元

## localStorage キー一覧

- `uuid-generator:history` — 直近5回の生成設定 JSON 配列 (`{ver, n, hyphen, casing, at}`)

## ビジュアル要件 (v1.2)

- violet-900 → fuchsia-950 グラデ背景
- 生成ボタンにグロー pulse アニメ
- 各 UUID 行が `fade-in-up` でカスケード登場（i*8ms ディレイ）

## アクセシビリティ最低限 (v1.2)

- 全 select / button に `aria-label`
- 結果一覧 `aria-live="polite"`
- Toast `role="status"`
- Tab キーで全要素到達可・Ctrl+Enter で生成

## 外部依存

- Tailwind CDN のみ
- 外部 API なし（`crypto.randomUUID` / `crypto.getRandomValues` のブラウザ標準のみ）

## 起動方法

`index.html` をブラウザで開く。
