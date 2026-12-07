## v0.4.6

- Hide the entire room code banner for police participants. Host sharing controls and lobby rejoin behavior remain unchanged.

## v0.4.5
ルーム作成者だけに共有案内と招待URLコピーを表示。参加者にはルームコードとコードコピーを維持。

# CITY CHASE private edition
音なし、2〜4人、犯人のブラウザが進行判定を担当する友人向け試作版。

## 設定
1. Firebase Consoleで新規プロジェクトをSparkプランで作成。ウェブアプリを追加し、config.jsに設定値を転記。
2. Authenticationのログイン方法で匿名認証を有効化。
3. Realtime Databaseを作成し、databaseURLをconfig.jsに設定。ルールタブにdatabase.rules.jsonの内容を貼り付けて公開。
4. GitHubリポジトリにindex.html、app.js、config.jsを置き、Settings > Pagesでブランチのルートを公開。必要ならAuthenticationの承認済みドメインに公開先を追加。
5. 犯人がルームを作成、警察がコードで参加。警察がヘリを配置、犯人が開始。

犯人のブラウザは対戦中開いておくこと。再読み込み時は同じブラウザで同じコードを入力して参加。匿名認証の保存情報を消すと元の役割に復帰できない場合がある。

## 制限
Firebase接続による実機テストは未実施。公開ルームの読み取りと一部書き込みは認証済み利用者に許可されるため、信頼できる友人間の利用に限定すること。秘密の経路は犯人UIDのみ読み書き可能。改ざん耐性のある競技用サーバーではない。ルームの自動削除は未実装。無料枠の使用量はFirebase Consoleで確認すること。公式素材は使用していない。

## v0.4.3
警察の行動処理中の一時メッセージを廃止。操作ロックは維持。

## v0.4.4
リプレイの初期位置を初期配置に変更。スライダーの両端を調整し、実際の行動履歴に沿ったラウンド目盛りを追加。

## v0.4.7
- Both teams can copy room codes and invitation URLs.
- New rooms use four-digit numeric codes; existing alphanumeric codes remain accepted.
- Room creation retries on code collisions.
