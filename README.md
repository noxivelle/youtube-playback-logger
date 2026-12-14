# YouTube Playback Logger (MVP)

## できること
- Google Takeout `watch-history.json` の読み込み
- 視聴日時・タイトル・チャンネル・動画URLの保存
- 同一ファイル再取り込み時の重複排除
- 履歴検索、日付絞り込み、チャンネル/時間帯集計
- JSONバックアップ、CSV出力
- IndexedDBに端末内保存（履歴データは外部送信しません）

## iPhoneで使う方法
このアプリはPWAです。iPhoneのSafariでHTTPS公開URLを開き、「共有」→「ホーム画面に追加」でアプリのように起動できます。
最短の公開方法の一例:
1. GitHubに新しい空のPublicリポジトリを作成
2. ZIPを展開し、中の `index.html` `manifest.webmanifest` `sw.js` をリポジトリ直下にアップロード
3. GitHubリポジトリの Settings → Pages → Deploy from a branch → main / root → Save
4. 公開された `https://<ユーザー名>.github.io/<リポジトリ名>/` をiPhoneのSafariで開く
5. 共有ボタン → ホーム画面に追加

## 履歴の用意
1. https://takeout.google.com/ を開く
2. YouTube と YouTube Music の履歴を選択し、履歴形式をJSONにする
3. エクスポートしてZIPをダウンロード
4. ZIPを展開し、`YouTube and YouTube Music/history/watch-history.json` を取り出す
5. Playback Loggerの「取り込み」からJSONを選択

## 注意
- Google Takeoutの履歴に含まれるイベントのみ記録します。リアルタイム検知ではありません。
- 視聴時間・再生終了時刻はTakeout履歴に通常含まれません。
- データはブラウザのIndexedDBに保存されます。SafariのWebサイトデータ削除や別端末への移行で消える可能性があるため、定期的に「バックアップJSON」を保存してください。
- 同じ端末・同じブラウザの同じ公開URLで使ってください。別URL/別ブラウザ間ではデータは共有されません。
- アプリの公開URL自体は閲覧可能になりますが、視聴履歴はアプリ利用端末のブラウザ内に保存され、サーバーへアップロードしません。
