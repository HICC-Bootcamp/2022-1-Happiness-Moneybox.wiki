# 회원관리
## 회원 관리 테이블
|이름|데이터 타입|제약|관계|
|-------|------|------|-------|
|nickname|VARCHAR(20)|primary key|member ID|
|password|VARCHAR(255)|not null|member password|
|userID|INT UNSIGNED|primary key|serial number|
|email|VARCHAR(50)|primary key|member email|
# 게시글 관리
## 게시글 CRUD 및 삭제를 위한 테이블
|이름|데이터 타입|제약|관계|
|-------|------|------|-------|
|id|INT UNSIGNED|primary key|글 고유번호|
|title|VARCHAR(50)|not null|글 제목|
|text|MEDIUMTEXT|not null|글 내용|
|money|INT UNSIGNED|not null|액수|
|image|VARCHAR(100)||글 디자인|
|date|DATETIME|not null|글 생성날짜|