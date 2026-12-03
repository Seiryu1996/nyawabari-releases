# ニャワバリ 3 対 3 — リリース

猫 3 匹ずつのチームで、拾った魚を相手の縄張りへ運ぶ対戦ゲーム。1 試合 3 分、最後の 30 秒は点が 2 倍。すべてオリジナル。

このリポジトリは**配布用**です（ソースは別の非公開リポジトリ）。**ブラウザですぐ遊ぶ: https://seiryu1996.github.io/nyawabari-releases/** （PC・スマホ横向き）

Mac 版は [Releases](../../releases) から取ってください。

## 版
最新の版と変更は [Releases](../../releases/latest)、すべての変更は [CHANGELOG.md](CHANGELOG.md)。

## 遊び方

### Mac（`Nyawabari-<版>-mac.zip`）
1. zip を開き、`Nyawabari.app` をアプリケーションなどへ置く。
2. 署名していないので、初回は `Nyawabari.app` を右クリック →［開く］→［開く］。

### Web（`Nyawabari-<版>-web.zip`）
- zip を開いたフォルダを https か `localhost` のサーバで配る（`file://` では動かない）。例: `python3 -m http.server 8080` → http://localhost:8080/
- スマホは横向きで。左下のスティックで歩き、右下のボタンでスキルと［かわす］。

### 操作（PC）
- 歩く WASD・スキル J / K / L・かわす 左 Shift・一時停止 Esc / P（キー設定で変えられる）

## メモ
- オンライン対戦は本番のサーバの公開待ちで、今は押すと「準備中」の板が出ます。
- 使った素材（フォント・音など）は [CREDITS.md](CREDITS.md)。
