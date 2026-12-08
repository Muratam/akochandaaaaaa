# 牌効率チェッカー（akochandaaaaa）

一人麻雀で牌効率を練習するサイト。打牌するたびに、最善の打牌と比較して、失った期待値・和了率・聴牌率を表示する。
https://sagisawa.0am.jp/akochandaaaaa/ （ログインなしの公開）

https://github.com/nekobean/mahjong-calculator を emscripten 対応し、牌効率チェッカー用に改変したもの。
emscripten 化のコードは https://github.com/Muratam/mahjong-cpp/ にある（`public/main.js`・`main.wasm`・`main.data` はそのビルドの成果物）。

## 手元で動かす
Node.js ^20.19 / >=22.12。

```
npm ci
npm run dev      # 開発用サーバー（http://localhost:5173/akochandaaaaa/）
npm run build    # dist/ に出力（ベースパスは /akochandaaaaa/）
npm run lint
npm test         # 計算結果が前の版と同じかを確認する（wasm を Node で動かす。約 1.5 分）
```

画面はダークテーマのトークン（`src/style.css`）で作っている。手牌は画面上部の台に常に表示する。

ビルドの成果物（`dist/`）は静的なファイルだけで、どのウェブサーバーからでも `/akochandaaaaa/` の下に置けば動く（サーバー側の処理は無い。盤面のログはブラウザの localStorage だけ）。
