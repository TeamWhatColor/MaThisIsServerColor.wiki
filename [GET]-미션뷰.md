|메소드|경로|뷰|설명|
|------|---|---|---|
|GET|/mission/:id|mission|미션 뷰 데이터 전달|

<br>

![main]()

## 🏹 Request Header

```
```


## 🏹 Request Body
```json

```

***


## 🛡 Response


### 🔵 success 

```JSON
{
    "status": 200,
    "success": true,
    "data": {
        "content": "빨강 양말 신기"
    }
}
```



### 🔴 Fail

* 서버 에러

 id값이 없을 때
```json

{
    "status": 400,
    "success": false,
    "message": "필요한 값이 없습니다"
}
```

```json
{
    "status": 500,
    "success": false,
    "message": "서버 내부 에러"
}
```