# 買い物メモアプリ

## 概要

夫婦で利用するシンプルな買い物メモアプリです。

「メモアプリより手軽」をコンセプトに開発します。

スマホ(PWA)をメインターゲットとし、必要最低限の機能から開発します。

---

## 技術スタック

### Backend

- PHP 8.x
- PDO
- MySQL

### Frontend

- HTML5
- Tailwind CSS
- Vanilla JavaScript

### Server

- さくらレンタルサーバー

### PWA

- manifest.json
- Service Worker

---

## ドキュメント

| ファイル             | 内容                  |
| -------------------- | --------------------- |
| docs/requirements.md | 要件定義              |
| CLAUDE.md            | Claude Codeへのルール |
| TODO.md              | 開発タスク            |

---

## ディレクトリ構成

```
shopping-memo/
│
├── app/
├── config/
├── docs/
├── public/
├── sql/
│
├── README.md
├── CLAUDE.md
└── TODO.md
```

---

## 開発方針

- MVPを最優先
- シンプルさを重視
- スマホファースト
- 保守しやすいコードを書く
- 小さな単位で開発する

---

## 今後追加予定

- PWA改善
- 通知
- バーコード読み取り
- レシピ連携
- AI提案
