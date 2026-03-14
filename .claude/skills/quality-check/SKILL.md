---
name: quality-check
description: SQLコーディング規約のチェックと自動修正
---

# SQLコーディング規約

## フォーマットルール
- インデントは半角スペース2つ
- 予約語は小文字（select, from, where等）
- カンマは行頭に配置
- 1行の文字数は100文字以内

## 命名規則
- エイリアスは意味のある短い名前（imp, click等）
- CTEは処理内容がわかる名前（impressions, clicks等）
- View作成時は必ずDB名称から記載する