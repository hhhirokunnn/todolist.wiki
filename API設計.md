# APIの概要
1. 作成されている部屋の情報(所属人数、部屋名、部屋に投稿されたメッセージ)を取得する
2. 登録されているユーザの情報(ニックネーム、一言メッセージ、所属している部屋)を取得する


***


## 部屋情報の取得

```
GET    api/rooms/:roomID
```
### ・sample call
```
$ curl http://example.com/api/rooms/1
```
### ・success response  
IDで指定した部屋の情報を返却する
 * Code : `200 (OK)`
 * Content-Type	: `application/json charset=UTF-8`
 * Body :
```json
[{
 "id":1,
 "name":"room1",
 "num_members":3
}]
```
IDの指定がない場合は全ての部屋の情報を返却する  
 * Code : `200 (OK)`
 * Content-Type	: `application/json charset=UTF-8`
 * Body :
```json
[{
 "id":1,
 "name":"room1",
 "num_members":3
},{
 "id":2,
 "name":"room2",
 "num_members":5
},{
 "id":3,
 "name":"room3",
 "num_members":1
}]
```

## IDで指定した部屋に所属しているユーザの情報を取得する

```
GET    api/rooms/:roomID/users
```
### ・sample call
```
$ curl http://example.com/api/rooms/1/users
```
### ・success response  
 * Code : `200 (OK)`
 * Content-Type	: `application/json charset=UTF-8`
 * Body :
```json
[{
 "id":1,
 "nickname":"user1",
 "comment":"my name is user1"
},{
 "id":2,
 "nickname":"user2",
 "comment":null
}]
```
### ・error response
IDで指定した部屋が存在しない場合に返却される
 * Code : `404 (NOT FOUND)`
 * Content-Type	: `application/json charset=UTF-8`
 * Body : `{ “error” : “not found” }`

## IDで指定した部屋のメッセージを取得する

```
GET    api/rooms/:roomID/message
```
### ・sample call

```
$ curl http://example.com/api/rooms/1/message
```

### ・success response
 * Code : `200 (OK)`
 * Content-Type	: `application/json charset=UTF-8`
 * Body :  
```json
[{
 "id":1,
 "user_id":1,
 "context":"context 1",
 "timestamp":1479041425000
},{
 "id":2,
 "user_id":2,
 "context":"context 2",
 "timestamp":1479041425000
}]
```

### ・error response
IDで指定した部屋が存在しない場合に返却される
 * Code : `404 (NOT FOUND)`
 * Content-Type	: `application/json charset=UTF-8`
 * Body : `{ “error” : “not found” }`

## 登録されている全ユーザの情報を取得する

```
GET    api/users
```
### ・sample call

```
$ curl http://example.com/api/users
```

### ・success response
 * Code : `200 (OK)`
 * Content-Type	: `application/json charset=UTF-8`
 * Body :  
```json
[{
 "id":1,
 "nickname":"user1",
 "comment":"my name is user1",
 "room_joined":[1,3]
},{
 "id":2,
 "nickname":"user2",
 "comment":null,
 "room_joined":[2]
}]
```
## 登録されている指定したユーザーの情報を取得する

```
GET    api/users/:userID
```
### ・sample call

```
$ curl http://example.com/api/users/1
```

### ・success response
 * Code : `200 (OK)`
 * Content-Type	: `application/json charset=UTF-8`
 * Body :  
```json
[{
 "id":1,
 "nickname":"user1",
 "comment":"my name is user1",
 "room_joined":[1,3]
}]
```