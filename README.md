# Whitebox（ads-graduation-app）

Whitebox は、クライアントの PC しか使えない現場で、会計の調べ方を手元で設計するための道具です。画面の説明文は「切り口の蓄積 — AI Driven School 卒業制作」。説明ページでは、使う人を、先方の PC と会計システムの中で作業する独立した公認会計士として書いています。公開ビルドに入っている会社は、架空の A社だけです。

## 動かし方

起動スクリプトも package.json もありません。中身は Next.js の静的書き出しで、リンクと資産はすべて `/ads-graduation-app/` 始まりです。HTML をファイルのまま開くと、スタイルとスクリプトは当たりません。

このディレクトリが URL パス `/ads-graduation-app/` に載るように、静的なファイルサーバで開きます。クローン先のフォルダ名が `ads-graduation-app` なら、その親ディレクトリで次を実行します（このコマンドはリポジトリには無い）（推測）。

```
python3 -m http.server 8000
```

開く URL は `http://127.0.0.1:8000/ads-graduation-app/` です。

- `/ads-graduation-app/` … 会社を選ぶ。「新しい会社を作る」は無効
- `/ads-graduation-app/about/` … 制約と作り方
- `/ads-graduation-app/c/demo-a/` … A社（架空・デモ用）
- 切り口は `/ads-graduation-app/c/demo-a/t/<id>/`（id は下の4フォルダ）

説明ページの記載どおり、この公開ビルドでは相談パネルと保存は動きません。

## 中身

- `index.html` … トップ（会社選択）
- `about/` … 説明ページとスクリーンショット（dashboard.png、track.png、chat.png）
- `c/demo-a/t/` … 架空の A社の切り口4つ（未払金 `demo-a-ledger`、仕訳の承認 `demo-a-approval`、CF `demo-a-cf`、停止した旧アカウント `demo-a-frozen`）
- `_next/` … Next.js の JS、CSS、フォント
- `fonts/OFL.txt` … 見出しフォント（WB Mincho）のライセンス。再生成手順が指す `scripts/subset-font.sh` は、このリポジトリに無い
- `icon.svg`、`.nojekyll`（空ファイル）、`404.html`
- 各ページの `index.txt` は、同じ HTML の RSC ペイロード。アプリのソースは置いていない

## どこで動いているか

公開 URL はファイルにありません。`.nojekyll` とパス接頭辞 `/ads-graduation-app/` から、GitHub Pages のプロジェクトサイトとして出している（推測）。

ワークフローファイルは置いていない。定期実行の定義はファイルから見つからない。

画面の JS は `/api/chat`、`/api/companies/`、`/api/tracks/`、`/api/tracks/propose`、`/api/unknowns/propose`、`/api/deliverables/propose` を呼びます。その API の実装は、この静的書き出しにはありません。

説明ページの「企画時の図解（2026年8月）」は、別の公開ページ（パス `ads-graduation-2026`）へのリンクです。

## 詳しい記録

`docs/` は置いていない。説明の本文は [about/index.html](about/index.html)（画面は `/about/`）です。フォントの出典は [fonts/OFL.txt](fonts/OFL.txt) です。
