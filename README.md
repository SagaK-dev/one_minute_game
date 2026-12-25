# 1分将棋

通勤電車などの短い時間で、**1局を本当に1分で楽しむ**ことを目的にした、将棋・9路囲碁・チェス切り替え式のPWAです。

## 現在のリポジトリの状態

このスナップショットには `src/` と `public/` が含まれていません。`index.html` が参照する `src/main.tsx`、PWAマニフェスト・アイコン・Service Workerも未収録のため、この状態ではアプリの起動・本番ビルド・機能の検証はできません。元の実装ファイルを取得して追加する必要があります。以下の機能一覧は元のREADMEに記載されていた仕様であり、このリポジトリ上で実装済みと確認されたものではありません。

## 元のREADMEに記載されていた仕様

- React + TypeScript + Vite
- Zustandで設定・統計を管理
- PWA / Service Worker / オフラインキャッシュ
- 縦画面・片手タップ向けダークUI
- 将棋 / 9路囲碁 / チェスのタブ切り替え
- プレイヤー・AIとも持ち時間60秒
- 1手5秒の厳密な上限判定
- AI思考はWeb Workerで実行し、思考中も対局時計を停止しない
- Easy / Normal / Hard
- 投了 / 待った（1局1回） / 再対局 / もう1局
- 今日の勝率・対局数・連続対戦数
- 棋譜・対局結果をlocalStorageへ最大100局保存
- 簡易実績
- 効果音ON/OFF

## ゲーム別ルール

### 1分将棋

- 9x9通常盤
- プレイヤー先手、AI後手
- 駒取り・持ち駒・駒打ち・成り・二歩・行き所のない駒打ちを実装
- 打ち歩詰めを禁止
- 王手放置を禁止し、詰みを判定
- 同一局面4回で千日手として即引き分け
- どちらかの玉が相手陣3段へ入った時点で「入玉」として即引き分け（本アプリ独自の高速決着ルール）
- AI: Minimax + Alpha-Beta、目標深さ Easy=3 / Normal=4 / Hard=5。5秒制限を守るため時間切れ時は探索を打ち切ります。

### 1分囲碁

- 9路盤
- プレイヤー黒、AI白
- コミ6.5目
- 石取り・自殺手禁止・単純コウ・パスを実装
- 2連続パスまたは盤が埋まったら終局
- 終局時は地＋アゲハマで簡易採点。死石の手動指定はMVPでは未実装です。
- AI: Monte Carloランダムプレイアウト + 簡易評価

### 1分チェス

- 標準8x8盤
- プレイヤー白、AI黒
- `chess.js`で合法手、チェックメイト、ステイルメイト、引き分けを判定
- 昇格時は Queen / Rook / Bishop / Knight を選択可能
- AI: Minimax + Alpha-Beta、目標深さ Easy=3 / Normal=4 / Hard=5。時間上限で探索を打ち切ります。

## 時間ルール

各対局で双方にそれぞれ60秒を与えます。さらに、各手には5秒の上限があります。

- 自分の合計残り時間が0 → 時間切れ負け
- その手の経過時間が5秒 → 時間切れ負け
- AIも同じ条件
- AIはWeb Worker上で探索するため、AI思考中もメイン画面の時計監視が動作します
- 「待った」を使っても消費した時間は戻りません

## 起動

元の `src/` と `public/` を復元した後、Node.jsをインストールした環境で実行してください。

```bash
npm install
npm run dev
```

ブラウザでViteが表示するURLを開きます。

## 本番ビルド

```bash
npm run build
npm run preview
```

生成された `dist/` をHTTPS対応の静的ホスティングへ配置できます。PWAのService Workerは、初回オンラインアクセスでアプリ資産をキャッシュした後、オフライン起動に対応します。

## 主な構成

```text
src/
  components/
    ShogiGame.tsx
    GoGame.tsx
    ChessGame.tsx
    TimerBar.tsx
    Controls.tsx
  engines/
    shogiEngine.ts
    goEngine.ts
    chessEngine.ts
  workers/
    ai.worker.ts
  store/
    useAppStore.ts
  useStrictClock.ts
public/
  sw.js
  manifest.webmanifest
```

## MVP以降の拡張候補

- 囲碁の死石指定・より厳密な終局処理
- AI探索のTransposition Table
- IndexedDBによる大量棋譜保存
- 実績一覧画面
- 端末間同期
- オンライン対戦
- 振動フィードバック
