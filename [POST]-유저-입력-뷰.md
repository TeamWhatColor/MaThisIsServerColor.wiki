|메소드|경로|뷰|설명|
|------|---|---|---|
|POST|/api/user|유저 입력 뷰|신규 유저 생성|


<br>

![닉네임 입력 완료](https://user-images.githubusercontent.com/68222629/142740175-4c37f24b-5967-4021-949d-b3beb37fb7ba.png)
![팀 배정 완료](https://user-images.githubusercontent.com/68222629/142740181-9ee679f5-495d-4bee-894a-4c0f4017e642.png)

## 🏹 Request Header

```
```


## 🏹 Request Body
```JSON
{
    "id": 11,
    "nickname": "안녕"
}
```
* id: 기기의 uuid
* nickname: 사용자가 입력한 nickname

***


## 🛡 Response


### 🔵 success 
* 회원 가입 성공
```JSON
{
    "status": 200,
    "success": true,
    "message": "회원 가입 성공",
    "data": {
        "teamColor": "pink"
    }
}
```


### 🔴 Fail
* nickname이나 id값이 없을 때
```json
{
    "status": 400,
    "success": false,
    "message": "필요한 값이 없습니다"
}
```

* nickname 글자수 제한을 벗어남
```json
{
    "status": 400,
    "success": false,
    "message": "글자수는 1~6자 사이여야 합니다."
}

```

* 서버 에러
```json
{
    "status": 500,
    "success": false,
    "message": "서버 내부 에러"
}
```