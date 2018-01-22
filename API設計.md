# APIの概要

1. キーワードでリストを取得する（曖昧検索）
1. キーワードでタスクを取得する（曖昧検索）

***

## キーワードでリストを取得する（曖昧検索）

検索画面・バリデーションのタイトルの重複チェックに利用

```
GET    api/v1/list/freeword?title=xxxxx
```

### response
 * Code : `200 (OK)`
 * Content-Type	: `application/json charset=UTF-8`
 * Body :  
```json
[{
"listId":1,
"listTitle":"テスト",
"listCreated":"2018年01月22日",
"countAllTask":null,
"countCompleteTask":null,
"taskLimitDate":null,
"frontTaskLimitDate":null
}]
```

## キーワードでタスクを取得する（曖昧検索）

検索画面・バリデーションのタイトルの重複チェックに利用

```
GET    api/v1/task/freeword?title=xxxxx
```

### response
 * Code : `200 (OK)`
 * Content-Type	: `application/json charset=UTF-8`
 * Body :  
```json
[{
"listId":1,
"taskId":4,
"listTitle":"テスト",
"taskTitle":"デザインだし分けテスト２",
"statusCd":"2","status":"完了",
"taskCreated":"2018年01月22日",
"frontTaskLimitDate":"2018年09月10日",
"taskLimitDate":1536505200000,
"frontTaskStyle":"done"
}]
```
