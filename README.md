# research-poster-coach — 研究・実験ポスター・コーチ（A4縦）

千葉工業大学 web3/AI概論・最終発表 **CHIBATECH PROTOTYPE（2026-07-16）** 用の、実験・検証の **A4縦研究ポスター** を Claude Code と対話しながら仕上げるスキル。

姉妹スキル [research-report-coach](https://github.com/kou-uni/research-report-coach)（5分リサーチ報告）と同じUX・同じDNA（違和感の原点／予想が外れたこと／n・誤差・ベースライン／図が主役）。出力が「掲示ポスター（A4縦・印刷PDF）」である点が違う。

- 違和感 → 問い・仮説 → **結果（分水嶺・図/n/誤差）** → 実験設計 → **予想が外れたこと（差別化）** → 次の問い
- 埋める順は **03 結果 → 05 予想が外れたこと → 01 違和感**
- 裸の数字禁止（n・ばらつき必須）／ベースライン必須／図が主役
- 成果物＝`poster.html`（A4縦・Apple/glass）を穴埋め → **Cmd+P で A4縦PDF**

## 中身
```
research-poster-coach/
  SKILL.md                        … 本体（トリガー・原則・設計思想）
  references/
    poster-phases.md              … Phase・埋める順・🐧一言・アドオン
    poster-format.md              … 穴埋め・図・A4印刷(PDF)手順
  assets/
    poster_template.html          … A4縦 研究ポスター テンプレ（poster.html にコピー）
    poster.css                    … デザイン（A4 portrait・印刷対応）
    poster_sample_keigo.html      … 記入例「敬語×LLM正答率」実験
```

## 使い方 A：Claude Code（受講生向け・推奨）
空のフォルダで `claude` を起動し、**配布プロンプト**を貼るだけ。手動なら：
```bash
git clone --depth 1 https://github.com/kou-uni/research-poster-coach /tmp/rpc-src \
  && mkdir -p .claude/skills \
  && cp -r /tmp/rpc-src/research-poster-coach .claude/skills/research-poster-coach
# 起動して「研究ポスターを作りたい」と言えば開始
```

## 使い方 B：claude.ai（Web/アプリ）
`.skill`（このリポジトリを zip 化したもの）をアップロードして「カスタマイズ > スキル」から利用。

## 印刷
`poster.html` をブラウザで開く → Cmd/Ctrl+P → **A4縦・余白なし・背景グラフィックON** → PDF保存 → カラー印刷して当日持参。

---
使い分け：実験・検証の研究＝**research-poster-coach**／プロダクト＝[product-poster-coach](https://github.com/kou-uni/product-poster-coach)。
ベースの掲示テンプレは CHIBATECH PROTOTYPE 公式テンプレートに準拠。
