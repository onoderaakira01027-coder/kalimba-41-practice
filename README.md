# 41音カリンバ・練習ステーション（Seeds 3段式対応）

**Seeds 41キー 3段式クロマチックカリンバ**（上段17・中段17・下段7／中段中央=`1 / C4`／音域 F3〜F6）専用の練習・実演デモ・41本チューニングWebアプリです。

## 公開URL（GitHub Pages）

- https://onoderaakira01027-coder.github.io/kalimba-41-practice/

HTTPSで公開されているため、スマートフォン・PCどちらからでも1タップ起動でき、マイクを使った41本チューニング機能もそのまま利用できます。

## 主な機能

- **練習モード**：17レーン降下ノート／数字・ドレミ・音名切替／スロー再生／区間ループ／片手親指フィルタ／任意MIDI読み込み
- **カリンバ実演デモモード**：3音色切替・41音テスト・手作業編曲版『あの夏へ（千と千尋の神隠し）』『いつも何度でも（千と千尋の神隠し）』『Carry On My Wayward Son』を標準内蔵
- **41本チューニング専用モード**：目標音 vs 実測音・ズレ量比較カード、ハンマーで上端／先端どちらを叩くかのアニメーション図示、お試しプレビュー、41本チェック機能

## 同梱ファイル

- `index.html`：アプリ本体（単一HTML・外部CDN不使用・PWA対応・マイ曲ライブラリ保存対応）
- `music/catalog.json`：共有曲カタログ（`.mid` を `music/` に追加してここへ1行足すだけで `index.html` 編集なしに自動反映）
- `music/Michiru Oshima - Castle in the Mist (41-Key Kalimba Edition).mid`：『Castle in the Mist（ICO・霧の城）』Seeds 41キー専用編曲MIDI
- `music/Foorin - Paprika (41-Key Kalimba Edition).mid`：『パプリカ（米津玄師／Foorin）』Seeds 41キー専用編曲MIDI
- `music/Miyuki Nakajima - Ito (41-Key Kalimba Edition).mid`：『糸（中島みゆき）』Seeds 41キー専用編曲MIDI
- `music/Kenshi Yonezu - Lemon (41-Key Kalimba Edition).mid`：『Lemon（米津玄師）』Seeds 41キー専用編曲MIDI
- `music/Joe Hisaishi - One Summer's Day (41-Key Kalimba Edition).mid`：『あの夏へ』Seeds 41キー専用編曲MIDI
- `music/Youmi Kimura - Always With Me (41-Key Kalimba Edition).mid`：『いつも何度でも』Seeds 41キー専用編曲MIDI
- `music/Kansas - Carry On My Wayward Son (41-Key Kalimba Edition).mid`：『Carry On My Wayward Son』Seeds 41キー専用編曲MIDI

## 曲の追加方法（ビルド不要）

1. **端末だけで完結（GitHub操作ゼロ）**：アプリ内の「📂 MIDIファイル (.mid) を選択」から読み込み →「**⭐ マイ曲に保存**」を押すとブラウザ内（IndexedDB）に保存され、次回から1タップで起動できます（トラック・移調・速度設定も同時保存）。
2. **全端末で共有したい場合（HTML編集ゼロ）**：`music/` に `.mid` を置き、`music/catalog.json` に1項目追加して push するだけで自動表示されます。
