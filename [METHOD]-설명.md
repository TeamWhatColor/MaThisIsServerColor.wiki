|메소드|경로|뷰|설명|
|------|---|---|---|
|POST|/user/signup|signup|회원가입|

<br>

![signup]()

## 🏹 Request Header

```
```


## 🏹 Request Body
```json
{
    "email" : "hoho@test.com",
    "nickname" : "테스트다",
    "password" : "test111"
}
```

***


## 🛡 Response


### 🔵 success 

```JSON
{
    "status": 200,
    "success": true,
    "message": "회원가입 성공"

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