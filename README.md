# Leverages HR Evaluation Dashboard

レバレジーズ人事評価制度を自社運用するための評価ダッシュボード(プロトタイプ)。
単一HTMLで動作する静的サイト。GitHub Pages / Vercel どちらにもそのままデプロイ可能。

## ローカルで開く

```bash
# そのままブラウザで index.html を開く、または
npx serve .
```

## GitHub Pages へのデプロイ

```bash
git init
git add .
git commit -m "init: HR dashboard"
git branch -M main
git remote add origin https://github.com/<user>/<repo>.git
git push -u origin main
```

1. GitHub リポジトリ → **Settings** → **Pages**
2. **Source**: `Deploy from a branch`
3. **Branch**: `main` / `/ (root)` を選択 → Save
4. 数分後に `https://<user>.github.io/<repo>/` で公開

## Vercel へのデプロイ

### 方法A: ダッシュボードから (推奨)
1. [vercel.com/new](https://vercel.com/new) を開く
2. GitHub リポジトリを Import
3. Framework Preset: **Other** (自動検出される)
4. Deploy → `https://<project>.vercel.app`

### 方法B: CLI
```bash
npm i -g vercel
vercel        # 初回: プロジェクト作成
vercel --prod # 本番デプロイ
```

## 構成

| ファイル | 役割 |
|---|---|
| `index.html` | ルート (Vercel/GH Pages がそのまま配信) |
| `dashboard.html` | 同内容 (旧ファイル名で参照する場合のため保持) |
| `vercel.json` | Vercel 設定 (静的配信、cleanUrls) |
| `package.json` | ローカル開発用 (`npm run dev`) |

## 機能

- タブ切替 (評価サマリ / 対象者 / グレード / MBO / バリュー / 360° / 1on1 / キャリブレ / 報酬 / 設定)
- 検索・部門/グレード/評語/状態フィルタ
- 従業員行クリック → 個人詳細モーダル (MBO・昇格要件・360°・1on1ログ)
- CSV エクスポート
- 報酬シミュレーション (スライダー連動)
- URL に状態保存 → そのままリンク共有可能
- スナップショットHTML保存
