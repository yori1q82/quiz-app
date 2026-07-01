# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## プロジェクト概要

quiz-app は、昭和57年度（1982年）を懐かしむクイズアプリです。

## 技術スタック

HTML / CSS / JavaScript（フレームワーク・ビルドツールなし、素の構成）

- ビルドツール・パッケージ管理なし。ブラウザで `index.html` を直接開けば動作する
- 状態管理は `script.js` 内の単一 `state` オブジェクト（`state.quiz` / `state.index` / `state.score`）で行う
- クイズデータは `QUESTIONS` 定数配列にハードコード（`q`=問題文, `c`=選択肢, `a`=正解のインデックス, `d`=難易度）

## デプロイ先

https://yori1q82.github.io/quiz-app/

GitHub Pages（main ブランチ / root）から静的配信。

## 命名規約

- **HTML の id / class**: kebab-case（例: `start-screen`, `next-btn`, `question-text`, `choice-btn`）
- **画面切り替え**: `.hidden` クラスの付け外しで表示制御する（`showScreen()` 参照）
- **JS の DOM参照変数**: camelCase。id をそのまま camelCase 化し、末尾が `screen` / `btn` / `text` の要素はそのまま（`startScreen`, `nextBtn`, `questionText`）。それ以外の汎用コンテナ要素には `El` サフィックスを付与する（`choicesEl`, `feedbackEl`, `resultScoreEl`, `resultMessageEl`）
- **関数名**: camelCase・動詞始まり（`showScreen`, `startQuiz`, `renderQuestion`, `handleAnswer`, `goToNext`, `showResult`）
- **定数**: UPPER_SNAKE_CASE（`QUESTIONS`, `QUIZ_LENGTH`）
- **CSS クラスの状態修飾**: ベースクラスに修飾クラスを追加する方式（`btn` + `btn-primary`、`feedback` + `correct`/`incorrect`）

## 現在の状態

HTML/CSS/JavaScript による実装が完了しています。技術スタック・命名規約は上記セクションを参照してください。

## GitHubリポジトリ

https://github.com/yori1q82/quiz-app.git
