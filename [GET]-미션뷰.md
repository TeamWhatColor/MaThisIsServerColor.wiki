|메소드|경로|뷰|설명|
|------|---|---|---|
|GET|/mission/:id|mission|미션 뷰 데이터 전달|

<br>

![mission_popup_active](https://user-images.githubusercontent.com/49263163/142740134-f7a3e823-62ee-4c36-bd8d-91f44049499c.png)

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

 파라미터 값이 없을 때
```json

{
    "status": 400,
    "success": false,
    "message": "필요한 값이 없습니다"
}
```

해당 id의 user가 존재하지 않을 때
```json

{
    "status": 400,
    "success": false,
    "message": "존재하지 않는 회원입니다."
}
```

```json
{
    "status": 500,
    "success": false,
    "message": "서버 내부 에러"
}
```