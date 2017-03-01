* spa api v1

|request url   |http method  | param        |response      |memo          |
|:-------------|:------------|:-------------|:-------------|:-------------|
|/v1/spas      |GET          |              |id: 温泉ID <br> name: 温泉名 のリスト   |温泉の一覧取得 |
|/v1/spas      |PUTS         |              |id: 温泉ID <br> name: 温泉名 のリスト   |温泉情報の更新 |
|/v1/spas/:id  |GET          |id: 温泉ID     |id:, name:, address,,,,   |温泉の詳細取得  |
|/v1/search    |GET          |name:温泉名, place:場所   |   |温泉の検索   |
|/v1/users/:id |GET          |id: ユーザーID   |   |ユーザー情報の取得 |
|/v1/users     |POST         |  |   |ユーザー情報の作成 |
|/v1/users     |PUTS         |  |   |ユーザー情報の更新 |
|/v1/users     |DELETE       |  |   |ユーザー情報の削除 |
