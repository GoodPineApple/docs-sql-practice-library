
---

## 0. library 데이터베이스 생성
DBeaver를 이용하여 library 데이터베이스를 생성하고 sql editor를 엽니다.
그리고 library 데이터베이스를 사용 설정합니다.

```sql
USE library
```

## 1. 테이블 초기화 (순서 주의)
외래키 제약 조건 때문에 삭제할 때는 `rentals`부터, 생성할 때는 `rentals`를 마지막에 해야 합니다.

```sql
DROP TABLE IF EXISTS rentals;
DROP TABLE IF EXISTS books;
DROP TABLE IF EXISTS users;

CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(50) NOT NULL,
    email VARCHAR(100),
    point INT DEFAULT 0  -- 연습을 위한 포인트 컬럼 추가
);

CREATE TABLE books (
    id INT AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(100) NOT NULL,
    author VARCHAR(50),
    stock INT DEFAULT 5  -- 연습을 위한 재고 컬럼 추가
);

CREATE TABLE rentals (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT,
    book_id INT,
    rental_date DATE,
    status VARCHAR(20) DEFAULT '대여중', -- 대여 상태
    FOREIGN KEY (user_id) REFERENCES users(id),
    FOREIGN KEY (book_id) REFERENCES books(id)
);
```

---

## 2. INSERT 연습 (두 가지 방식)

### **방식 A: 속성(Column)을 명시하는 방법 (권장)**
어떤 컬럼에 어떤 값을 넣을지 명확하며, 순서가 바뀌어도 상관없고 일부(기본값이 있는 경우)를 생략할 수 있습니다.
```sql
-- 전체 컬럼 명시
INSERT INTO users (name, email, point) VALUES ('김철수', 'chul@gmail.com', 100);

-- 일부 컬럼(point) 생략 (Default 값인 0이 들어감)
INSERT INTO users (name, email) VALUES ('이영희', 'young@naver.com');

-- 순서를 바꿔서 입력
INSERT INTO books (author, title, stock) VALUES ('남궁성', '자바의 정석', 10);
```

### **방식 B: 속성을 생략하는 방법**
테이블의 **모든 컬럼** 값을 **생성된 순서대로** 다 적어야 합니다. 하나라도 빠지면 에러가 납니다. (`id`가 `AUTO_INCREMENT`인 경우 보통 `NULL`이나 `0`을 넣습니다.)
```sql
-- 순서대로: id(NULL), name, email, point
INSERT INTO users VALUES (NULL, '박민수', 'min@daum.net', 50);

-- 순서대로: id(NULL), title, author, stock
INSERT INTO books VALUES (NULL, 'MySQL 입문', '이것이', 3);
INSERT INTO books VALUES (NULL, '클린 코드', '로버트 마틴', 0);
```

---

## 3. UPDATE 연습 (다양한 케이스)

단순 수정을 넘어 연산과 조건을 활용해 봅니다.

```sql
-- 1. 단순 수정: 특정 사용자의 이메일 변경
UPDATE users SET email = 'chulsu_new@gmail.com' WHERE id = 1;

-- 2. 연산 수정: 책을 한 권 빌렸다고 가정하고 재고(stock)에서 1을 뺌
UPDATE books SET stock = stock - 1 WHERE id = 1;

-- 3. 여러 컬럼 동시 수정: 영희의 포인트를 올리고 이름을 변경
UPDATE users SET name = '영희(우수회원)', point = point + 500 WHERE id = 2;

-- 4. 조건부 수정: 재고가 0인 책들의 상태를 관리용으로 변경 (예시용)
UPDATE books SET author = '품절작가' WHERE stock = 0;
```

---

## 4. DELETE 연습 (신중하게!)

```sql
-- 1. 특정 데이터 삭제: 박민수 회원 탈퇴
DELETE FROM users WHERE id = 3;

-- 2. 범위 삭제: 포인트가 0 이하인 유저 정리 (실제로 삭제 전 SELECT로 꼭 확인하세요!)
DELETE FROM users WHERE point <= 0;

-- 3. 전체 삭제 (테이블 구조는 남기고 데이터만 싹 지움)
-- DELETE FROM rentals; 
```

---

## 5. JOIN의 끝판왕 (종합 조회)
위에서 연습한 데이터를 바탕으로 누가, 어떤 책을, 언제 빌렸고, 현재 재고는 몇 개인지 한눈에 봅니다.

```sql
-- 먼저 테스트를 위해 대여 기록 입력
INSERT INTO rentals (user_id, book_id, rental_date) VALUES (1, 1, CURDATE());
INSERT INTO rentals (user_id, book_id, rental_date) VALUES (2, 2, CURDATE());

-- 대망의 3개 테이블 JOIN
SELECT 
    u.id AS '회원번호',
    u.name AS '회원명',
    b.title AS '빌린책',
    b.stock AS '남은재고',
    r.rental_date AS '대여일자',
    r.status AS '상태'
FROM rentals r
JOIN users u ON r.user_id = u.id
JOIN books b ON r.book_id = b.id
WHERE u.point > 0; -- 포인트가 있는 사람만 조회하는 필터링까지!
```

---

### 💡 연습 가이드
1. **DBeaver**에서 위 쿼리들을 섹션별로 복사해서 실행하세요.
2. `UPDATE`나 `DELETE`를 실행하기 전에는 항상 `SELECT`로 해당 데이터가 맞는지 먼저 확인하는 습관을 들이는 게 좋습니다.
3. 특히 **속성을 생략한 INSERT** 방식은 테이블 구조가 나중에 바뀌면(컬럼 추가 등) 쿼리가 깨지기 때문에, 연습용으로만 알아두시고 실무에서는 속성을 명시하는 방식을 쓰세요!
