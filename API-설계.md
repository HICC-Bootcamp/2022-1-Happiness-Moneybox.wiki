# 회원 관리
### 회원 가입
```
POST /auth/signup
```

**Request Data**
```
{
   "userId": 사용자 ID, (string)
   "nickname": 닉네임, (string)
   "password": 비밀번호, (string)
   "passwordCheck": 비밀번호, (string)
   "email": 이메일 (string)
}
```
```
{
   "userId": "snow00", (string)
   "nickname": "Anna", (string)
   "password": "qwer1234", (string)
   "passwordCheck": "qwer1234", (string)
   "email": winter@naver.com (string)
}
```

**Response Data** `201`


없음


### 중복 아이디 체크
```
POST /auth/signup/id-check
```

**Request Data**
```
{
   "userId": 사용자 ID (string)
}
```
```
{
   "userId": "snow00" (string)
}
```

**Response Data** `200`


없음


### 로그인
```
POST /auth/login
```

**Request Data**
```
{
   "userId": 사용자 ID, (string)
   "password": 비밀번호 (string)
}
```
```
{
   "userId": "snow00", (string)
   "password": "qwer1234" (string)
}
```

**Response Data** `200`


없음


# 저금통
### 글 목록 조회
```
GET /posts
```

**Request Data**
```
{
   "year": 연도 (int)
}
```
```
{
   "year": 2022 (int)
}
```

**Response Data** `200`
```
[
   {
      "id": 글 번호, (int)
      "title": 제목, (string)
      "date": 날짜, (string)
      "money": 액수, (int)
      "userId": 글 작성자 ID (string)
   },
   . . . . . .
]
```
```
[
   {
      "id": 1
      "title": "크리스마스 이브",
      "date": "2022년 12월 24일",
      "money": 10000,
      "userId": "snow00"
   },
   {
      "id": 2
      "title": "크리스마스",
      "date": "2022년 12월 25일",
      "money": 15000,
      "userId": "snow00"
   },
]
```
### 글 조회
```
GET /posts/:id
```

**Request Data**
```
{
   "year": 연도 (int)
}
```
```
{
   "year": 2022 (int)
}
```

**Response Data** `200`
```
{
   "id": 글 번호, (int)
   "title": 제목, (string)
   "date": 날짜, (string)
   "money": 액수, (int)
   "userId": 글 작성자 ID (string)
   "text": 내용, (string)
   "image": 사진 (string)
}
```
```
{
   "id": 3,
   "title": "연말파티",
   "date": "2022년 12월 30일",
   "money": 10000,
   "userId": "snow00",
   "text": "오랜만에 친구들과 모여 파티를 해서 재밌었다.",
   "image": "https://..."
}
```
### 글 작성
```
POST /posts
```

**Request Data**
```
{
   "title": 제목, (string)
   "date": 날짜, (string)
   "money": 액수, (int)
   "userId": 글 작성자 ID, (string)
   "text": 내용, (string)
   "image": 사진 (string)
}
```
```
{
   "title": "연말파티",
   "date": "2022년 12월 30일",
   "money": 10000,
   "userId": "snow00",
   "text": "오랜만에 친구들과 모여 파티를 해서 재밌었다.",
   "image": "https://..."
}
```


**Response Data** `201`


없음


### 글 삭제
```
DELETE /posts/:id
```

**Request Data**


없음


**Response Data** `204`


없음

### 이전 연도 저금통 모음
```
GET /posts/count
```

**Request Data**


없음


**Response Data** `200`
```
{
   "count": 이전 연도 저금통 개수, (int)
}
```
```
{
   "count": 22
}
```