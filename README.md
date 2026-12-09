# atelier-legal

Public legal & support pages for the **Atelier** iOS app, served via GitHub Pages.

- `privacy.html` — Privacy Policy (JA / EN / KO / FR / ES / IT / DE)
- `terms.html` — Terms of Use (JA / EN / KO / FR / ES / IT / DE)
- `support.html` — Support & FAQ (JA / EN / KO / FR / ES / IT / DE)
- `index.html` — Landing

Live: https://atelier-legal.glspace.co.jp/ (旧址 https://gyougi.github.io/atelier-legal/ 301→自定义域名)

Contact: contact@glspace.co.jp

## 言語

韓・仏・西・伊・独は App 1.9（2026-12）で足した。各頁は日→英→五言語の順に縦に並び、頭の言語目次（`.lang-index`）から飛ぶ。
五言語の区間は `<div lang="xx">` で包んである（韓国語の字体と折り返しはそこに掛かる）。
⚠️ 日英の本文を直したら**五言語の同じ所も直す**（頁は普通に出るので、片方だけ直っても気づけない）。

## 連絡先はどこに書いてあるか

この站には生成スクリプトが無いので、住所は**頁の中に素で**在る。
`contact@glspace.co.jp` を変えるときは、次の全部を直すこと ──
一つ直し忘れても頁は普通に出るので、**字面でも検査でも分からない**。

- `privacy.html`（14 件）
- `support.html`（15 件）
- `terms.html`（14 件）
- `README.md`（上の Contact の行）

見落としを確かめる一行:

```bash
grep -rn 'glspace\.co\.jp' . --include='*.html' --include='*.md' | grep -v contact@
```
