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
    PRIMARY KEY (id)
);
```
