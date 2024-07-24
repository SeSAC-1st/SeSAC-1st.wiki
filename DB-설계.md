- ERD
![image](https://github.com/user-attachments/assets/385d0dac-2bb3-4b02-b23f-a0a0b72f4de5)

- 테이블 명세서
  - User(사용자, 회원)
    | 컬럼명      | 데이터타입(길이) | KEY | NULL | 한글 속성명     |
    |-------------|------------------|-----|------|------------------|
    | userId      | INT              | PK  | N    | 회원 아이디      |
    | userName    | VARCHAR(10)      |     | N    | 회원 이름        |
    | loginId     | VARCHAR(20)      |     | N    | 로그인 아이디    |
    | userPw      | VARCHAR(100)     |     | N    | 회원 비밀번호    |
    | email       | VARCHAR(30)      |     |      | 이메일           |
    | address     | VARCHAR(50)      |     |      | 주소             |
    | profileImg  | VARCHAR(100)     |     |      | 프로필 이미지    |
    | userNick    | VARCHAR(10)      |     | N    | 닉네임          |
    | birthday     | DATE             |     |      | 생년월일        |
    | createdAt   | DATETIME         |     |      | 생성일자        |
    | updateAt    | DATETIME         |     |      | 수정일자        |

  - Post(게시물)
    | 컬럼명      | 데이터타입(길이) | KEY | NULL | default | 한글 속성명     |
    |-------------|------------------|-----|------|---------|------------------|
    | postId      | INT              | PK  | N    |         | 게시물 아이디    |
    | postTitle   | VARCHAR(80)      |     | N    |         | 게시물 제목      |
    | postContent  | TEXT             |     |      |         | 게시물 내용      |
    | userId      | INT              | FK  | N    |         | 회원 아이디      |
    | createdAt   | DATETIME         |     |      |         | 생성일자        |
    | updatedAt   | DATETIME         |     |      |         | 수정일자        |
    | isDeleted    | BOOLEAN          |     |      | false   | 삭제 여부        |

  - Comment(댓글)
    | 컬럼명         | 데이터타입(길이) | KEY | NULL | default | 한글 속성명       |
    |----------------|------------------|-----|------|---------|--------------------|
    | comId          | INT              | PK  | N    |         | 댓글 아이디        |
    | comContent     | VARCHAR(200)     |     | N    |         | 댓글 내용          |
    | postId         | INT              | FK  | N    |         | 게시물 아이디      |
    | userId         | INT              | FK  | N    |         | 회원 아이디        |
    | createdAt      | DATETIME         |     |      |         | 생성일자          |
    | updatedAt      | DATETIME         |     |      |         | 수정일자          |
    | parentComId    | INT              | FK  | null |         | 상위 댓글 아이디   |
    | isDeleted       | BOOLEAN          |     |      | false   | 삭제 여부          |

