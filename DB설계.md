# 회원 테이블
## user: 회원 관리를 위한 테이블
|이름|데이터 타입|제약|관계|
|-------|------|------|-------|
|id|INT UNSIGNED|primary key|회원 고유번호|
|userId|VARCHAR(20)|not null, unique|회원 ID|
|nickname|VARCHAR(20)|not null|회원 닉네임|
|password|VARCHAR(255)|not null|회원 비밀번호|
|email|VARCHAR(50)|not null|회원 email|
# 게시글 테이블
## posts: 게시글 CRUD를 위한 테이블
|이름|데이터 타입|제약|관계|
|-------|------|------|-------|
|id|INT UNSIGNED|primary key|글 고유번호|
|title|VARCHAR(50)|not null|글 제목|
|text|MEDIUMTEXT|not null|글 내용|
|money|INT UNSIGNED|not null|액수|
|image|VARCHAR(100)||글 디자인|
|date|DATETIME|not null|글 생성날짜|
|userId|VARCHAR(20)|not null, ON DELETE CASCADE|글 작성자 ID|
# 세부 정보 테이블
## information: 회원 세부 이용 내역 관리를 위한 테이블
|이름|데이터 타입|제약|관계|
|-------|------|------|-------|
|userId|VARCHAR(20)|not null|회원 ID|
|happy_money|INT UNSIGNED|not null|총 액수|