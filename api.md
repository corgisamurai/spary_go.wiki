* spa api v1

|request url   |http method  | param        |response      |memo          |
|:-------------|:------------|:-------------|:-------------|:-------------|
|/v1/spas      |GET          |              |id: 温泉ID <br> name: 温泉名 のリスト   |温泉の一覧取得 |
|/v1/spas      |PUT          |              |id: 温泉ID <br> name: 温泉名 のリスト   |温泉情報の更新 |
|/v1/spas/:id  |GET          |id: 温泉ID     |id:, name:, address,,,,   |温泉の詳細取得  |
|/v1/search    |GET          |name:温泉名, place:場所   |   |温泉の検索   |
|/v1/user/:id |GET          |id: ユーザーID   |json { id: < id >, name: <氏名>, email: <メール>, address: <住所> }   |ユーザー情報の取得 |
|/v1/user     |POST         |json { name: <氏名>, email: <メール>, address: <住所> }| ステータスコード  |ユーザー情報の作成 |
|/v1/user/:id     |PUT          |json { name: <氏名>, email: <メール>, address: <住所> }| ステータスコード |ユーザー情報の更新 |
|/v1/user/:id     |DELETE       |  |   |ユーザー情報の削除 |
|/v1/favorite/    |POST   | json { spa_id: <温泉id>, user_id: <ユーザーid> } | 成功: ステータスコード 200, 失敗: ステータスコード 500 | お気に入り登録 |
|/v1/favorite/:id |DELETE   | | 成功: ステータスコード 200, 失敗: ステータスコード 500 |お気に入り削除 |
|/v1/comments/:spa_id |GET          |spa_id: 温泉ID   |json [{ id: < id >, user_id: < ユーザーID >, comment: < コメント > }, ...]   |温泉のコメント情報の取得 |
|/v1/comment     |POST         |json { spa_id: <温泉ID>, user_id: <ユーザーID>, comment: <コメント> }| ステータスコード  |コメントの作成 |
|/v1/comment/:id     |PUT          |json { spa_id: <温泉ID>, user_id: <ユーザーID>, comment: <コメント> }| ステータスコード |コメントの更新 |
|/v1/comment/:id     |DELETE       |  |   |コメントの削除 |

* sample 

```
# ユーザ登録確認用 curl
curl -v -H "Accept: application/json" -H "Content-type: application/json" -X POST -d '{"name": "test_name", "email": "test_email", "address": "test_address"}'  http://localhost:8080/v1/user
```