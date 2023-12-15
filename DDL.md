```SQL
CREATE DATABASE outerpark DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;
USE outerpark;

DROP TABLE IF EXISTS TICKETS;
DROP TABLE IF EXISTS ROUND_SEATS;
DROP TABLE IF EXISTS SEATS;
DROP TABLE IF EXISTS ROUNDS;
DROP TABLE IF EXISTS GRADES;
DROP TABLE IF EXISTS PRODUCTS;
DROP TABLE IF EXISTS HALL;
DROP TABLE IF EXISTS MEMBERS;

CREATE TABLE MEMBERS
(
    id       INT AUTO_INCREMENT,
    email    VARCHAR(100) COMMENT '회원 이메일',
    password VARCHAR(100) COMMENT '비밀번호',
    name     VARCHAR(30) COMMENT '회원 이름',
    nickname VARCHAR(20) COMMENT '회원 닉네임',
    phone    VARCHAR(15) COMMENT '회원 연락처',
    created_date DATETIME COMMENT '생성일',
    created_by INT COMMENT '생성자',
    modified_date DATETIME COMMENT '수정일',
    modified_by INT COMMENT '수정자',
    PRIMARY KEY (id)
);

CREATE TABLE HALL
(
    id      INT AUTO_INCREMENT,
    name    VARCHAR(30) COMMENT '공연장 이름',
    address VARCHAR(100) COMMENT '공연장 주소',
    created_date DATETIME COMMENT '생성일',
    created_by INT COMMENT '생성자',
    modified_date DATETIME COMMENT '수정일',
    modified_by INT COMMENT '수정자',
    PRIMARY KEY (id)
);

CREATE TABLE PRODUCTS
(
    id           INT AUTO_INCREMENT,
    hall_id      INT COMMENT '공연장 id',
    name         VARCHAR(30) COMMENT '공연명',
    `describe`   TEXT COMMENT '공연 상세',
    running_time INT COMMENT '공연 러닝타임',
    created_date DATETIME COMMENT '생성일',
    created_by INT COMMENT '생성자',
    modified_date DATETIME COMMENT '수정일',
    modified_by INT COMMENT '수정자',
    PRIMARY KEY (id)
);

CREATE TABLE GRADES
(
    id         INT AUTO_INCREMENT,
    product_id INT COMMENT '공연 id',
    name       VARCHAR(5) COMMENT '등급명',
    price      DECIMAL COMMENT '등급 가격',
    created_date DATETIME COMMENT '생성일',
    created_by INT COMMENT '생성자',
    modified_date DATETIME COMMENT '수정일',
    modified_by INT COMMENT '수정자',
    PRIMARY KEY (id)
);

CREATE TABLE ROUNDS
(
    id         INT AUTO_INCREMENT,
    product_id INT COMMENT '공연 id',
    date_time  DATETIME COMMENT '공연 일자, 시간',
    created_date DATETIME COMMENT '생성일',
    created_by INT COMMENT '생성자',
    modified_date DATETIME COMMENT '수정일',
    modified_by INT COMMENT '수정자',
    PRIMARY KEY (id)
);

CREATE TABLE SEATS
(
    id      INT AUTO_INCREMENT,
    hall_id INT COMMENT '공연장 id',
    name    VARCHAR(5) COMMENT '좌석명',
    created_date DATETIME COMMENT '생성일',
    created_by INT COMMENT '생성자',
    modified_date DATETIME COMMENT '수정일',
    modified_by INT COMMENT '수정자',
    PRIMARY KEY (id)
);

CREATE TABLE ROUND_SEATS
(
    id        INT AUTO_INCREMENT,
    member_id INT COMMENT '회원 id',
    grade_id  INT COMMENT '좌석 등급 id',
    round_id  INT COMMENT '회차 id',
    seat_id   INT COMMENT '좌석 id',
    status    ENUM ('enable', 'pending', 'reserved') COMMENT '좌석 예약 상태(예약가능, 예약중, 예약완료)',
    expire    DATETIME COMMENT '락 만료시간',
    created_date DATETIME COMMENT '생성일',
    created_by INT COMMENT '생성자',
    modified_date DATETIME COMMENT '수정일',
    modified_by INT COMMENT '수정자',
    pending_id VARCHAR(36) COMMENT '예약번호',
    PRIMARY KEY (id)
);

CREATE TABLE TICKETS
(
    id              INT AUTO_INCREMENT,
    member_id       INT COMMENT '회원 id',
    round_seat_id   INT COMMENT '예매 락 정보 id',
    product_name    VARCHAR(30) COMMENT '공연명',
    hall_name       VARCHAR(30) COMMENT '공연장 이름',
    round_date_time DATETIME COMMENT '공연 일자, 시간',
    seat_name       VARCHAR(5) COMMENT '좌석명',
    grade_name      VARCHAR(5) COMMENT '등급명',
    price           DECIMAL COMMENT '티켓 가격',
    created_date DATETIME COMMENT '생성일',
    created_by INT COMMENT '생성자',
    modified_date DATETIME COMMENT '수정일',
    modified_by INT COMMENT '수정자',
    pending_id VARCHAR(36) COMMENT '예약번호',
    PRIMARY KEY (id)
);

#테스트를 위한 공연장과 좌석 생성 임시 DML
INSERT INTO HALL(id, name, address, created_date, created_by, modified_date, modified_by)
VALUES (1, '올림픽공원 우리금융아트홀', '서울특별시 송파구 오륜동 올림픽로 424', NOW(), 0, NOW(), 0);

INSERT INTO HALL(id, name, address, created_date, created_by, modified_date, modified_by)
VALUES (2, '잠실종합운동장 올림픽주경기장', '서울특별시 송파구 올림픽로 25', NOW(), 0, NOW(), 0);

INSERT INTO SEATS (hall_id, name, created_date, created_by, modified_date, modified_by)
VALUES
    (1, 'a1', NOW(), 0, NOW(), 0),
    (1, 'a2', NOW(), 0, NOW(), 0),
    (1, 'a3', NOW(), 0, NOW(), 0),
    (1, 'a4', NOW(), 0, NOW(), 0),
    (1, 'a5', NOW(), 0, NOW(), 0),
    (1, 'a6', NOW(), 0, NOW(), 0),
    (1, 'a7', NOW(), 0, NOW(), 0),
    (1, 'a8', NOW(), 0, NOW(), 0),
    (1, 'a9', NOW(), 0, NOW(), 0),
    (1, 'a10', NOW(), 0, NOW(), 0),
    (1, 'b1', NOW(), 0, NOW(), 0),
    (1, 'b2', NOW(), 0, NOW(), 0),
    (1, 'b3', NOW(), 0, NOW(), 0),
    (1, 'b4', NOW(), 0, NOW(), 0),
    (1, 'b5', NOW(), 0, NOW(), 0),
    (1, 'b6', NOW(), 0, NOW(), 0),
    (1, 'b7', NOW(), 0, NOW(), 0),
    (1, 'b8', NOW(), 0, NOW(), 0),
    (1, 'b9', NOW(), 0, NOW(), 0),
    (1, 'b10', NOW(), 0, NOW(), 0);

INSERT INTO SEATS (hall_id, name, created_date, created_by, modified_date, modified_by)
VALUES
    (2, 'a1', NOW(), 0, NOW(), 0),
    (2, 'a2', NOW(), 0, NOW(), 0),
    (2, 'a3', NOW(), 0, NOW(), 0),
    (2, 'a4', NOW(), 0, NOW(), 0),
    (2, 'a5', NOW(), 0, NOW(), 0),
    (2, 'a6', NOW(), 0, NOW(), 0),
    (2, 'a7', NOW(), 0, NOW(), 0),
    (2, 'a8', NOW(), 0, NOW(), 0),
    (2, 'a9', NOW(), 0, NOW(), 0),
    (2, 'a10', NOW(), 0, NOW(), 0),
    (2, 'b1', NOW(), 0, NOW(), 0),
    (2, 'b2', NOW(), 0, NOW(), 0),
    (2, 'b3', NOW(), 0, NOW(), 0),
    (2, 'b4', NOW(), 0, NOW(), 0),
    (2, 'b5', NOW(), 0, NOW(), 0),
    (2, 'b6', NOW(), 0, NOW(), 0),
    (2, 'b7', NOW(), 0, NOW(), 0),
    (2, 'b8', NOW(), 0, NOW(), 0),
    (2, 'b9', NOW(), 0, NOW(), 0),
    (2, 'b10', NOW(), 0, NOW(), 0);

#테스트를 위해 미리 공연정보를 넣는 DML
insert into PRODUCTS (id, hall_id, name, `describe`, running_time, created_date, created_by, modified_date, modified_by)
values (1, 1, '드림씨어터 Live in Korea 2023', '드림씨어터 내한공연', 120, NOW(), 0, NOW(), 0);

insert into GRADES(product_id, name, price, created_date, created_by, modified_date, modified_by)
values (1, 'R석', 150000.0, NOW(), 0, NOW(), 0);
insert into GRADES(product_id, name, price, created_date, created_by, modified_date, modified_by)
values (1, 'S석', 100000.0, NOW(), 0, NOW(), 0);

insert into ROUNDS(product_id, date_time, created_date, created_by, modified_date, modified_by)
values (1, '2023-11-11 18:00:00', NOW(), 0, NOW(), 0);
insert into ROUNDS(product_id, date_time, created_date, created_by, modified_date, modified_by)
values (1, '2023-11-12 18:00:00', NOW(), 0, NOW(), 0);

insert into ROUND_SEATS(member_id, grade_id, round_id, seat_id, status, expire, created_date, created_by, modified_date,
                        modified_by)
select null,
       g.id as gid,
       r.id as rid,
       s.id as sid,
       'enable',
       null,
       NOW(),
       0,
       NOW(),
       0
from PRODUCTS p
         join GRADES g on g.product_id = p.id
         join ROUNDS r on r.product_id = p.id
         join HALL h on h.id = p.hall_id
         join SEATS s on s.hall_id = h.id and IF(s.name like 'a%', 1, 2) = g.id
order by r.id, g.id, s.id;
```
