# 機能一覧
優先度順。()がついてるのは余裕があったら
1. 会員登録ができる
2. ログインができる
3. 愚痴の投稿ができる
4. 投稿された愚痴の一覧が見れる
5. 愚痴の`悪い言葉`を🍺に変換する
6. 乾杯🍻機能(いいね)をつける
7. 3乾杯で投稿が消える
8. (プロフィールを編集できる)
9. (userページでその人のみの投稿一覧を見れる)
10. (フォローできる)
11. (フォローした人だけのTLが見れる)

# 作るページ
優先度順。()がついてるのは余裕があったら
1. 登録ページ
2. ログインページ
3. 愚痴投稿ページ
4. 愚痴一覧ページ
5. (プロフィール編集ページ)
6. (userページ)

# モデル
```
user(id, name, login_id, pass, profile, image_url)
post(id, user_id, message, content, created_at)
like(id, user_id, post_id, created_at)
follow(id, followee_id, follower_id)
```
