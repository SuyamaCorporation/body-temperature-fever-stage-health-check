# 体温・発熱段階別健康チェッカー

- slug: body-temperature-fever-stage-health-check
- 概要: 体温（℃）と年齢区分（乳幼児/小児/成人/高齢者）を入力すると発熱段階を判定し、対処法・受診目安を表示。解熱剤（イブプロフェン/アセトアミノフェン）の効果持続時間カウントダウン機能付き。過去20件の測定値をlocalStorageで記録。
- 技術スタック: HTML/CSS/JavaScript, Tailwind CDN, localStorage, setInterval
- 特記: escapeHtml()でXSS防止。年齢区分×体温で段階判定（最大5段階）。カウントダウンバーは残量に応じて緑/黄/赤に変化。デモデータとしてチェック実行時に自動記録。
