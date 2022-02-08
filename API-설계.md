# 회원 관리
### 회원 가입
```
POST /user/signup
```

**Request Data**
```
{
   "userID": 사용자 ID, (string)
   "nickname": 닉네임, (string)
   "password": 비밀번호, (string)
   "pwdchk": 비밀번호, (string)
   "email": 이메일 (string)
}
```

**Response Data** `200`


없음


### 중복 아이디 체크
```
POST /user/signup/id_check
```

**Request Data**
```
{
   "userID": 사용자 ID (string)
}
```

**Response Data** `200`


없음


### 로그인
```
POST /user/login
```

**Request Data**
```
{
   "id": 사용자 ID, (string)
   "password": 비밀번호 (string)
}
```

**Response Data** `200`


없음


# 저금통(CRUD 게시판)
### 글 목록 조회
```
GET /posts
```

**Request Data**


없음


**Response Data** `200`
```
[
   {
      "_id": 글 번호, (int)
      "title": 제목, (string)
      "date": 날짜, (string)
      "money": 액수, (int)
      "userID": 글 작성자 ID (string)
   },
   . . . . . .
]
```
```
[
   {
      "_id": 1
      "title": "크리스마스 이브",
      "date": "12월 24일",
      "money": 10000,
      "userID": "snow00"
   },
   {
      "_id": 2
      "title": "크리스마스",
      "date": "12월 25일",
      "money": 15000,
      "userID": "snow00"
   },
]
```


## 글 작성
```
POST /posts
```

**Request Data**
```
{
   "_id": 글 번호, (int)
   "title": 제목, (string)
   "date": 날짜, (string)
   "money": 액수, (int)
   "userID": 글 작성자 ID, (string)
   "text": 내용, (string)
   "image": 사진 (string)
}
```
```
{
   "id": 3,
   "title": "연말파티",
   "date": "12월 30일",
   "money": 10000,
   "userID": "snow00",
   "text": "오랜만에 친구들과 모여 파티를 해서 재밌었다.",
   "image": "https://..."
}
```


**Response Data** `200`


없음


# 디데이