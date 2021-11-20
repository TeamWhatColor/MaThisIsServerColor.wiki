|메소드|경로|뷰|설명|
|------|---|---|---|
|GET|/main/:id|main|메인 뷰 데이터 전달|

<br>

![main2](https://user-images.githubusercontent.com/49263163/142740133-435fcb59-5508-4c4d-9f9e-39d15404b190.png)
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
        "nickname": "1",
        "color": "pink",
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