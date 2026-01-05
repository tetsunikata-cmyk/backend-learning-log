# Railsのリクエスト〜レスポンスの流れ

## 全体の流れ
1. ブラウザからHTTPリクエスト
2. routes.rbでルーティング
3. controllerで処理
4. modelでDBアクセス
5. viewでレスポンス生成

## 今日わかったこと
- controllerは処理を書きすぎない方がいい
- modelにロジックを寄せる理由が少し分かった

## まだよく分かっていないこと
- before_actionの実行タイミング
