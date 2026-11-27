# クリティカルラウンジ（Critical Lounge・GitHub Pages）

集中治療を、臓器ごとのデスク（呼吸・循環・神経）で学ぶサイト。
[Clinical Lounge](https://kwatanabe1028-star.github.io/Clinical-Lounge/) の姉妹サイトで、作り（部品・書体・ページの型）は同じ。違うのは名前と配色（深い青）だけ。

公開 URL: `https://kwatanabe1028-star.github.io/Critical-Lounge/`（ルートの `index.html` から `portal/index.html` へ転送）

## 公開のしくみ

このフォルダは独立した Git リポジトリ（`Critical-Lounge`）。`main` へ push すると `.github/workflows/deploy-pages.yml` が公開する。
Pages の Source は「GitHub Actions」。ワークフローの `pages: write`・`id-token: write` を消さないこと（Clinical Lounge で過去に事故あり）。

```sh
gh run list --limit 1
curl -s https://kwatanabe1028-star.github.io/Critical-Lounge/portal/desks.json | head -3
```

## Clinical Lounge との違い

| ファイル | 違い |
|---|---|
| `assets/lounge.css` | ① 色トークンの値を青系に差し替え（変数名は `--lg-green` などのまま。値が青）② 末尾の「Critical Lounge の配色」ブロックで、ヘッダー（紺）・固定の目次（青）・パンくずとページの見出し（画面の端まで青の帯）を白抜きの文字にする ③ 姉妹サイトへのボタン（`.lg-sister`）は行き先の Clinical の緑に白抜き |
| `assets/lounge.js` | ロゴ・パンくず・フッターの名前、フッターのリンク、ヘッダーの姉妹サイトへのリンク（`a.lg-sister`。Clinical 側にも同じ形で Critical へのリンクがある） |
| `assets/tocbar.css` | 影の色だけ |
| `portal/index.html` | 題・説明文・検索の例、入口の大きな見出しの帯を青にして白抜き（入口の見た目はこのファイルの中に書いてあるため） |

Clinical Lounge 側の共通ファイルを直したら、色・名前以外の差分をこちらにも写す。`lounge.css` 末尾の配色ブロックと、`portal/index.html` の入口の青い帯は写さない（Critical だけのもの）。

## ページの作り方

lounge-page スキル（`~/.agents/skills/lounge-page`）で作る。作業ファイルは隣の `クリティカルラウンジ_tools/<slug>_tests/` に置き、このリポジトリには入れない。
デスク・ページの追加は `portal/desks.json` と `news.json` を直し、`python3 portal/sync_manifest.py` を実行する。
