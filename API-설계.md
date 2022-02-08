# 회원 관리
## 회원 가입
```
POST /user/signup
```

**Request Data**
```
{
   "userID": 사용자 ID, (string)
   "nickname": 닉네임, (string)
   "password": 비밀번호, (string)
   "pwdchk" : 비밀번호, (string)
   "email" :이메일, (string)
}
```

**Response Data** `200`


없음


## 중복 아이디 체크
```
POST /user/signup/id_check
```

**Request Data**
```
{
   "userID": 사용자 ID, (string)
}
```

**Response Data** `200`


없음


## 로그인
```
POST /user/login
```

**Request Data**
```
{
   "id": 사용자 ID, (string)
   "password": 비밀번호, (string)
}
```

**Response Data** `200`


없음


# 저금통(CRUD 게시판)
## 
# 디데이