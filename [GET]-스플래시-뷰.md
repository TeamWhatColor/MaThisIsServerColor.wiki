|메소드|경로|뷰|설명|
|------|---|---|---|
|GET|/api/user/:id|splash|유저 가입여부 확인|

<br>

![스플래시](https://user-images.githubusercontent.com/68222629/142740179-758bb41f-e720-490f-95bb-ba4d3afe9a6c.png)

## 🏹 Request Header

```
```


## 🏹 Request Body
```
```

***


## 🛡 Response


### 🔵 success 
* uuid로 가입된 사람이 DB에 있을 때
```JSON
{
    "status": 200,
    "success": true,
    "message": "유저 조회 성공",
    "data": {
        "exist": true
    }
}
```

* uuid로 가입된 사람이 DB에 없을 때
```JSON
{
    "status": 200,
    "success": true,
    "message": "유저 조회 성공",
    "data": {
        "exist": false
    }
}
```


### 🔴 Fail

* 서버 에러

```json
{
    "status": 500,
    "success": false,
    "message": "서버 내부 에러"
}
```