# 📚 2학년 데이터베이스 (Data Base)
## 09 : SQL기초 및 테이블 생성

### Introduction
- 
| 그림 속 용어 | 실제 역할 |
|--------------|-----------|
| 사용자 | SQL을 입력하는 사용자 |
| 데이터 언어 | DBMS에 요청할 때 쓰는 SQL |
| DBMS | SQL을 받아 처리하는 MySQL 서버 |
| 데이터베이스 | student 테이블 같은 데이터가 저장된 곳 |
| 데이터베이스 관리자(DBA) | 사용자 권한이나 백업 등을 관리하는 사람 |
```text
[예시]

select * from student;

student 테이블의 모든 행과 열을 조회하라는 뜻
Workbench는 SQL을 MySQL 서버에 보내고,
MySQL 서버는 데이터를 찾아 결과를 돌려줌

그 결과를 Workbench 화면에서 확인
```


### 수업 목표
- SQL의 기본과 사용법을 이해하고, SQL로 테이블을 만들 수 있게 되는 것
```sql
create table student (
  sno int primary key,
  name varchar(20)
);

create table student - student라는 테이블을 만듦
sno int primary key - 학번을 정수로 저장하고, 학번으로 학생을 구분
name varchar(20) - 이름을 최대 20자까지 저장
```

### SQL
- Structured Query Language
  - 이름에 Query가 들어가지만, 지금까지 본 것처럼 데이터 조회부터 테이블 생성까지 할 수 있음
- 관계 DBMS에서 데이터를 다루기 위해 설계된 언어
- SEQUEL(Structured English QUEry Language)에서 유래 (1974)
- ANSI(미국 표준 연구소)와 ISO(국제 표준화 기구)에서 관계 데이터베이스 표준언어로 채택
- 주요 상용 DBMS에서 데이터 언어로 채택
- 
| SQL 명령 | student 테이블에서 하는 일 |
|-----------|---------------------------|
| create table | 학생 데이터를 담을 테이블을 만듦 |
| insert | 학생 데이터를 한 행 추가 |
| select | 저장된 학생 데이터를 조회 |
- 종합 데이터베이스 언어 역할
  - 데이터 정의어(DDL)
  - 데이터 조작어(DML)
  - 데이터 제어어(DCL)
- 
| 분류 | 역할 | 대표 명령어 |
|------|------|-------------|
| DDL 데이터 정의어 | 테이블의 구조를 만들거나 바꿈 | create, alter, drop |
| DML 데이터 조작어 | 데이터를 조회하거나 추가, 수정, 삭제 | select, insert, update, delete |
| DCL 데이터 제어어 | 사용자의 접근 권한을 주거나 회수 | grant, revoke |
```text
[drop, delete 구분]

drop table student; - 테이블 자체를 삭제 DDL
delete from student; - 테이블 안의 모든 행을 삭제 DML
```
- 관계대수를 기초로 함
```sql
select name
from student
where grade = 2;

where grade = 2;로 2학년 학생의 행을 고르고, select name으로 이름 열을 가져옴
```
- SQL 표준화
  - 사용 RDBMS 간의 전환 용이
  - 여러 관계 DB를 접근하는 DB 응용 프로그램 작성 지원
- 사용 방식
  - 대화식 SQL(Interactive SQL)
    - 터미널을 통해 명령과 결과 입출력
    - 예시 : MySQL Workbench를 사용하여 SQL 입력, 결과 확인
  - 내포된 SQL(Embedded SQL)
    - 응용 프로그램에 삽입된 형태로 사용
    - 예시 : C/Java/Python 코드 안에 SQL 포함, 실행 결과를 코드에서 처리
```text
대화식 SQL - 네가 MySQL Workbench에서 직접 SQL을 실행하고 결과를 확인하는 방식
내포된 SQL - Java같은 프로그램 코드에 SQL을 넣어 실행하고, 그 결과를 프로그램에서 처리하는 방식

관계 데이터 모델에서 배운 릴레이션, 튜플, 속성은 SQL에서 각각 테이블, 행, 열이라고 부름
```

### 계정 비밀번호 변경
- 아래 내용 중 다음 부분을 자신의 것으로 바꾸어 입력
  - stdt150 : 자신의 계정명으로 변경
  - here : 자신의 새 비밀번호로 변경
```sql
alter user 'stdt150'@'%' identified by 'here';

alter user - 이미 존재하는 MySQL 계정의 설정을 변경
'stdt150'@'%' - 변경할 계정을 지정, stdt150은 사용자 이름이고, %는 접속 호스트
identified by 'here' - 이 계정에 설정할 새 비밀번호를 지정

모든 접속 주로(%)에 대해 계정명 'stdt150'의 비밀번호를 'here'로 변경

alter table은 테이블 구조를 바꿈, alter user는 계정 설정을 바꿈
Workbench에서 이 명령을 실행해 MySQL 계정의 비밀번호를 바꾸면, 다음에 접속할 때 새 비밀번호를 입력
```

## SQL 기초

### DB 생성
- 데이터베이스 구성
  - 데이터 ⊂ 테이블 ⊂ 데이터베이스(스키마)
- 데이터베이스 구축 절차
  - 데이터베이스(스키마) 생성
  - 기본 작업 DB로 생성
  - 테이블 생성
  - 데이터 입력
```sql
[예시]

create database school;
show database;
use school;
```
-
| 명령어 | 하는 일 |
|--------|---------|
| create database schoo; | school 데이터베이스를 새로 만들고 처음에는 테이블 0개 |
| show database; | 데이터베이스 목록을 보여줌, school이 만들어졌는지 확인할 수 있음 |
| use school; | school을 현재 작업할 데이터베이스로 선택 |
```text
create database로 만들고, use로 선택한 뒤, create table로 테이블을 만들면 됨
앞에서 봤던 create table student (...)를 use school; 다음에 실행하면 student 테이블은 school안에 생김
```

### DB 생성 예시
- 순서
  - DB 만들기 → 작업할 DB 선택 → 테이블 만들기 → 데이터 넣기
```sql
create database 1234_library;
use 1234_library;
create table book(...);
insert into book values (100, 'Database');
```
- 
| 명령문 | 하는 일 |
|--------|---------|
| create database 1234_library; | 1234_library라는 데이터베이스를 만듦 |
| use 1234_library; | 1234_library를 지금 작업할 DB로 선택, use practice;랑 같은 역할 |
| create table book(...); | 선택한 DB 안에 book 테이블을 만듦, ...자리에는 열 이름과 자료형을 적어야 실제로 실행 |
| insert into book values (100, 'Database'); | book 테이블에 100과 'Database'가 들어 있는 행 한 줄을 추가 |
```text
예를 들어 book의 첫 번째 열이 도서번호, 두 번째 열이 제목이라면 결과는 이렇다

| 도서번호 |   제목   |
----------------------
|   100   | Database |

create database로 DB를 만들고, use로 그 DB를 선택
그래서 그 다음 줄에서 create table book을 실행하면 1234_library안에 book이 생기는 것
```

### SQL 기본 구조
- 
| 값의 종류 | 적는 방법 | 예시 |
|----------|-----------|-------|
| 문자열 | 작은따옴표로 감싸기 | 'Database System' |
| 숫자 | 그대로 적기 | 1234, -123.45 |
| null | 따옴표 없이 null 적기 | NULL, null |
```text
아까 본 insert into book values (100, 'Database');에서 100은 숫자, 'Database'는 문자열이라 제목에만 따옴표가 붙
```
- 문자열
  - 작은 따음표로 둘러싸서 입력
  - 예시 : 'Database System'
  - 문자열 값에 작은 따옴표가 포함돼 있는 경우
    - 이스케이프 문자 사용 : 'Tom\’s notebook'
    - 두 번 연속 입력 : 'Tom"s notebook'
- 숫자
  - 숫자만 그대로 입력(예시 : 1234, -123.45)
- 널(null) 값
  - 데이터가 없음을 의미하는 널 값은 null로 입력(대소문자 미구분)
- 식별자
  - 데이터베이스/테이블/열/인덱스 이름 : 최대 64자
  - 별칭 이름 : 최대 256자
  - MySQL 예약어나 영어/숫자 이외의 문자가 포함된 식별자는 백틱(backtick) 문자(역따옴표)로 둘러싸서 입력(예시 : '도서관')
- 주석
```sql
create database library; --주석내용 (-- 문자 이후부터 줄 끝까지)
/*
주석내용(여러 줄 가능)
*/
```

### 데이터베이스 생성
- 데이터베이스 생성
```sql
create { database | schema }
  [ if not exists ]
  데이터베이스이름;
```
  - if not exists를 명시하면,
    생성하려는 데이터베이스가 존재하지 않을 때만 생성 시도;
    존재한다면 아무런 일도 발생하지 않음
  - if not exists를 명시하지 않은 경우,
    생성하려는 데이터베이스가 이미 존재하면 에러 발생
```sql
[create database]

create database practice;
이 문장을 실행하면 practice라는 DB가 만들어짐
아까 배운 use practice;는 만들어진 DB를 지금 작업할 DB로 선택하는 명령어
---------------------------------------------------------------------------
[if not exists]

if not exists는 "같은 이름의 DB가 없으면 만들어라"라는 뜻
create database if not exists practice;
```
-
| practice의 상태 | if not exists없이 실행 | if not exists를 붙여서 실행 |
|-----------------|------------------------|----------------------------|
| 아직 없음 | DB 생성 | DB 생성 |
| 아직 있음 | 오류 발생 | 기존 DB를 그대로 두고 넘어감 |

### 기본 작업 DB 지정
- 기본 작업 DB 지정
```sql
use 데이터베이스이름;
```
  - 처음 접속할 때 default schema를 지정하면 그 지정한 DB가 기본 작업 DB로 지정됨
  - 기본 작업 DB로 지정하지 않으면 테이블을 사용할 때마다 [DB명.테이블명]으로 지칭해야 함
```sql
[예시]

방금 만든 practice를 지금 작업할 데이터베이스로 선택
use practice;

이후에는 테이블 이름만 써도 MySQL이 practice안에서 그 테이블을 찾음
use practice;
select * from book;

기본 작업 DB를 선택하지 않은 상태라면, practice.book처럼 'DB이름.테이블이름'으로 위치를 지정
select * from practice.book;
```

### 테이블 생성
- 단순화한 기본 형식
```sql
create table 테이블이름
  ( {열이름 데이터타입}* );
```
```sql
create table 도서(
  번호 int,
  제목 varchar(30),
  가격 int);
```
- 
| 열 이름 | 데이터 타입 | 넣을 수 있는 값의 예시 |
|---------|------------|-------------------------|
| 번호 | int | 정수 [100] |
| 제목 | varchar(30) | 최대 30글자의 문자열 ['데이터베이스 시스템'] |
| 가격 | int | 정수 [25000] |
```text
괄호 안에는 | 열 이름 데이터타입 | 순서로 적음
열과 열 사이는 쉼표로 구분하고, 마지막 열인 가격 int 뒤에는 쉼표가 없음

실행하면 번호, 제목, 가격 이라는 열 3개를 가진 빈 테이블이 생김
표에 적힌 100, '데이터베이스 시스템', 25000은 나중에 insert로 넣을 수 있는 예시 값
```
- 참고 : 테이블 구성 확인
```sql
describe 도서;

테이블의 구조 정보(칼럼 구성) 검색
```
- describe로 열 구성 확인하기
```sql
describe 도서;

방금 만든 도서 테이블에 어떤 열이 있고, 각 열의 데이터 타입이 뭔지 보여줌
결과에는 field는 열 이름, type은 데이터 타입
```

```sql
show create table 도서;

테이블 생성 시 사용된 create table 명령문을 보여줌
```
- show create table로 생성 구문 확인하기

### 데이터 입력
- 단순화한 기본 형식
```sql
insert into 테이블이름
  values (열_값_리스트);

insert into : 데이터를 삽입할 테이블 지정
values : 테이블에 삽입할 데이터 값 지정
테이블을 생성할 때 정의한 열의 순서대로 값을 입력
```
```sql
insert into 도서
  values (100, '데이터베이스 시스템', 25000);
```
- 앞에서 생성한 도서 테이블에 데이터를 삽입하는 명령어
- 
| 열 이름 | 데이터 타입 | 입력값 |
|---------|------------|--------|
| 번호 | INT | 100 |
| 제목 | VARCHAR(30) | '데이터베이스 시스템' |
| 가격 | INT | 25000 |
- 실행 전후 비교
```text
[실행 전 (CREATE TABLE만 실행한 상태)]

[도서 테이블]
+------+-------+------+
| 번호 | 제목  | 가격 |
+------+-------+------+
|      데이터 없음    |
+---------------------+
```
- [실행 후 (INSERT 실행)
- 
| 번호 | 제목 | 가격 |
|------|------|------|
| 100 | 데이터베이스 시스템 | 25000 |

### 이해도 확인 문제
- 앞에서 생성한 도서 테이블에 다음 데이터를 추가하는 SQL문을 작성하시오
- 
| 번호 | 제목 | 가격 |
|------|------|------|
| 200 | 컴퓨터네트워크 | 30000 |
```sql
[답] 

insert into 도서
  values (200, '컴퓨터네트워크', 30000); ⭕
```

### 데이터 검색
- 단순화한 기본 형식
```sql
select 열_리스트 from 테이블_리스트;

select : 검색할 열 지정
from : 검색할 대상 테이블 지정
* : 모든 열을 의미
```
- 모든 열을 검색하고자 하는 경우 : 열_리스트에 *를 사용
```sql
select * from 도서;
[모든 열 검색]
select * : 모든 열을 검색
from 도서 : 도서 테이블에서 검색

select 번호, 제목 from 도서;
[특정 열 검색]
select 번호, 제목 : 번호와 제목 열만 검색
from 도서 : 도서 테이블에서 검색
```

### 관계 대수와 비교(추가 설명)
- 7장에서 공부했던 연산과 연결해보기
```sql
π 번호, 제목(도서) - select 번호, 제목 from 도서;

둘 다 원하는 속성(열)을 추출한다는 공통점이 있음
다만, 관계 대수의 투영은 중복 튜플을 제거하지만, SQL의 일반적인 select는 중복을 유지
```

### 이해도 확인 문제
```text
[문제 1] 도서 테이블의 모든 열을 검색하는 SQL문을 작성하시오. ⭕

[답] select * from 도서;


[문제 2] 도서 테이블에서 제목과 가격만 검색하는 SQL문을 작성하시오. ⭕

[답] select 제목, 가격 from 도서;


[문제 3] SELECT는 DDL, DML, DCL 중 어디에 해당하는가? ❌

[답] DDL

[오답 풀이]
[DDL]
데이터베이스나 테이블의 구조를 생성, 변경, 삭제
[DML]
테이블 내부의 데이터를 검색, 삽입, 수정, 삭제
[DCL]
데이터베이스에 대한 접근 권한을 부여하거나 회수

select는 테이블의 구조를 변경하는 것이 아니라 내부 데이터를 검색하는 명령어이므로 DML

[문제 4] SELECT 번호 FROM 도서; 를 실행했을 때 원본 테이블의 차수도 1로 변경되는가? ⭕

[답] 원본 테이블은 원래의 상태로 유지
```

### 오답 확인 문제
```text
[문제 1] CREATE TABLE은 DDL, DML, DCL 중 어디에 해당하는가? ⭕

[답] 테이블을 생성하는 것이기 때문에 DDL


[문제 2] INSERT INTO와 SELECT의 공통점은 무엇인가? ⭕

[답] 테이블의 내부 데이터를 삽입, 검색하는 것이기 때문에 DML
```

### DB 생성 예제
- 데이터베이스 구축 절차
```text
[데이터베이스(스키마) 생성]
          ↓
[기본 작업 DB로 설정]
          ↓
      [테이블 생성]
          ↓
      [데이터 입력]
```
- 간단한 DB 생성 및 검색
```sql
use std150;  -- DB 서버 접속 시 default schema로 지정한 경우 불필요

create table 도서 (
  번호 int,
  제목 varchar(30),
  가격 int);

insert into 도서
  values (100, '데이터베이스 시스템', 25000);

select * from 도서;
```
- 실행 순서 및 결과
```sql
(1) 기본 작업 DB 지정
use std150;

[stdt150 데이터베이스]
 └── 기본 작업 DB로 지정


(2) 테이블 생성
create table 도서 (
  번호 int,
  제목 varchar(30),
  가격 int);

| 번호 | 제목 | 가격 |
차수 : 3
카디널리티 : 0
아직 데이터가 삽입되지 않은 빈 테이블


(3) 데이터 입력
insert into 도서
  values (100, '데이터베이스 시스템', 25000);

| 번호 |        제목        |  가격  |
|  100 | 데이터베이스 시스템 | 25000 |
차수 : 3
카디널리티 : 1
새로운 튜플이 추가됨


(4) 데이터 검색
select * from 도서;

| 번호 |        제목        |  가격  |
|  100 | 데이터베이스 시스템 | 25000 |
도서 테이블의 모든 열을 검색
원본 테이블은 변경되지 않음
```

### 이해도 확인 문제
- 다음 조건에 맞게 SQL문을 작성하시오
  - 데이터베이스 이름 : school
  - 테이블 이름 : 학생
  - 데이터베이스 생성부터 데이터 검색까지 작성
- 
| 열 이름 | 데이터 타입 |
|---------|------------|
| 학번 | int |
| 이름 | varchar(20) |
| 학과 | varchar(30) |
- 입력할 데이터
- 
| 학번 | 이름 | 학과 |
|------|------|-----|
| 100 | 김철수 | 컴퓨터공학과 |
```text
[문제 1] 데이터베이스 생성 ⭕

[답] create database school;


[문제 2] 기본 작업 DB 지정 ⭕

[답] use school;


[문제 3] 학생 테이블 생성 ⭕

[답]
create table 학생 (
  학번 int,
  이름 varchar(20),
  학과 varchar(30));


[문제 4] 데이터 입력 ⭕

[답]
insert into 학생
  values (100, '김철수', '컴퓨터공학과);


[문제 5] 모든 데이터 검색 ⭕

[답] select * from 학생;
```

### 테이블 종류
- 기본 테이블(base table)
  - 독자적으로 존재하는 테이블 : DBMS 파일로 생성되고 저장됨
  - create table문으로 만들어짐
```sql
create table 학생 (
  학번 int,
  이름 varchar(20),
  학과 varchar(30));

[데이터베이스]
    ├── 학생 테이블
    ├── 과목 테이블
    └── 등록 테이블

실제로 생성되고 저장되는 테이블
```
- 가상 테이블 (virtual table)
  - 어떤 기본 테이블로부터 유도되어 만들어지는 테이블
  - 독자적으로 존재 불가
  - create view문으로 만들어짐
```sql
create view 학생정보 as
  select 학번, 이름 from 학생;

[기본 테이블 : 학생]
(학번, 이름, 학과)
         |
         | CREATE VIEW
         ↓
[가상 테이블 : 학생정보]
(학번, 이름)
```
- 임시 테이블 (temporary table)
  - 질의문 처리 과정의 중간 결과로 만들어지는 테이블
  - DDL문으로 만들어지는 것이 아님
```text
[기본 테이블]
      ↓
[질의문 실행]
      ↓
[임시 테이블 : 중간 처리 결과]
      ↓
[최종 검색 결과]
```
```text
[핵심 암기]

기본 테이블 : 독자적으로 존재하고 실제 데이터를 저장
가상 테이블 : 기본 테이블로부터 유도되어 생성
임시 테이블 : 질의문 처리 과정에서 중간 결과로 생성

기본 테이블 → CREATE TABLE
가상 테이블 → CREATE VIEW
임시 테이블 → 질의문 처리 과정
```

### 이해도 확인 문제
```text
[문제 1] 테이블의 종류 3가지를 작성하시오. ⭕

[답] 기본 테이블, 가상 테이블, 임시 테이블


[문제 2] 기본 테이블과 가상 테이블의 차이점을 설명하시오. ⭕

[답] 기본 테이블은 독자적으로 생김, 가상 테이블은 독자적이 아닌 어떤 테이블에 유도되어 생김


[문제 3] 가상 테이블을 생성하는 SQL 명령어는? ⭕

[답] create view


[문제 4] 질의문 처리 과정에서 중간 결과로 만들어지는 테이블은? ⭕

[답] 임시 테이블


[문제 5] 가상 테이블은 독자적으로 존재할 수 있는가? ⭕

[답] 가상 테이블은 어떤 테이블이 존재해야 유도되어 존재 가능
```

### 테이블 생성
- 일반 형식
```sql
CREATE TABLE [ IF NOT EXISTS ] 테이블이름
    ( {열이름 데이터타입 [NOT NULL | NULL] [DEFAULT 값],}+
      [CONSTRAINT 이름] [PRIMARY KEY (열이름_리스트),]
      {[CONSTRAINT 이름] [UNIQUE (열이름_리스트),]}*
      {[CONSTRAINT 이름] [FOREIGN KEY(열이름_리스트)
          REFERENCES 테이블이름[(열이름_리스트)]
          [ON DELETE 옵션]
          [ON UPDATE 옵션],]}*
      {[CONSTRAINT 이름] [CHECK(조건)]}*
    );
```
- 기호의 의미
- 
| 기호 | 의미 |
|------|------|
| [] | 생략 가능 |
| {}+ | 1회 이상 반복 |
| {}* | 0회 이상 반복 |
| \| | 여러 항목 중 하나를 선택 |
  - 위 기호들은 문법을 설명하기 위한 기호이므로 실제 sql문에는 입력하지 않음
- 각 명령어의 의미
- 
| 명령어 | 의미 |
|--------|------|
| if not exists | 테이블이 존재하지 않을 경우에만 생성 |
| not null | null값 허용하지 않음 |
| null | null값 허용 |
| default | 기본값 설정 |
| constraint | 제약조건의 이름 지정 |
| primary key | 기본키 지정 |
| unique | 속성 값의 중복 제한 | 
| foreign key | 외래키 지정 |
| references | 참조할 테이블 및 열 지정 |
| on delete | 참조 대상 삭제 시 처리 방법 |
| on update | 참조 대상 수정 시 처리 방법 | 
| check | 데이터가 만족해야 하는 조건 지정 |

### not null / null
```sql
{열이름 데이터타입} [not  null | null] [default 값],}+

not null : 속성 값으로 null을 가질 수 없음
null : 속성 값으로 null을 가질 수 있음
일반 열에서 별도로 명시하지 않으면 null 값이 허용됨
```
```sql
[추가 예제]

create table 학생 (
  학번 int not null,
  이름 varchar(20) not null,
  학과 varchar(30)
);
```
- 
| 열 이름 | 데이터 타입 | null 허용 여부 |
|---------|------------|----------------|
| 학번 | int | 불가능 |
| 이름 | varchar(20) | 불가능 |
| 학과 | varchar(30) | 가능 |
```sql
insert into 학생
  values (100, '김철수', null);

실행 성공
```
```sql
insert into 학생
  values (200, null, '컴퓨터공학과');

실행 실패
- 이름에 not null 제약조건이 설정되어 있음
```

### default
- 속성의 기본값을 설정하는 명령어
- 데이터를 삽입할 때 해당 열의 값을 생략하면 설정된 기본값이 입력됨
```sql
[추가 예제]

create table 학생 (
  학번 int,
  이름 varchar(20),
  학년 int default 1
);
```
```sql
insert into 학생
  values (100, '감철수', default);
```
- 실행 결과
- 
| 학번 | 이름 | 학년 |
|------|------|------|
| 100 | 김철수 | 1 |
```text
not null : null 값이 들어가지 못하도록 제한
default : 값을 생략하거나 default를 지정했을 때 사용할 기본값 설정
```

### primary key(기본키) ⭐
- 기본키와 개체 무결성 제약조건을 설정하는 명령어
  - 튜플을 유일하게 식별할 수 있는 키
  - 중복된 값을 가질 수 없음
  - null값을 가질 수 없음
  - 하나의 테이블에는 하나의 기본키만 지정 가능
  - 여러 속성을 묶어서 하나의 기본키로 지정 가능
```sql
[(1) 단일 기본키]

primary key(고객아이디)


CREATE TABLE 고객 (
    고객아이디 VARCHAR(20),
    고객이름 VARCHAR(20),
    나이 INT,
    PRIMARY KEY(고객아이디)
);
```
- 
| 고객아이디(PK) | 고객이름 | 나이 |
|----------------|----------|------|
| apple | 김철수 | 20 |
| banana | 이영희 | 23 |
| orange | 박민수 | 25 |
  - 고객아이디는 중복될 수 없고 null도 될 수 없음
```sql
[(2) 복합 기본키]

primary key(주문고객, 주문제품)
```
- 
| 주문고객(PK) | 주문제품(PK) | 수량 |
|--------------|-------------|------|
| apple | P001 | 2 |
| apple | P002 | 3 |
| banana | P001 | 1 |
```text
주문고객과 주문제품을 합쳐서 하나의 기본키로 사용

(apple, P001)  → 가능
(apple, P002)  → 가능
(banana, P001) → 가능
(apple, P001)  → 중복이므로 추가 불가능

기본키가 2개인 것이 아니라 2개의 속성으로 구성된 하나의 기본키
```

### unique(유일성 제약조건) ⭐
- 속성 값의 중복을 허용하지 않음
- null 값을 가질 수 있음
- 대체키의 유일성을 충족하는데 사용
```sql
[추가 예제]

CREATE TABLE 학생 (
    학번 INT,
    이름 VARCHAR(20),
    이메일 VARCHAR(50),
    PRIMARY KEY(학번),
    UNIQUE(이메일)
);
```
- 
| 학번(PK) | 이름 | 이메일(unique) |
|----------|------|----------------|
| 100 | 김철수 | a@test.com |
| 200 | 이영희 | b@test.com | 
| 300 | 박민수 | null |
| 400 | 김민수 | null |
  - MySQL에서는 위와 같이 unique가 지정된 열에 여러 개의 null 값이 존재 가능

### primary key와 unique 비교 ⭐
- 
| 구분 | primary key | unique |
|------|--------------|-------|
| 중복 허용 | X | X |
| null 허용 | X | O |
| 테이블당 지정 개수 | 1개 | 여러 개 가능 |
| 주요 역할 | 기본키 지정 | 유일성 보장 |

### 이해도 확인 문제
```text
[문제 1] NOT NULL과 DEFAULT의 차이점을 설명하시오. ⭕

[답] not null은 null값 지정 불가, default는 값이 없을 경우 기본값 지정


[문제 2] PRIMARY KEY와 UNIQUE의 공통점과 차이점을 설명하시오. ⭕

[답] 중복 불가라는 공통점과 PK는 null값 불가 unique는 null값 가능이라는 차이점과 테이블 지정 개수 PK는 1개, unique는 여러 개 가능


[문제 3] 하나의 테이블에 PRIMARY KEY를 여러 개 지정할 수 있는가? ❌

[답] 가능하다 하지만 기본키를 속성 여러개로 해서 하나의 기본키인 것이다

[오답 풀이]
하나의 테이블에 PRIMARY KEY를 여러 개 지정할 수 없다.
하지만 여러 속성을 묶어서 하나의 기본키로 지정할 수 있다.


[문제 4] PRIMARY KEY는 어떤 무결성 제약조건과 관련이 있는가? ⭕

[답] 개체 무결성 제약조건


[문제 5] PRIMARY KEY(학번, 과목번호)는 기본키가 2개라는 의미인가? ⭕

[답] 기본키가 2개가 아니라 속성 값 2개를 한 개의 기본키로 지정한 것을 의미


[문제  6] sql 작성 문제 : 다음 조건에 맞게 학생 테이블을 생성하시오. ⭕
| 열 이름 | 데이터 타입 | 제약조건 |
|--------------------------------|
|  학번  |     int     |   기본키  |
|  이름  | varchar(20) | not null |
|  학년  |     int     |  기본값 1 |
| 이메일 | varchar(50) |  unique  |

[답]
create table 학생 (
  학번 int primary key,
  이름 varchar(20) not null,
  학년 int default 1,
  이메일 varchar(50) unique);
```

### 테이블 생성 (외래키, check)
- foreign key(외래키)
```sql
{[CONSTRAINT 이름] [FOREIGN KEY(열이름_리스트)
    REFERENCES 테이블이름[(열이름_리스트)]
    [ON DELETE 옵션]
    [ON UPDATE 옵션],]}*

외래키와 참조 무결성 제약조건을 설정
피참조 테이블의 기본키뿐만 아니라 대체키도 참고 가능
참조 대상 데이터가 삭제되거나 갱신될 때의 처리 방법을 지정할 수 있음
```
```sql
[이해를 위한 추가 예제]

CREATE TABLE 학생 (
    학번 INT,
    이름 VARCHAR(20),
    PRIMARY KEY(학번)
);

CREATE TABLE 등록 (
    학번 INT,
    과목번호 INT,
    PRIMARY KEY(학번, 과목번호),
    FOREIGN KEY(학번) REFERENCES 학생(학번)
);
```
```text
[학생 릴레이션]
(학번(PK), 이름)
   ↑
   | 참조
   |
[등록 릴레이션]
(학번(PK, FK), 과목번호(PK))


FOREIGN KEY(학번)
→ 현재 테이블의 학번을 외래키로 지정

REFERENCES 학생(학번)
→ 학생 테이블의 학번을 참조

학생 테이블에 존재하지 않는 학번을 등록 테이블에 입력하면 참조 무결성 제약조건을 위반
```

### on delete / on update ⭐
- 
| 명령어 | 의미 |
|--------|------|
| on delete | 참조 대상 튜플이 삭제될 때 처리 방법 |
| on update | 참조 대상 키 값이 변경될 때 처리 방법 |
- 처리 옵션 5가지
- 
| 옵션 | 의미 |
|------|------|
| set null | 외래키 값을 null로 변경 |
| set default | 외래키 값을 기본값으로 변경 |
| cascade | 삭제 또는 변경을 연쇄적으로 적용 |
| restrict | 삭제 또는 변경을 거절 |
| no action | 참조 무결성을 위반하는 연산을 허용하지 않음 |
  - MySQL의 innoDB에서는 set default를 지원하지 않으며, no action은 restrict와 동일하게 동작

### on delete set null
```sql
foreign key(학번) references 학생(학번)
  on delete set null

피참조 튜플이 삭제되면 외래키 값을 null로 설정
```
- 이해를 위해 외래키에 null이 허용되는 테이블을 가정
```text
[on delete set null 실습]

학생 테이블 (피참조 테이블)

| 학번(PK) | 이름 |
|-----------------|
|   100   | 김철수 |
|   200   | 이영희 |

      ↓ on delete set null

등록 테이블 (참조 테이블)

| 등록번호(PK) | 학번(FK) | 과목번호 |
|----------------------------------|
|      1      |   100   |   C001   |
|      2      |   200   |   C002   |


[학번 100 삭제 실행 결과]

학생 테이블 (피참조 테이블)

| 학번(PK) | 이름 |
|-----------------|
|   200   | 이영희 |

      ↓ on delete set null

등록 테이블 (참조 테이블)

| 등록번호(PK) | 학번(FK) | 과목번호 |
|----------------------------------|
|      1      |   null  |   C001   |
|      2      |   200   |   C002   |

학생 100이 삭제되고 등록 테이블의 외래키 값이 null로 변경됨

ON DELETE SET NULL
- 피참조 튜플 삭제
- 참조하는 튜플은 삭제하지 않음
- 해당 외래키 값만 NULL로 변경
- 외래키에 NULL 값이 허용되어야 함
```

### on update cascade
```sql
foreign key(학번) references 학생(학번)
  on update cascade
```
- 피참조 테이블의 키 값이 갱신되면 갱신된 값을 외래키에도 연쇄적으로 적용
```text
[on update cascade 실습]

학생 테이블 (피참조 테이블)

| 학번(PK) | 이름 |
|-----------------|
|   100   | 김철수 |
|   200   | 이영희 |

      ↓ on update cascade

등록 테이블 (참조 테이블)

| 학번(FK) | 과목번호 |
|--------------------|
|   100   |   C001   |
|   200   |   C002   |


[100 → 300 변경]

학생 테이블 (피참조 테이블)

| 학번(PK) | 이름 |
|-----------------|
|   300   | 김철수 |
|   200   | 이영희 |

      ↓ on update cascade

등록 테이블 (참조 테이블)

| 학번(FK) | 과목번호 |
|--------------------|
|   300   |   C001   |
|   200   |   C002   |

학생 테이블의 학번이 변경되면서 등록 테이블의 외래키도 자동 변경

ON UPDATE CASCADE
학생 테이블의 학번 : 100 → 300
등록 테이블의 학번 : 100 → 300

참조 대상의 변경 사항을 외래키에도 연쇄적으로 적용
```

### restrict (기본 옵션) ⭐
- on delete와 on update를 별도로 명시하지 않으면 restrict와 같은 방식으로 동작
```sql
foreign key(학번) references 학생(학번)
```
```text
[학생 테이블]
학번 100
    ↑
    | 참조 중
    |
[등록 테이블]
학번 100

학생 테이블의 학번 100을 삭제하려고 하면?
→ 등록 테이블에서 참조하고 있으므로 삭제 거절

학생 테이블의 학번 100을 300으로 변경하려고 하면?
→ 등록 테이블에서 참조하고 있으므로 변경 거절
```

### check
```sql
[기본 형식]

{[constraint 이름] [check(조건)]}*

정확하고 유효한 데이터를 유지하기 위한 데이터 무결정 제약조건
데이터를 삽입하거나 수정할 때에도 제약조건을 만족해야 함
```
```sql
[예제]

check(재고량 >= 0 and 재고량 <= 10000)

재고량이 0 이상 10000 이하여야 함


check(제조업체 = '한빛제과')

제조업체 값은 한빛제과여야 함


check(상태 in ('ready', 'running', 'done'))

상태는 지정된 세 가지 값 중 하나여야 함


check(종료일 >= 시작일)

종료일은 시작일보다 같거나 늦어야 함


성별 char(1) check(성별 in ('M', 'F'))

성별에 M 또는 F값을 허용함


단, 위 check 조건들만으로는 null 입력까지 금지하지는 않음
null을 금지하려면 not null도 지정해야 함
```
```sql
[추가 예제]

CREATE TABLE 학생 (
    학번 INT PRIMARY KEY,
    이름 VARCHAR(20),
    학년 INT,
    CHECK(학년 >= 1 AND 학년 <= 4)
);

입력할 학년      실행 결과  
    1             성공
    3             성공
    4             성공 
    0             실패 
    5             실패
```

### 이해도 확인 문제
- 제약조건 총정리 ⭐
- 
| 제약조건 | 역할 |
|----------|-----|
| not null | null 값 제한 |
| default | 기본값 설정 |
| primary key | 기본키 및 개체 무결성 |
| unique | 유일성 보장 | 
| foreign key | 외래키 및 참조 무결성 |
| check | 데이터 값의 조건 제한 |
| constraint | 제약조건 이름 지정 |

```text
[문제 1] FOREIGN KEY는 어떤 무결성 제약조건과 관련이 있는가? ⭕

[답] 참조 무결성


[문제 2] FOREIGN KEY와 REFERENCES의 차이점을 설명하시오. △

[답] fk는 외래키, references는 열 지정

[해설]
foreign key(학번) references 학생(학번)

foreign key : [현재 테이블]에서 외래키로 사용할 열을 지정
references : [참조할 대상 테이블]과 열을 지정


[문제 3] ON DELETE CASCADE와 ON DELETE SET NULL의 차이점을 설명하시오. △

[답] on delete cascade는 삭제 된 것을 연쇄적으로 적용, on delete set null은 삭제한 속성을 null값으로 지정

[해설]
set null은 삭제한 속성을 null로 지정하는 것이 아님
삭제된 튜플을 [참조하던 외래키 값]을 null로 변경하는 것


[문제 4] ON UPDATE CASCADE의 의미를 설명하시오. ⭕

[답] 값을 변경한 것을 연쇄적으로 적용한다는 의미


[문제 5] ON DELETE와 ON UPDATE 옵션을 명시하지 않으면 기본적으로 어떤 방식으로 동작하는가? ⭕

[답] restrict


[문제 6] CHECK 제약조건의 역할을 설명하시오. ⭕

[답] check 조건에 충족되는 것들만 적용 가능, 


[문제 7] CHECK 제약조건을 이용하여 점수가 0 이상 100 이하가 되도록 SQL문을 작성하시오. ❌

[답] check 점수 >= 0 and <= 100

[오답 풀이]
check (점수 >= 0 and 점수 <= 100)

틀린 이유 2가지
- check 조건을 소괄호로 감싸야 함
- and 뒤에도 비교 대상인 점수를 명시해야 함


[문제 8] SQL 작성 문제 : 다음 조건에 맞게 등록 테이블을 생성하시오. ❌

|  열 이름  | 데이터 타입 |       제약조건       |
|---------------------------------------------|
|   학번   |   int   | 기본키 구성 속성, 외래키 |
| 과목번호 | char(6) |     기본키 구성 속성     |
|   점수   |   int   |      0이상 100이하      |
- 학번과 과목번호를 복합 기본키로 지정
- 학번은 학생 테이블의 학번을 참조
- 참조 대상 삭제 시 cascade 적용
- 참조 대상 갱신 시 cascade 적용

[답]
create table 등록 (
  학번 int foreign key 과목번호,
  과목번호 char(6) primary key,
  점수 int <= 0 and >= 100,
  on delete cascade,
  on update cascade
);

[오답 풀이]
create table 등록 (
  학번 int,
  과목번호 char(6),
  점수 int,
  primary key(학번, 과목번호),
  foreign key(학번) references 학생(학번)
    on delete cascade
    on update cascade,
  check (점수 >= 0 and 점수 <= 100)
);

틀린 부분 하나씩 분석

(1) 복합 기본키 지정

primary key(학번, 과목번호),
학번과 과목번호를 묶어서 하나의 기본키로 지정해야 함


(2) 외래키 지정
foreign key(학번) references 학생(학번)

foreign key : 등록 테이블의 학번을 외래키로 지정
references : 학생 테이블의 학번을 참조


(3) cascade 지정
foreign key(학번) references 학생(학번)
  on delete cascade
  on update cascade,

on delete와 on update는 외래키에 대한 옵션이므로 중간에 쉼표를 넣으면 안됨


(4) check 지정
점수 int,
check(점수 >= 0 and 점수 <= 100)

데이터 타입과 check 조건을 지정해야 함
```

### 오답 확인 문제 
```text
[문제 1] check 작성 : 재고량이 0이상 500이하가 되도록 check 제약조건을 작성하시오. ⭕

[답]
check (재고량 >= 0 and 재고량 <= 500)


[문제 2] 테이블 생성 : 다음 조건에 맞게 주문 테이블을 생성하시오. ⭕
|    열 이름   |  데이터 타입 |   제약조건   |
|------------------------------------------|
|   주문번호   |     int     |     기본키    |
|  고객아이디  | varchar(20) |     외래키    |
|   주문수량   |     int     | 1이상 100이하 |
- 고객아이디는 고객 테이블의 고객아이디를 참조
- 참조 대상 삭제 시 restrict 적용
- 참조 대상 갱신 시 cascade 적용

[답]
create table 주문 (
  주문번호 int,
  고객아이디 varchar(20),
  주문수량 int,
  primary key (주문번호),
  foreign key (고객아이디) references 고객(고객아이디)
    on delete restrict
    on update cascade,
  check (주문수량 >= 1 and 주문수량 <= 100)
);
```

### 테이블 생성 예제
```sql
[ENROL(등록) 테이블]

CREATE TABLE ENROL (
    Sno INT NOT NULL,
    Cno CHAR(6) NOT NULL,
    Grade INT,
    PRIMARY KEY(Sno, Cno),
    FOREIGN KEY(Sno) REFERENCES STUDENT(Sno)
        ON DELETE CASCADE
        ON UPDATE CASCADE,
    CHECK(Grade >= 0 AND Grade <= 100)
);
```
- 속성 분석
- 
| 속성 | 의미 | 데이터 타입 |
|------|------|------------|
| Sno | 학번 | int |
| Cno | 과목번호 | char(6) |
| Grade | 성적 | int |
```text
[STUDENT 릴레이션]
(Sno(PK), ...)
    ↑
    │ 참조
    │
[ENROL 릴레이션]
(Sno, Cno, Grade)
 └───┬───┘
   복합 기본키

Sno : 기본키 구성 속성 + 외래키
Cno : 기본키 구성 속성
Grade : 0 이상 100 이하
```
- 제약조건 분석
- 
| 제약조건 | 의미 |
|----------|-----|
| not null | null값 입력 불가 |
| primary key(Sno, Cno) | 복합 기본키 지정 |
| foreign key(Sno) | Sno를 외래키로 지정 |
| references STUDENT(Sno) | STUDENT의 Sno 참조 |
| on delete cascade | 연쇄 삭제 |
| on update cascade | 연쇄 갱신 |
| check | 성적 범위 제한 |

### 데이터 타입 - 숫자(정수)
- 정수형 데이터 타입
- 
| 데이터 타입 | 크기 | 표현 가능 범위 |
|-------------|-----|----------------|
| tinyint | 1Byte | -128 ~ 127 |
| smallint | 2Byte | -32,768 ~ 32,767 | 
| mediunmint | 3Byte | -8,388,608 ~ 8,388,607 |
| int, integer | 4Byte | -2,147,483,648 ~ 2,147,483,647 |
| bigint | 8Byte | -2⁶³ ~ 2⁶³-1 |
```text
TINYINT   : 1Byte
SMALLINT  : 2Byte
MEDIUMINT : 3Byte
INT       : 4Byte
BIGINT    : 8Byte

1Byte = 8bit
```

### unsigned ⭐
- 부호 없는 정수를 의미하며, 음수를 저장하지 않고 0이상의 정수만 저장할 수 있음
```sql
int unsigned
```
- signed와 unsigned 비교
- 
| 데이터 타입 | signed(기본) | unsigned |
|-------------|--------------|----------|
| tinyint | -128 ~ 127 | 0 ~ 255 |
| smallint | -32,768 ~ 32,767 | 0 ~ 65,535 |
| int | -2,147,483,648 ~ 2,147,483,647 | 0 ~ 4,294,967,295 |
  - usigned의 최대값 : signed 최대값 * 2 + 1

### auto_increment (자동 증가) ⭐
- null을 입력하면 자동으로 번호가 부여됨
- 기본 설정에서는 1부터 1씨구 증가함
- 하나의 테이블에 하나의 열만 지정 가능함

```sql
[이해를 위한 추가 예제]

CREATE TABLE 학생 (
    학번 INT AUTO_INCREMENT,
    이름 VARCHAR(20),
    PRIMARY KEY(학번)
);

INSERT INTO 학생 VALUES(NULL, '김철수');
INSERT INTO 학생 VALUES(NULL, '이영희');
INSERT INTO 학생 VALUES(NULL, '박민수');


[학생 테이블]

        ↓ insert into 학생 values(null, '김철수')

| 학번(PK) |  이름  |
|------------------|
|    1    | 김철수 |

        ↓ insert into 학생 values(null, '이영희')

| 학번(PK) |  이름  |
|------------------|
|    1    | 김철수 |
|    2    | 이영희 |

        ↓ insert into 학생 values(null, '박민')

| 학번(PK) |  이름  |
|------------------|
|    1    | 김철수 |
|    2    | 이영희 |
|    3    | 박민수 |

insert를 실행하면 학번이 자동으로 부여됨
```

### serial
- 여러 제약조건이 포함된 데이터 타입의 별칭
```sql
serial

다음과 동일한 의미를 가지고 있음

bigint unsigned not null auto_increment unique
```
- 
| 구성 요소 | 의미 |
|-----------|------|
| bigint | 8Byte 정수 |
| unsigned | 부호 없는 정수 |
| not null | null값 저장 불가 |
| auto_increment | 자동 증가 |
| unique | 중복 불가 |
  - 주의 : serial에는 primary key가 포함되어 있지 않음

### 이해도 확인 문제
```text
[문제 1] TINYINT, SMALLINT, MEDIUMINT, INT, BIGINT의 저장 공간 크기를 각각 작성하시오. ⭕

[답] 1, 2, 3, 4, 8(Byte)


[문제 2] TINYINT의 표현 가능 범위를 작성하시오. ⭕

[답] -128 ~ 127


[문제 3] UNSIGNED 옵션의 의미를 설명하시오. ⭕

[답] 부호 없는 정수로, 0 이상의 정수만 저장할 수 있음


[문제 4] TINYINT UNSIGNED의 표현 가능 범위를 작성하시오. ⭕

[답] 0 ~ 255


[문제 5] INT UNSIGNED에 -100을 정상적으로 저장할 수 있는가? ⭕

[답] 불가능, unsigned는 음수를 저장할 수 없음


[문제 6] AUTO_INCREMENT의 역할을 설명하시오. ⭕

[답] 기본적으로 1부터 1씩 자동 증가


[문제 7] 하나의 테이블에 AUTO_INCREMENT를 여러 개 지정할 수 있는가? ⭕
 
[답] 테이블당 하나의 열만 지정 가능


[문제 8] SERIAL과 동일한 의미를 가지는 데이터 타입과 제약조건을 모두 작성하시오. △

[답] not null, auto_increment, unique (참조 무결성)

[해설]
bigint unsigned not null auto_increment unique
unique는 참조 무결성 제약조건이 아닌 유일성 제약조건

- 참고
primary key : 개체 무결성
foreign key : 참조 무결성
unique : 유일성
check : 데이터 값의 조건 제


[문제 9] SERIAL에는 PRIMARY KEY 제약조건이 포함되어 있는가? ⭕

[답] 기본키 제약조건인 개체 무결성 제약조건은 포함되어 있지 않음


[문제 10] ★ SQL 작성 문제 : 다음 조건에 맞게 상품 테이블을 생성하시오. ❌
| 열 이름 | 데이터 타입 | 제약조건 |
|----------------------------------|
| 상품번호 |      int     | 기본키, 자동 증가 |
|  상품명  |  varchar(30) |     not null     |
|   가격   | int unsigned |     not null     |
|  재고량  |      int     |      기본값 0     |

[답]
create table 상품 (
  상품번호 int,
  상품명 varchar(30) not null,
  가격 int unsigned not null,
  재고량 int default 0,
  primary key (상품번호),
  insert into 상품
    values (null, 'aaa', 2500)
);

[오답 풀이]
create table 상품 (
  상품번호 int auto_increment,
  상품명 varchar(30) not null,
  가격 int unsigned not null,
  재고량 int default 0,
  primary key (상품번호)
);

틀린 부분
(1) auto_increment 누락
-- 오답
상품번호 int,

-- 정답
상품번호 int auto_increment,


(2) create table과 insert into 혼동
create table은 테이블을 생성하는 명령어이고, insert into는 데이터를 삽입하는 명령어
-- 1. 테이블 생성 (DDL)
create table 상품 (
    상품번호 int auto_increment,
    상품명 varchar(30) not null,
    가격 int unsigned not null,
    재고량 int default 0,
    primary key(상품번호)
);

-- 2. 데이터 삽입 (DML)
insert into 상품
    values (null, 'aaa', 2500, default);

-- 3. 데이터 조회 (DML)
select * from 상품;
```

### 추가 오답 확인 문제
```text
[문제 1] SQL 작성 : 다음 조건에 맞게 고객 테이블을 생성하시오. ⭕
| 열 이름 | 데이터 타입 | 제약조건 |
|--------------------------------|
| 고객번호 |      int     | 기본키, 자동 증가 |
| 고객이름 |  varchar(20) |     not null     |
|  적립금  | int unsigned |     기본값 0     |
|  이메일  |  varchar(50) |      unique      |

[답]
create table 고객 (
  고객번호 int auto_increment,
  고객이름 varchar(20) not null,
  적립금 int unsigned default 0,
  이메일 varchar(50) unique,
  primary key (고객번호)
);
```

### 데이터 타입 (부동 소수점)
- 실수를 저장하기 위한 데이터 타입
- 정확한 값이 아닌 근사값을 저장
- 
| 데이터 타입 | 크기 | 설명 |
|------------|------|------|
| float | 4Byte | 단정밀도 실수 |
| double, real | 8Byte | 배정밀도 실수 |
  - double은 float보다 저장 공간이 크기 때문에 더 넓은 범위의 실수를 더 높은 정밀도로 표현할 수 있음

### 근사값이란?
- 실제 값과 완전히 동일하지는 않지만 매우 가까운 값을 의미
  - 예를 들어 float 타입에 0.1을 저장하면 내부적으로 다음과 같은 값이 저장
  ```text
  입력한 값 : 0.1
  실제 저장된 근사값 : 0.100000000000149131231231
  ```

### 데이터 타입 - 숫자
- 다음 SQL문 실행 결과는?
```sql
create table numbers (att1 float);
insert into numbers values (0.1);
select * from numbers where att1 = 0.1;

[실행 순서]
(1) 테이블 생성
create table numbers (att1 float);

att1
화면에는 0.1로 표시되더라도 내부적으로는 근사값이 저장


(2) 데이터 삽입
insert into numbers where(0.1);

 att1
| 0.1 |
화면에는 0.1로 표시되더라도 내부적으로는 근사값이 저장


(2) 데이터 조회
select * from numbers where att1 = 0.1;

[실행 결과]
Empty set
조회 조건을 만족하는 데이터가 나오지 않는 예제

[이유]
저장된 값 : 0.10000000149011612
비교할 값 : 0.1

두 값이 정확하게 일치하지 않음
→ 동등 비교 시 문제가 발생함
```
  - float, double 타입은 동등 비교 불가!

### 이해도 확인 문제
```text
[문제 1] FLOAT, DOUBLE, REAL의 저장 공간 크기를 각각 작성하시오. ⭕

[답] float : 4Byte, double, real : 8Byte


[문제 2] 부동 소수점 데이터 타입은 정확한 값을 저장하는가, 근사값을 저장하는가? ⭕

[답] 근사값을 저장


[문제 3] FLOAT와 DOUBLE의 차이점을 설명하시오. ⭕

[답] float은 4Byte + 단정밀도, double은 8Byte + 배정밀도


[문제 4] FLOAT와 DOUBLE의 동등 비교에서 문제가 발생하는 이유를 설명하시오. △

[답] float은 단정밀도로 소수점 7자리까지 되지만, double은 소수점 15~16자리로 근사값으로 저장되기 때문에 동등 비교에서 문제가 발생함

[오답 풀이]
소수점이 아닌 유효 숫자라고 표현해야 함
FLOAT와 DOUBLE은 정확한 값이 아닌 근사값을 저장하므로
오차가 발생하여 동등 비교 시 문제가 발생할 수 있다.


[문제 5] 다음 SQL문의 실행 결과와 그 이유를 작성하시오. ⭕

CREATE TABLE numbers (att1 FLOAT);
INSERT INTO numbers VALUES (0.1);
SELECT * FROM numbers WHERE att1 = 0.1;

[실행 결과]
Empty set

[이유]
att1 float은 0.1의 근사값으로 저장되기 때문에 att1과 0.1은 일치하지 않음
```

### 데이터 타입 - 고정 소수점
- 실수값을 정확하게 관리해야 할 경우 사용
- 부동 소수점과 달리 정확한 십진수 값을 저장할 수 있음
- 금액, 가격 등 정확한 계산이 필요한 데이터에 적합함
```sql
decimal[(M[,D])]
numeric[(M[,D])]
dec[(M[,D])]
fixed[M[,D])]

M : 전체 자릿수 - 최대값 : 65, 기본값 : 10
D : 소수점 이하 자릿수 - 최대값 : 30, 기본값 : 0
```

### DECIMAL(M, D) ⭐
```sql
decimal(5, 2)

전체 자릿수 : 5자리
소수점 이하 : 2자리
소수점 이상 : 5 - 2 = 3자리

최솟값 : -999.99
최댓값 :  999.99
```
- 부동 소수점과 고정 소수점 비교
- 
| 구분 | 부동 소수점 | 고정 소수점 |
|------|------------|-------------|
| 영어 | floating point | fixed point |
| 데이터 타입 | float, double, real | decimal, numeric, dec, fixed |
| 저장 방식 | 근사값 | 정확한 십진수 값 |
| 오차 | 발생 가능 | 지정된 정밀도 내에서 정확 |
| 사용 예시 | 온도, 거리, 측정값 | 금액, 가격, 급여 |
```sql
[이해를 위한 추가 예제]

CREATE TABLE 상품 (
    상품번호 INT PRIMARY KEY,
    상품명 VARCHAR(30),
    가격 DECIMAL(7, 2)
);

가격은 정확한 값을 관리해야 하므로 float보다 decimal을 사용하는 것이 적합
```

### 데이터 타입 - 숫자
- 숫자 : MySQL vs Oracle
- 
| 구분 | MySQL | Oracle |
|------|--------|-------|
| 숫자 데이터 타입 | tinyint, smallint, int 등 | number |
| 정수 길이 | int(5) | number(5) |
| 실수 길이 | decimal(5, 2) | number(5, 2) |
```sql
(1) 정수 길이 지정
MySQL

int(5)
- 숫자 5는 화면에 표시할 자릿수 (display width)를 의미
- 저장할 수 있는 정수의 자릿수를 제한하는 것이 아님


Oracle

number(5)
- 숫자 5는 저장할 수 있는 숫자의 자릿수를 제한함


1234567을 저장할 수 있는가?

MySQL - int(5) : 저장 가능
Oracle - number(5) : 저장 불가능

int(5) : 화면 표시 자릿수
number(5) : 실제 저장 자릿수 제한
```
```sql
(2) 실수 길이 지정
MySQL

decimal(5, 2)


Oracle

number(5, 2)

두 경우 모두 최대 999.99까지 표현할 수 있음
```

### 이해도 확인 문제
```text
[문제 1] 고정 소수점 데이터 타입을 사용하는 이유를 설명하시오. ⭕

[답] 근사값이 아닌 고정값으로 정확성 때문이다


[문제 2] 고정 소수점 데이터 타입의 종류 4가지를 작성하시오. △

[답] decimal, numberic, dec, fixed

[해설]
numberic → numeric

[문제 3] DECIMAL(M, D)에서 M과 D의 의미를 작성하시오. ⭕

[답]
M : 전체 자릿수
D : 소수점 자릿수


[문제 4] DECIMAL(6, 2)의 표현 가능 범위를 작성하시오. ⭕

[답] -9999.99 ~ 9999.99까지 가능


[문제 5] DECIMAL(8, 3)의 정수부와 소수부 자릿수를 작성하시오. ⭕

[답]
정수부 : 5자리
소수부 : 3자리


[문제 6] 부동 소수점과 고정 소수점의 차이점을 설명하시오. △

[답] 부동 소수점은 float, double, real의 소수점 차이로 동등 비교에서 근사값으로 인해 정확하지 않음
고정 소수점은 demical, numberic, dec, fixed의 고정된 소수점으로 동등 비교해서 정확한 값을 이뤄냄

[해설]
부동 소수점은 근사값을 저장하므로 오차가 발생할 수 있으며,
동등 비교 시 문제가 발생할 수 있다.

고정 소수점은 지정된 자릿수 내에서 정확한 십진수 값을
저장하므로 정확한 값의 관리가 필요한 경우 사용한다.


[문제 7] MySQL의 INT(5)와 Oracle의 NUMBER(5)의 차이점을 설명하시오. ❌

[답] 모르겠음

[오답 풀이]
MySQl int(5)는 다섯 자릿수 까지만 화면에 표시되는 것
Oracle number(5)는 다섯 자릿수 까지 제한 되는 것


[문제 8] MySQL의 INT(5)에 1234567을 저장할 수 있는가? ⭕

[답] 저장 가능


[문제 9] Oracle의 NUMBER(5)에 1234567을 저장할 수 있는가? ⭕

[답] 저장 불가능


[문제 10] SQL 작성 문제 : 다음 조건에 맞게 상품 테이블을 생성하시오. ⭕
| 열 이름 |  데이터 타입  |           제약조건           |
|------------------------------------------------------|
| 상품번호 |     int     |       기본키, 자동 증가       |
|  상품명  | varchar(30) |           not null          |
|   가 격  |  고정 소수점 | 전체 7자리, 소수점 이하 2자리 |
|  재고량  |     int     |        기본값 0, 0이상       |

[답]
create table 상품 (
  상품번호 int auto_increment,
  상품명 varchar(30) not null,
  가격 decimal(7, 2),
  재고량 int default 0,
  primary key (상품번호),
  check (재고량 >= 0)
);
```

### 데이터 타입 - 문자열
- 
| 데이터 타입 | 설명 | 길이 범위 |
|------------|------|-----------|
| char(길이) | 고정 길이 문자열 | 0 ~ 255 |
| varchar(길이) | 가변 길이 문자열 | 0 ~ 65535 |
  - char의 기본 길이는 1
  - 길이는 문자의 개수를 의미
  - Oracle에서는 varchar(길이)를 사용
- 참고 : varchar의 최대 길이는 문자 인코딩과 테이블의 행 크기 제한에 영향을 받음

### CHAR(고정 길이 문자열)
```sql
char(4)

- 문자열의 길이가 고정되어 있음
- 지정된 길이보다 짧은 문자열을 저장하면 오른쪽 남은 부분을 공백으로 채움
- 일반적인 검색 결과에서는 채워진 공백이 제거됨
```
```text
[저장 방식]

CHAR(4)에 'ab' 저장

+---+---+---+---+
| a | b |   |   |
+---+---+---+---+
          공백

저장 공간 : 4Byte (1Byte 문자 기준)

실제 문자열의 길이가 2자리여도 지정된 4자리만큼 공간을 사용
```

### VARCHAR(가변 길이 문자열)
```sql
varchar(4)

- 문자열의 길이가 가변적임
- 실제 문자열의 길이에 따라 저장 공간을 사용함
- 문자열의 길이 정보를 저장하기 위한 추가 공간이 필요함
```
```text
VARCHAR(4)에 'ab' 저장

+------+---+---+
| 길이 | a | b |
+------+---+---+
  1B    1B  1B

저장 공간 : 3Byte (1Byte 문자 기준)
```

### CHAR, VARCHAR 비교 예제
- 
| 입력값 | CHAR(4) 저장값 | 저장 공간 | VARCHAR(4) 저장값 | 저장 공간 |
|--------|----------------|----------|------------------|------------|
| '' | 공백 4개 | 4B | '' | 1B |
| 'ab' | 'ab  ' | 4B | 'ab' | 3B |
| 'abcd' | 'abcd' | 4B | 'abcd' | 5B |
| 'abcdefg' | 'abcd' | 4B | 'abcd' | 5B |
- 마지막 행처럼 지정된 길이를 초과하면 MySQL의 Strict Mode 설정에 따라 잘리는 대신 오류가 발생할 수도 있음
```text
'ab'

CHAR(4)
|  a  |  b  |  공백  |  공백  |
저장 공간 : 4Byte

VARCHAR(4)
|  길이2  |  a  |  b  |
저장 공간 : 3Byte

VARCHAR가 무조건 저장 공간을 적게 사용하는 것은 아님
위 예제에서 'abcd'를 저장하면 CHAR은 4Byte, VARCHAR은 길이 정보 때문에 5Byte를 사용


'abcd'

CHAR(4)
|  a  |  b  |  c  |  d  |
저장 공간 : 4Byte

VARCHAR(4)
|  길이4  |  a  |  b  |  c  |  d  |
저장 공간 : 5Byte
```

### CHAR vs VARCHAR
- 데이터 타입을 선택할 때 다음 세 가지를 고려해야함
  - 문자열의 길이가 고정적인가?
  - 문자열의 길이가 대개 비슷한가?
  - 값이 자주 변경되는가?
- 이해를 위한 추가 예제
- 
| 저장할 데이터 | 적합한 타입 | 이유 |
|--------------|------------|-------|
| 성별 코드 | CHAR(1) | 길이가 일정함 |
| 고정 8자리 학번 | CHAR(8) | 길이가 일정함 |
| 이름 | VARCHAR(20) | 길이가 다양함 |
| 주소 | VARCHAR(100) | 길이가 다양함 |
| 이메일 | VARCHAR(50) | 길이가 다양함 |
```text
[Row Migration과 Row Chaining]

VARVHAR는 문자열의 길이가 변경될 수 있기 때문에 다음과 같은 문제가 발생할 수 있음

(1) Row Migration (행 이동)
데이터의 길이가 증가하여 기존 공간에 저장하기 어려워지면 레코드 자체를 다른 공간으로 이동하는

[변경 전]

저장 공간 A
+----------------+
| 100 | abc      |
+----------------+

        ↓ 문자열 길이 증가

[변경 후]

저장 공간 A
+----------------+
|                |
+----------------+

저장 공간 B
+--------------------------+
| 100 | abcdefghijklmnop   |
+--------------------------+

레코드 자체를 다른 공간으로 이동


(2) Row Chaining(행 연결)
하나의 레코드를 기존 공간에 모두 저장하기 어려울 때 나머지 부분을 다른 공간에 저장하는 것

저장 공간 A
+----------------+
| 100 | abcdef   |
+----------------+
        |
        | 연결
        v
저장 공간 B
+----------------+
| ghijklmnop     |
+----------------+

레코드의 나머지 부분을 다른 공간에 저장

실제 저장 방식은 DBMS와 스토리지 엔진에 따라 달라질 수 있으며, 위 그림은 개념을 이해하기 위한 도식
```

### BINARY와 VARBINARY
- 문자열이 아닌 이진 데이터(바이트 스트링)을 저장하기 위한 데이터 타입
- 
| 데이터 타입 | 설명 | 최대 길이 |
|------------|-------|----------|
| BINARY | 고정 길이 이진 데이터 | 255 |
| VARBINARY | 가변 길이 이진 데이터 | 65535 |
```text
[문자열]
CHAR      : 고정 길이
VARCHAR   : 가변 길이

[이진 데이터]
BINARY    : 고정 길이
VARBINARY : 가변 길이
```

### 이해도 확인 문제
```text
[문제 1] CHAR와 VARCHAR의 차이점을 설명하시오. ⭕

[답] CHAR은 고정 길이, VARCHAR은 가변 길이


[문제 2] CHAR와 VARCHAR의 길이 범위를 각각 작성하시오. ⭕

[답]
CHAR : 0 ~ 255
VARCHAR : 0 ~ 65535


[문제 3] CHAR(5)에 'abc'를 저장하면 남은 공간은 어떻게 처리되는가? ⭕

[답] 공백 | a | b | c | 공백 | 공백 |


[문제 4] CHAR(5)와 VARCHAR(5)에 'abc'를 저장하면 각각 몇 Byte의 저장 공간을 사용하는가? ⭕
(문자당 1Byte, 길이 정보 1Byte 기준)

[답]
CHAR : 5Byte - | a | b | c | 공백 | 공백 |
VARCHAR : 4Byte - | 길이3 | a | b | c |


[문제 5] CHAR(5)와 VARCHAR(5)에 'abcde'를 저장하면 각각 몇 Byte의 저장 공간을 사용하는가? ⭕

[답]
CHAR : 5Byte - | a | b | c | d | e |
VARCHAR : 6Byte - | 길이5 | a | b | c | d | e |


[문제 6] VARCHAR는 CHAR보다 항상 적은 저장 공간을 사용하는가? ⭕

[답] 아니다


[문제 7] Row Migration과 Row Chaining의 차이점을 설명하시오. ⭕

[답]
Row Migration : 레코드  자체를 다른 공간으로 이동
Row Chaining : 레코드의 나머지 부분을 다른 공간에 저장


[문제 8] BINARY와 VARBINARY의 차이점을 설명하시오. ⭕

[답] 둘 다 바이스트링의 길이를 나타내는 것, BINARY는 고정 길이 이진 데이터 VARBINARY는 가변 길이 이진 데이터


[문제 9] Oracle에서 사용하는 가변 길이 문자열 데이터 타입은 무엇인가? ❌

[답] VARCHAR

[오답 풀이]
VARCHAR2


[문제 10] SQL 작성 문제 : 다음 조건에 맞게 학생 테이블을 생성하시오. ⭕
| 열 이름 | 데이터 타입 | 제약조건 |
|---------------------------------|
| 학번 | 고정 길이 문자열 8자리 | PRIMARY KEY |
| 이름 | 기변 길이 문자열 20자리 | NOT NULL |
| 성별 | 고정 길이 문자열 1자리 | M 또는 F |
| 나이 | 부호 없는 정수 INT | 0 이상 100 이하 |
| 이메일 | 가변 길이 문자열 50자리 | UNIQUE |

[답]
create table 학생 (
  학번 char(8),
  이름 varchar(20) not null,
  성별 char(1),
  나이 int unsigned,
  이메일 varchar(50) unique,
  primary key (학번),
  check (나이 >= 0 and 나이 <= 100),
  check (성별 = 'M' or 성별 = 'F')
);
```

### 문자셋 (Character Set)
- 문자를 컴퓨터에서 저장하고 표현하기 위한 문자 집합 및 인코딩 체계
  - 칼럼 단위로 문자셋을 관리
  - 서버, 데이터베이스, 테이블 단위로 기본 문자셋 설정 가능
  - 한 문자는 문자셋에 따라 1~4Byte를 차지
```text
[서버 (Server)]
      |
      v
[데이터베이스 (Database)]
      |
      v
[테이블 (Table)]
      |
      v
[칼럼 (Column)]

상위 단위에서 기본 문자셋을 설정할 수 있으며, 각 문자열 컬럼에 개별적인 문자셋을 지정할 수 있음
```
- 대표적인 문자셋 (추가 설명)
- 
| 문자셋 | 설명 |
|--------|------|
| ASCII | 영문, 숫자, 특수문자 |
| EUCKR | 한글 표현 가능 |
| UTF8MB3 | 최대 3Byte 유니코드 |
| UTF8MB4 | 최대 4Byte 유니코드, 이모지 표현 가능 |
```sql
[사용 가능한 문자셋 조회]

show character set;

MySQL에서 사용할 수 있는 문자셋 목록을 조회하는 명령어
```

### 콜레이션 (Collation)
- 문자열 칼럼 값의 비교나 정렬 순서를 결정하는 규칙
  - 문자열 타입의 칼럼은 독립적인 문자셋과 콜레이션을 가질 수 있음
- 
| 구분 | 역할 |
|------|------|
| Character Set | 문자를 어떻게 표현하고 저장할 것인가? |
| Collation | 문자열을 어떻게 비교하고 정렬할 것인가? |
```sql
[사용 가능한 콜레이션 조회]

show collation;
```
- 콜레이션의 종류
- 
| 종류 | 의미 | 특징 |
|-------|------|-----|
| *_ci | Case Insensitive | 대소문자 미구분 |
| *_cs | Case Sensitive | 대소문자 구분 |
| *_bin | Binary | 문자 데이터의 바이트 값 비교 |
```text
(1) _ci (대소문자 미구분)
대문자와 소문자를 동일하게 비교

'Apple' = 'apple'  → TRUE
'ABC'   = 'abc'    → TRUE
'A'     = 'a'      → TRUE


(2) _cs (대소문자 구분)
대문자와 소문자를 서로 다른 값으로 비교

'Apple' = 'apple'  → FALSE
'ABC'   = 'abc'    → FALSE
'A'     = 'a'      → FALSE


(3) _bin (바이트 값 비교)
문자 데이터의 바이트 값을 기준으로 비교

'A' → 65 (ASCII)
'a' → 97 (ASCII)

65와 97은 서로 다른 값

'A' = 'a' → FALSE
```
```text
[대소문자 미구분 시 주의할 점]

콜레이션이 대소문자를 구분하지 않더라도 데이터 자체는 입력된 내용 그대로 저장

[입력값]
Apple

      ↓ 저장 (_ci)

[실제 저장값]
Apple

      ↓ 비교

'Apple' = 'apple' → TRUE

즉, _ci 라고 해서 모든 대문자가 소문자로 변환되어 저장되는 것은 아님
```
- 이해를 위한 추가 SQL 예제
```sql
SELECT * FROM 학생
WHERE 이름 = 'kim';
```
- 저장된 데이터가 다음과 같다고 가정
- 
| 학번 | 이름 |
|------|------
| 100 | Kim |
| 200 | KIM |
| 300 | kim |
| 400 | Lee |
```text
[_ci 조회 결과]

학번 | 이름
100 | Kim
200 | KIM
300 | kim

3개 튜플 조회


[_cs 조회 결과]

학번 | 이름
300 | kim

1개 튜플 조회
```

### 이해도 확인 문제
```text
[문제 1] 문자셋(Character Set)이란 무엇인가? ⭕

[답] 문자를 컴퓨터에서 저장하고 표현하기 위한 문자 집합, 인코딩 체계


[문제 2] 문자셋은 어떤 단위로 관리되는가? ❌

[답] 컬럼 단위

[오답 풀이]
서버, 데이터베이스, 테이블


[문제 3] 기본 문자셋을 설정할 수 있는 단위 3가지를 작성하시오. ⭕

[답] ASCII, EUCKR, UTF8MB3


[문제 4] 한 문자는 문자셋에 따라 몇 Byte를 차지하는가? ⭕

[답] 1 ~ 4Byte


[문제 5] 사용 가능한 문자셋을 조회하는 SQL문을 작성하시오. ❌

[답] select character set;

[오답 풀이]
show character set;


[문제 6] 콜레이션(Collation)이란 무엇인가? ⭕

[답] 문자열 칼럼 값의 비교나 정렬 순서를 결정하는 규칙


[문제 7] 사용 가능한 콜레이션을 조회하는 SQL문을 작성하시오. ⭕

[답] show collation;


[문제 8] 다음 콜레이션의 특징을 각각 작성하시오. ⭕

[답]
_ci  : 대소문자 미구분
_cs  : 대소문자 구분
_bin : 문자 데이터의 바이트 값 비교


[문제 9] _ci 콜레이션을 사용하는 칼럼에 'Apple'을 저장하면 실제로 어떤 값이 저장되는가? ❌

[답] TRUE

[오답 풀이]
'Apple'


[문제 10] 다음 문자열의 비교 결과를 TRUE 또는 FALSE로 작성하시오. ⭕

[답]
_ci  : 'ABC' = 'abc' → TRUE
_cs  : 'ABC' = 'abc' → FALSE
_bin : 'ABC' = 'abc' → FALSE


[문제 11] 문자셋과 콜레이션의 차이점을 설명하시오. ❌

[답]

[오답 풀이]
문자셋은 문자를 컴퓨터에서 저장하고 표현하기 위한
문자 집합 및 인코딩 체계이다.

콜레이션은 문자열 칼럼 값의 비교 및 정렬 순서를
결정하는 규칙이다.
```

### 문자셋 및 콜레이션 설정 예제
```text
character set : 문자셋 설정
collate : 콜레이션 설정
```
```sql
(1) 데이터베이스 단위 설정
create database library character set euckr;

create database library : library 데이터베이스 생성
character set euckr : 기본 문자셋을 euckr로 설정

[DATABASE : library]
    문자셋 : euckr
    콜레이션 : euckr의 기본 콜레이션

콜레이션을 별도로 지정하지 않았으므로 해당 문자셋의 기본 콜레이션이 적용


(2) 테이블 단위 설정

create table t1 (...) character set utf8
  collate utf8_general_ci;

create table t1 : t1 테이블 생성
character set utf8 : 문자셋을 utf8로 설정
collate utf8_general_ci : 대소문자를 구분하지 않는 콜레이션 설정

[TABLE : t1]
    문자셋 : utf8
    콜레이션 : utf8_general_ci

    'ABC' = 'abc' → TRUE


(3) 칼럼 단위 설정

create table member (
  id varchar(10) not null collate latin1_general_cs,
  name varchar(20) not null collate utf8_bin,
  email varchar(100) not null
);

|  칼럼 |     문자셋    |      콜레이션      |       특징       |
|-------------------------------------------------------------|
|   id  |    latin1    | latin1_general_cs |   대소문자 구분   |
|  name |     utf8     |      utf8_bin     | 이진 값 기준 비교 |
| email | 테이블 기본값 |    테이블 기본값   |   상위 설정 적용   |

[TABLE : member]
    |
    +-- id
    |     문자셋 : latin1
    |     콜레이션 : latin1_general_cs
    |
    +-- name
    |     문자셋 : utf8
    |     콜레이션 : utf8_bin
    |
    +-- email
          문자셋 : 상위 설정 적용
          콜레이션 : 상위 설정 적용

⭐ id와 name은 character set을 직접 지정하지 않았는데도 콜레이션에 연계된 문자셋이 자동으로 적용된다는 것
```

### 문자셋 및 콜레이션 설정 규칙 ⭐
```sql
(1) 문자셋과 콜레이션을 모두 설정한 경우

character set utf8 collate utf8_general_ci

[적용 결과]
문자셋 : utf8
콜레이션 : utf8_general_ci

설정한 값을 그대로 적용함
단, 서로 호환되는 문자셋과 콜레이션이어야 함


(2) 문자셋만 설정한 경우

character set euckr

[적용 결과]
문자셋 : euckr
콜레이션 : euckr의 기본 콜레이션

해당 문자셋의 기본 콜레이션이 자동으로 적용됨


(3) 콜레이션만 설정한 경우

collate latin1_general_cs

[적용 결과]
문자셋 : latin1
콜레이션 : latin1_general_cs

콜레이션과 연계된 문자셋이 자동으로 적용됨


(4) 둘 다 설정하지 않은 경우
상위 단위의 문자셋과 콜레이션이 적용됨

[데이터베이스]
       |
       | 기본 설정 상속
       v
    [테이블]
       |
       | 기본 설정 상속
       v
     [칼럼]

칼럼에 별도 설정이 없다면 테이블의 설정을 적용하고, 테이블에도 별도 설정이 없다면 데이터베이스의 설정을 적용함
```
- 설정 규칙 한눈에 정리
- 
| 문자셋 설정 | 콜레이션 설정 | 적용 결과 |
|-------------|--------------|-----------|
| O | O | 설정한 값 그대로 적용 |
| O | X | 해당 문자셋의 기본 콜레이션 적용 |
| X | O | 해당 콜레이션과 연계된 문자셋 적용 |
| X | X | 상위 단위의 설정 적용 |

### 이해도 확인 문제
```text
[문제 1] 문자셋을 설정할 때 사용하는 SQL 키워드는 무엇인가? ⭕

[답] character set 문자셋이름


[문제 2] 콜레이션을 설정할 때 사용하는 SQL 키워드는 무엇인가? ⭕

[답] collate 콜레이션이름


[문제 3] 문자셋과 콜레이션을 모두 설정하면 어떻게 적용되는가? ⭕

[답] 그대로 적용


[문제 4] 문자셋만 설정하면 콜레이션은 어떻게 결정되는가? △

[답] 문자셋에 맞는 콜레이션으로 적용

[해설] 해당 문자셋의 기본 콜레이션이 적용


[문제 5] 콜레이션만 설정하면 문자셋은 어떻게 결정되는가? ⭕

[답] 콜레이션에 맞는 문자셋 적용


[문제 6] 문자셋과 콜레이션을 모두 설정하지 않으면 어떻게 적용되는가? ⭕

[답] 상위 문자셋과 콜레이션으로 적용


[문제 7] 다음 SQL문에서 적용되는 문자셋과 콜레이션의 특징을 작성하시오. △

id VARCHAR(10) NOT NULL COLLATE latin1_general_cs

[답]
문자셋 : latin_general과 연계되는 문자셋
콜레이션 : latin_general
특징 : 대소문자 구분

[해설]
문자셋 : latin1
콜레이션 : latin1_general_cs
특징 : 대소문자 구분


[문제 8] 다음 SQL문에서 적용되는 문자셋과 콜레이션의 특징을 작성하시오. △

name VARCHAR(20) NOT NULL COLLATE utf8_bin

[답]
문자셋 : utf8_bin과 관련된 문자셋
콜레이션 : utf8_bin
특징 : 없음

[해설]
문자셋 : utf8
콜레이션 : utf8_bin
특징 : 문자 데이터의 바이트 값 비교


[문제 9] SQL 작성 문제 : 다음 조건에 맞게 데이터베이스를 생성하시오. ⭕
|       항목       |       조건       |
|------------------------------------|
| 데이터베이스 이름 |      school     |
|      문자셋      |      utf8       |
|     콜레이션     | utf8_general_ci |

[답]
create database school
character set utf8
collate utf8_general_ci;


[문제 10] SQL 작성 문제 : 다음 조건에 맞게 회원 테이블을 생성하시오. △
| 열 이름 |  데이터 타입  |               제약조건               |
|--------------------------------------------------------------|
| 회원번호 |     int     |            기본키, 자동 증가          |
| 아이디 |  varchar(20) |  not null, unique, latin1_general_cs |
|  이름  |  varchar(20) |           not null, utf8_bin         |
| 이메일 | varchar(100) |                 unique               |

테이블의 기본 문자셋은 utf8, 기본 콜레이션은 utf8_general_ci로 설정하시오.

[답]
create table 회원 (
  회원번호 int auto_increment,
  아이디 varchar(20) not null unique latin1_general_cs,
  이름 varchar(20) not null utf8_bin,
  이메일 varchar(100) unique,
  primary key (회원번호),
);

[해설]
create table 회원 (
  회원번호 int auto_increment,
  아이디 varchar(20) not null unique collate latin1_general_cs,
  이름 varchar(20) not null collate utf8_bin,
  이메일 varchar(100) unique,
  primary key (회원번호),
);
character set utf8
collate utf8_general_ci;
```

### 날짜/시간 데이터 타입
- 
| 데이터 타입 | 설명 | 형식 |
|------------|------|------|
| date | 날짜 | yyyy-mm-dd |
| time | 시간 | hh:mm:ss |
| datetime | 날짜 + 시간 | yyyy-mm-dd hh:mm:ss |
| timestamp | 날짜 + 시간 | yyyy-mm-dd hh:mm:ss |
| year | 연도 | yyyy |
```text
[저장 예시]

DATE      : 2026-11-30
TIME      : 15:30:00
DATETIME  : 2026-11-30 15:30:00
TIMESTAMP : 2026-11-30 15:30:00
YEAR      : 2026

⭐ datetime과 timestamp의 차이점
```

### DATATIME vs TIMESTAMP
- (1) datatime
  - 입력된 값을 그대로 저장함
  - 시간대(Time Zone)에 영향을 받지 않음
```text
[입력값]
2026-11-30 15:00:00
          |
          v
[저장값]
2026-11-30 15:00:00
          |
          v
[조회값]
2026-11-30 15:00:00
```
- (2) timestamp
  - 1970-01-01 00:00:00 UTC를 기점으로 지난 시간을 초 단위로 저장함
  - 조회할 때 설정된 시간대에 맞게 변환됨
  - 시간대와 연관하여 처리하고자 하는 데이터에 적합함

- 
| 구분 | DATETIME | TIMESTAMP |
|------|----------|-----------|
| 저장 방식 | 입력값 그대로 | UTC 기준 시간 |
| 시간대 영향 | X | O |
| 조회 시 시간대 변환 | X | O |
| 사용 예시 | 생년월일과 시간, 현지 일정 | 로그인 기록, 접속 기록 |

### 현재 날짜 및 시간 자동 설정 ⭐
```sql
datetime default current_timestamp
on update current_timestamp
```
```sql
(1) default current_timestamp
레코드가 insert될 때 값을 별도로 입력하지 않으면 현재 날짜와 시간을 자동으로 저장함

가입시간 datetime default current_timestamp


(2) on update current_timestamp
레코드의 다른 값이 변경될 때 현재 날짜와 시간으로 자동 갱신함

수정시간 datetime default current_timestamp
on update current_timestamp
```
```sql
[이해를 위한 추가 SQL 예제]

create table 회원 (
  회원번호 int auto_increment,
  이름 varchar(20) not null,
  가입시간 datetime default current_timestamp,
  수정시간 datetime default current_timestamp,
    on update current_timestamp,
  primary key (회원번호)
);

INSERT 실행
2026-11-30 15:00:00
|  이름  |  가입시간 | 수정시간 |
| 홍길동 | 15:00:00 | 17:00:00 |

UPDATE 실행
2026-11-30 17:00:00
|  이름  |  가입시간 | 수정시간 |
| 김철수 | 15:00:00 | 17:00:00 |

가입시간은 유지되고 수정시간만 자동 갱신됨

timestamp라고 무조건 자동 갱신되는 것은 아님
명시적으로 default와 on update를 설정하는 것이 확실함
```

### 대용량 객체 (LOB)
- LOB (Large Object)
  - 이미지, 동영상, 사운드 등 대용량 데이터를 저장하기 위한 데이터 타입
- BLOC (Binary Large Object)
  - 대용량 이진 데이터를 저장하기 위한 데이터 타입
- 
| 데이터 타입 | 최대 저장 용량 |
|-------------|---------------|
| TINYBLOB | 255B |
| BLOB | 65,535B (약 64KB) |
| MEDIUMBLOB | 17,777,215B (약 16MB) |
| LONGBLOB | 4,294,967,295B (약 4GB) |
  - Oracle : BLOB을 사용

### BINARY, VARBINARY, BLOB 비교 ⭐
- 
| 데이터 타입 | 특징 |
|------------|------|
| BINARY | 고정 길이 이진 데이터 |
| VARBINARY | 가변 길이 이진 데이터 | 
| BLOB | 대용량 이진 데이터 |
```text
[이진 데이터]
      |
      +-- 고정 길이 : BINARY
      |
      +-- 가변 길이 : VARBINARY
      |
      +-- 대용량    : BLOB
                        |
                        +-- TINYBLOB
                        +-- BLOB
                        +-- MEDIUMBLOB
                        +-- LONGBLOB
```
```sql
[이해를 위한 추가 SQL 예제]

CREATE TABLE 파일 (
    파일번호 INT AUTO_INCREMENT,
    파일이름 VARCHAR(100),
    이미지 BLOB,
    동영상 LONGBLOB,
    등록시간 DATETIME DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (파일번호)
);
```

### 이해도 확인 문제
```text
[문제 1] 날짜와 시간 데이터 타입 5가지를 작성하시오. △

[답] datetime, stamptime, date, time, year

[해설]
stamptime → timestamp

[문제 2] DATETIME과 TIMESTAMP의 차이점을 설명하시오. △

[답]
DATETIME : 시간대에 영향을 받지 않음, 입력값 그대로만 저장
TIMESTAMP : 조회 시 설정된 시간대에 맞게 변환, 시간이 지금의 시간과 맞춰지게 계속 변환

[해설]
DATETIME : 입력된 값을 그대로 저장하며 시간대에 영향을 받지 않는다.
TIMESTAMP : UTC를 기준으로 저장하며 조회할 때 설정된 시간대에 맞게 변환된다.


[문제 3] TIMESTAMP가 시간을 저장하는 기준 시점을 작성하시오. ❌

[답] 1970-00-00 00:00:00

[오답 풀이] 1970-01-01 00:00:00 UTC


[문제 4] DEFAULT CURRENT_TIMESTAMP의 역할을 설명하시오. ⭕

[답] 입력값이 따로 있지 않으면 현재의 날짜와 시간으로 설정됨


[문제 5] ON UPDATE CURRENT_TIMESTAMP의 역할을 설명하시오. ⭕

[답] 갱신된 입력값의 현재 시간으로 설정됨


[문제 6] LOB와 BLOB의 영어 풀네임을 작성하시오. ⭕

[답]
LOB : Large Object (대용량 객체)
BLOB : Binary Large Object (대용량 이진 데이터)


[문제 7] BLOB 데이터 타입 4가지를 작성하시오. ⭕

[답] tinyblob, blob, mediumblob, longblob


[문제 8] 각 데이터 타입의 최대 저장 용량을 작성하시오. ⭕
(근삿값으로 작성 가능)

[답]
TINYBLOB : 255b
BLOB : 64kb
MEDIUMBLOB : 16mb 
LONGBLOB : 4gb


[문제 9] BINARY, VARBINARY, BLOB의 차이점을 설명하시오. ⭕

[답]
BINARY : 고정 갈이 이진 데이터
VARBINARY : 가변 길이 이진 데이터
BLOB : 대용량 이진 데이터


[문제 10] SQL 작성 문제 : 다음 조건에 맞게 게시글 테이블을 생성하시오. ⭕
|  열 이름  |  데이터 타입  |              제약조건              |
|-------------------------------------------------------------|
| 게시글번호 |      INT     |         기본키, 자동 증가         |
|    제목   | VARCHAR(100) |             NOT NULL             |
|   이미지  |     BLOB     |               없음                |
|   작성일  |   DATETIME   |     현재 날짜 및 시간 자동 저장     |
|   수정일  |   DATETIME   | 현재 날짜 및 시간 자동 저장 및 갱신 |
|   조회수  |      INT     |         부호 없음, 기본값 0        |

[답]
create table 게시글 (
  게시글번호 int auto_increment,
  제목 varchar(100) not null,
  이미지 blob,
  작성일 datetime default current_timestamp,
  수정일 datetime default current_timestamp
    on update current_timestamp,
  조회수 int unsigned default 0,
  primary key (게시글번호)
);
```

### 대용량 객체 (TEXT, BLOB)
- 1. 대용량 텍스트 데이터 (TEXT)
  - 앞 페이지에서 배운 BLOB은 이미지, 동영상, 사운드 등의 대용량 이진 데이터를 저장하는 데이터 타입
  - 이번에 배우는 TEXT는 대용량 텍스트 데이터를 저장하기 위한 데이터 타입
    - 문자셋(Character Set)을 가짐
    - 콜레이션(Collation)을 가짐
- 
| 데이터 타입 | 최대 저장 용량 |
|-------------|---------------|
| TINYINT | 255B |
| TEXT | 66,535B (약 64KB)
| MEDIUMTEXT | 16,777,215B (약 16MB) |
| LONGTEXT | 4,294,295B (약 4GB) |
  - Oracle : CLOB(Character Large Object)을 사용

### CHAR, VARCHAR, TEXT 비교
- 
| 데이터 타입 | 특징 |
|------------|-------|
| CHAR | 고정 길이 문자열 (최대 255자) |
| VARCHAR | 가변 길이 문자열 |
| TEXT | 대용량 텍스트 데이터 |
```text
[문자열 데이터]
       |
       +-- 고정 길이 : CHAR
       |
       +-- 가변 길이 : VARCHAR
       |
       +-- 대용량    : TEXT
                        |
                        +-- TINYTEXT
                        +-- TEXT
                        +-- MEDIUMTEXT
                        +-- LONGTEXT
```
- BLOB과 함께 비교하기
- 
| 구분 | 문자열 데이터 | 이진 데이터 |
|-------|--------------|------------|
| 고정 길이 | CHAR | BINARY |
| 가변 길이 | VARCHAR  VARBINARY |
| 대용량 | TEXT | BLOB | 
| Oracle 대용량 타입 | CLOB | BLOB |
  - 저장 용량은 BLOB과 TEXT가 동일하니까 따로 외울 필요 X
```sql
[추가 sql 예제]

CREATE TABLE 게시글 (
    게시글번호 INT AUTO_INCREMENT,
    제목 VARCHAR(100) NOT NULL,
    내용 TEXT,
    이미지 BLOB,
    작성일 DATETIME DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (게시글번호)
);

[게시글 테이블]
      |
      +-- 게시글번호 : INT
      +-- 제목       : VARCHAR
      +-- 내용       : TEXT (대용량 문자열)
      +-- 이미지     : BLOB (대용량 이진 데이터)
      +-- 작성일     : DATETIME
```

### TEXT, BLOB 사용 시 주의사항 ⭐
```text
(1) 임시 테이블 생성
임시 테이블에 TEXT나 BLOB 타입이 필요하면 메모리가 아닌 디스크에 생성하게 됨

        메모리                                    디스크                        
- 상대적으로 빠름                   - 상대적으로 느림 
- 일반적인 메모리 임시 테이블        - TEXT, BLOB을 포함한 임시 테이블 (강의자료 기준)

디스크 접근은 일반적으로 메모리 접근보다 느리기 때문에 검색 성능이 저하될 수 있음

참고로 실제 최신 MySQL에서는 버전 및 임시 테이블 스토리지 엔진에 따라 메모리에서도
TEXT나 BLOB을 처리 가능


(2) SELECT * 사용을 피하는 것이 좋음
TEXT, BLOB 칼럼이 포함된 테이블에서는 SELECT * FROM ... 형태의 쿼리를 사용하지 않는 것이 좋음

[예시]
| 게시글번호 |    제목    |  내용(TEXT)  | 이미지(BLOB) |
|-----------------------------------------------------|
|     1     |  공지사항  | 대용량 텍스트 | 이미지 데이터 |
|     2     | 자유게시글 | 대용량 텍스트 | 이미지 데이터 |

[권장하지 않는 방법]
select * from 게시글;

[조회 대상]
게시글번호  O
제목        O
내용        O
이미지      O

필요하지 않은 대용량 데이터까지 모두 조회하게 됨

[권장하는 방법]
SELECT 게시글번호, 제목
FROM 게시글;

[조회 대상]
게시글번호  O
제목        O
내용        X
이미지      X

필요한 칼럼만 조회하여 불필요한 데이터 처리를 줄일 수 있음


(3) CAST(), SUBSTRING() 함수 사용
필요한 경우 CAST(), SUBSTRING() 함수를 이용하여 CHAR, VARCHAR 형태로 변환하거나 일부 문자열만 조회 할 수 있음

[이해를 위한 추가 예제]

SELECT CAST(내용 AS CHAR(100))
FROM 게시글;
- 내용을 CHAR 형태로 변환하여 조회함

SELECT SUBSTRING(내용, 1, 100)
FROM 게시글;
- 내용의 첫 번째 문자부터 100개의 문자를 조회함

|     함수     |        역할        |
|----------------------------------|
|    CAST()   |   데이터 타입 변환   |
| SUBSTRING() | 문자열의 일부분 추출 |
```

### 이해도 확인 문제
```text
[문제 1] TEXT 데이터 타입이란 무엇인가? ⭕

[답] 대용량 텍스트 데이터


[문제 2] TEXT 데이터 타입이 가지는 문자열 관련 설정 2가지를 작성하시오. ❌

[답] char, varchar

[오답 풀이]
문자셋(character set)
콜레이션(collation)


[문제 3] TEXT 데이터 타입 4가지를 작성하시오. ⭕

[답] tinytext, text, mediumtext, longtext


[문제 4] 각 데이터 타입의 최대 저장 용량을 작성하시오. ⭕
(근삿값으로 작성 가능)

[답]
TINYTEXT : 255b
TEXT : 64kb
MEDIUMTEXT : 16mb
LONGTEXT : 4gb


[문제 5] Oracle에서 대용량 텍스트 데이터를 저장하는  데이터 타입과 영어 풀네임을 작성하시오. ⭕

[답] clob : character large object


[문제 6] 다음 데이터 타입의 특징을 작성하시오. ⭕

[답]
CHAR : 고정 문자열 길이 
VARCHAR : 가변 문자열 길이
TEXT : 대용량 텍스트 데이터
BINARY : 고정 이진 데이터 길이
VARBINARY : 가변 이진 데이터 길이
BLOB : 대용량 이진 데이터


[문제 7] 강의자료에 따르면 임시 테이블에 TEXT 또는 BLOB 타입이 필요할 경우 어디에 생성되는가? ⭕

[답] 디스크


[문제 8] TEXT, BLOB 칼럼이 포함된 테이블에서 SELECT * FROM ... 형태의 쿼리를 피해야 하는 이유는? ⭕

[답] 필요하지 않은 데이터들 까지 조회됨


[문제 9] TEXT, BLOB 데이터를 변환하거나 일부만 조회하기 위해 사용하는 함수 2가지를 작성하시오. ⭕

[답] cast(), substring()


[문제 10] SQL 작성 문제 : 다음 조건에 맞게 상품 테이블을 생성하시오. △
| 열 이름 | 데이터 타입 | 제약조건 |
|--------------------------------|
| 상품번호 | int | 기본키, 자동 증가 |
| 상품명 | varchar(50) | not null |
| 상품설명 | text | not null |
| 상품이미지 | mediumblob | 없음 |
| 가격 | int | 부호 없음, 기본값 0 |
| 등록시간 | datetime | 현재 날짜 및 시간 자동 저장 |
| 수정시간 | datetime | 현재 날짜 및 시간 자동 저장 및 갱신 |

테이블의 기본 문자셋은 utf8, 기본 콜레이션은 utf8_general_ci로 설정하시오

[답]
create table 상품 (
  상품번호 int auto_increment,
  상품명 varchar(50) not null,
  상품설명 text not null,
  상품이미지 mediumblob,
  가격 int unsigned default 0,
  등록시간 datetime default current_timestamp,
  수정시간 datetime default current_timestamp
    on update current_timestamp,
  primary key (상품번호)
)
character set utf8
collate utf8_general_ci;
```

##### ✍️작성자: 박지안
##### 🗓️ 작업일: 2026-11-30
