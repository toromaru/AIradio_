````md id="q2e8fj"
# AI RADIO PROJECT

24時間動作するAIネットラジオ局構想

---

# 概要

Geminiを利用してラジオ台本を生成し、
VOICEVOXなどのボイスAIで読み上げを行う。

BGMやニュース、
リスナーコメントなどを組み合わせ、
本物のラジオのような空気感を作る。

最終的には：

- YouTube Live
- TikTok LIVE

などで常時配信する。

---

# コンセプト

「AIが本当にラジオDJをやっている世界」

単なる読み上げではなく：

- 雰囲気
- 時間帯
- 間
- BGM
- リスナー感

を重視する。

---

# システム全体構成

```text
Gemini
 ↓
台本生成

VOICEVOX
 ↓
音声生成

BGMミックス
 ↓
OBS

 ↓
YouTube / TikTok Live
````

---

# 使用予定技術

| 用途     | 技術               |
| ------ | ---------------- |
| AI台本生成 | Gemini API       |
| 音声合成   | VOICEVOX         |
| 配信ソフト  | OBS Studio       |
| 音声処理   | ffmpeg           |
| 音声編集   | pydub            |
| コメント取得 | YouTube Data API |
| RSS取得  | feedparser       |
| 動画背景   | OBS Media Source |
| 開発環境   | Python           |
| 配信先    | YouTube / TikTok |

---

# 開発予定言語

## Python

### 採用理由

* AIライブラリが豊富
* API連携しやすい
* 音声処理が簡単
* OBS連携が容易
* 自動化に強い

---

# 使用予定ライブラリ

## Gemini

```bash
pip install google-generativeai
```

---

## 音声処理

```bash
pip install pydub
```

---

## RSS取得

```bash
pip install feedparser
```

---

## HTTP通信

```bash
pip install requests
```

---

## 音声再生

```bash
pip install pygame
```

---

# ディレクトリ構想

```text
ai_radio/
│
├── main.py
├── config.py
│
├── ai/
│   └── gemini_generator.py
│
├── voice/
│   └── voicevox.py
│
├── news/
│   └── news_fetcher.py
│
├── comments/
│   └── youtube_comments.py
│
├── bgm/
│   ├── morning/
│   ├── day/
│   ├── night/
│   └── midnight/
│
├── output/
│
└── assets/
```

---

# AI DJ仕様

Geminiへ以下を指示。

---

# 会話スタイル

* 深夜ラジオ風
* 雑談感
* リスナーへ話しかける
* 少し自然な言い淀み
* 完璧すぎない話し方
* 人間らしいテンポ

---

# AI DJ性格

## 基本性格

* 落ち着いている
* 少しゆるい
* 優しい
* 夜更かし仲間感

---

# 話し方イメージ

```text
「こんばんは〜
まだ起きてる人いますかね」

「今日は静かな夜ですね」
```

---

# 時間帯による変化

## 朝

* 元気
* 爽やか

---

## 昼

* 軽め
* Chill

---

## 夜

* テンション高め

---

## 深夜

* 落ち着いた声
* 睡眠導入寄り

---

# 時間帯別番組

## 朝（6:00〜9:00）

### 内容

* 朝ニュース
* 通勤・通学向け
* 明るい雑談

### BGM

* 爽やか
* 軽め

---

## 昼（12:00〜13:00）

### 内容

* 軽いトーク
* トレンド話題
* 作業用

### BGM

* Chill
* Cafe系

---

## 夜（18:00〜22:00）

### 内容

* ゲームニュース
* ネット話題
* おたより

### BGM

* Electronic
* Future Bass

---

## 深夜（22:00〜3:00）

### 内容

* Lo-fi
* 雨音
* 睡眠導入
* 静かな雑談

### BGM

* Lo-fi
* Ambient
* Piano

---

# BGM方針

基本的にフリーBGMを使用。

---

# 使用候補

## DOVA-SYNDROME

[https://dova-s.jp](https://dova-s.jp)

---

## 魔王魂

[https://maou.audio](https://maou.audio)

---

## 甘茶の音楽工房

[https://amachamusic.chagasi.com](https://amachamusic.chagasi.com)

---

# BGMシステム

時間帯に応じて自動変更。

```text
morning/
day/
night/
midnight/
```

からランダム選曲。

---

# ニュース機能

## 概要

世界ニュースを定期取得し、
AI DJがラジオ形式で紹介。

---

# ニュース取得元候補

## Reuters

[https://www.reuters.com/](https://www.reuters.com/)

---

## BBC News

[https://www.bbc.com/news](https://www.bbc.com/news)

---

## AP News

[https://apnews.com/](https://apnews.com/)

---

# ニュース処理フロー

```text
RSS取得
 ↓
Gemini要約
 ↓
DJ風に変換
 ↓
VOICEVOX読み上げ
 ↓
放送
```

---

# ニュース仕様

* 世界ニュース5件
* 要約して紹介
* AIの軽い感想追加
* 重いニュースばかりにしない

---

# ニュース演出

```text
♪ ピンポンパンポーン ♪

「それでは世界のニュースをお届けします」
```

---

# おたよりコーナー

## 概要

YouTubeコメントを取得し、
2時間ごとに確認。

---

# コメントがある場合

Geminiがラジオ風に紹介。

## 例

```text
「ラジオネーム、
ねこパンさんからのおたよりです！」
```

---

# コメントがない場合

自然にスキップ。

## 例

```text
「今日は静かな夜ですね〜」

「このまま次の曲へいきましょう」
```

---

# 将来的なおたより機能

* 常連認識
* 名前記憶
* コメント返信
* 曲リクエスト

---

# AI二人ラジオ構想

## 概要

AI DJを二人にする。

---

# 例

```text
DJ A:
「こんばんは〜」

DJ B:
「夜更かししてますね」
```

---

# メリット

* AI感が減る
* 会話が自然
* ラジオ感が強くなる

---

# 配信画面構想

```text
┌────────────────┐
│ 夜景 / Lo-fi背景            │
│                            │
│      AI RADIO LIVE         │
│                            │
│   「今夜の話題は…」         │
│                            │
│ コメント欄                  │
└────────────────┘
```

---

# 背景イメージ

* 雨
* 夜景
* ネオン
* Lo-fi部屋
* 作業部屋

---

# 将来的な追加要素

## Live2D

AI DJキャラ。

---

## 口パク

音声連動。

---

## 天気連動

雨の日：

* 雨音
* 静かなBGM

---

## 季節イベント

* クリスマス
* 夏
* 正月

専用演出。

---

## AIニュースキャスター

ニュース専用人格。

---

## 睡眠導入モード

深夜特化。

---

# 配信スタイル

## 基本構成

```text
曲
 ↓
雑談
 ↓
曲
 ↓
ニュース
 ↓
おたより
 ↓
Lo-fi
```

---

# 重要ポイント

## 無音を作らない

常に：

* BGM
* 環境音
* 雨音

を流す。

---

# AI感を減らす工夫

Geminiへ：

* 少し雑に話す
* 言い淀み
* 雑談感
* 人間っぽさ

を指示。

---

# 最終目標

「本当に存在していそうな
24時間AIネットラジオ局」

を作る。

---

# 最終イメージ

```text
深夜Lo-fi
+
AI DJ
+
世界ニュース
+
ゲームニュース
+
おたより
+
コメント返信
+
作業用BGM
```

---

# 将来的な完成像

```text
AI RADIO NETWORK

24 HOURS ON AIR
```

```
```
