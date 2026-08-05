# 旅の記録

管理画面から記事を書ける個人ブログ。GitHub Pages（Jekyll）で動く。

- 公開URL: https://2026justeco-crypto.github.io/travel/
- 管理画面: https://2026justeco-crypto.github.io/travel/admin/

## 仕組み

```
管理画面で書く → GitHubに保存 → GitHub Pagesがページを作り直す → 公開
```

サーバーを常時動かす必要がないので費用はかからない。閲覧者が来たときに計算をせず、できあがったHTMLを渡すだけのため。

## 使っているもの

| 部品 | 役割 |
|---|---|
| Jekyll | Markdownからページを作る（GitHub Pages標準） |
| Sveltia CMS | ブラウザ上の管理画面（Netlify/Decap CMSの後継） |
| GitHubのアクセストークン | 管理画面へのログイン |

## ログイン方法

管理画面を開くと、ログインを求められる。GitHubで発行した**ファイングレインド個人アクセストークン**を貼り付ける。

必要な権限は最小限：

- Repository access: このリポジトリのみ
- Repository permissions: **Contents = Read and write**

トークンはブラウザに保存される。共用の端末では使わないこと。

## ファイル構成

```
_config.yml        Jekyllの設定（URLやパーマリンク）
_data/site.yml     サイト名と説明（管理画面から編集できる）
_layouts/          ページの型
_posts/            記事の本体
admin/             管理画面（index.html と config.yml）
assets/style.css   見た目
```

## 記事の追加

管理画面から追加するのが基本。ファイルを直接置く場合は `_posts/YYYY-MM-DD-slug.md` の名前で、先頭に次を書く。

```yaml
---
title: "タイトル"
date: 2026-08-05 21:00:00 +0900
description: "一覧に出る短い説明"
tags:
  - タグ名
---
```
