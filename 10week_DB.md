# 📚 2학년 데이터베이스 (Data Base)
## 10 : SQL 테이블 변경, 조작 및 함수

### Introduction
```text
[사용자]
   ↕ 데이터 언어(SQL)
 [DBMS] ↔ [데이터베이스 관리자]
   ↕
[데이터베이스]
   ↕
[하드웨어]

예를 들어 Workbench에서 select * from 도서;를 실행하면, MySQL(DBMS)이 SQL을 받아서 데이터베이스에 저장된 도서 테이터를 읽고
결과를 돌려줌. 옆에 있는 데이터베이스 관리자는 DBMS를 통해 사용자 권한이나 데이터베이스 운영을 관리하는 사람

SQL : 요청에 쓰는 언어
DBMS : 요청을 처리하는 소프트웨어
데이터베이스 : 데이터가 저장된 집합
```

### 실습용 테이블 준비
- PDF에 나온 도서 테이블은 열이 3개
- 
| 열 이름 | 자료형 | 의미 |
|---------|--------|------|
| 번호 | int | 도서 번호를 정수로 저장 |
| 제목 | varchar(30) | 제목을 최대 30글자까지 저장 |
| 가격 | int | 가격을 정수로 저장 |
```sql
[9장에서 배운 문법으로 이 구조를 만들면 이렇게 됨]

create table 도서  (
  번호 int,
  제목 varchar(30),
  가격 int
);

이 코드를 실행하면 열 3개, 행 0개인 빈 테이블이 생김
여기서 열을 추가하면 테이블 구조가 바뀌고, 책 한 권을 등록하면 행이 추가
```

### ALTER TABLE로 열 추가, 삭제
- 테이블 변경
```text
ALTER TABLE은 이미 만들어진 테이블의 구조를 바꾸는 명령어
도서 테이블에 구입일자 열을 추가하는 것이 이번 예제
CREATE TABLE처럼 테이블 정의를 다루므로 DDL에 속함
```
- 열 추가와 삭제
```sql
[1. ADD로 열 추가하기]

alter table 도서
add column 구입일자 datetime default '2009-11-01';
```
  - alter table 도서 : 도서 테이블의 구조를 바꿈
  - add column 구입일자 : 구입일자라는 열을 추가
  - datetime : 날짜와 시각을 저장하는 자료형
  - default '2009-11-01' : 새 행을 넣을 때 구입일자를 생략하면 2009-11-01 00:00:00이 들어감
- add column 뒤에는 create table에서 열을 정의할 때처럼 [열 이름 → 자료형 → 기본 값] 순으로 쓰면 됨
```sql
[2. DROP으로 열 삭제하기]

alter table 도서
drop column 구입일자;
```
  - 구입일자 열과 그 열에 저장된 값이 함께 삭제
  - 도서의 각 행에는 번호, 제목, 가격이 그대로 남음

### 기본키와 외래키 추가, 삭제
- 명령어로 열에 적용되는 제약조건을 추가하고 삭제
```sql
[기본키 추가]

alter table 도서
add primary key (번호);

도서 테이블의 번호를 기본키로 지정
기존 도서 번호가 101, 102, 103이면 지정 할 수 있고,
중복된 번호나 NULL이 있으면 먼저 데이터를 정리해야 함
```
```sql
[기본키 삭제]

alter table 도서
drop primary key;

이 명령은 번호 열에 걸린 기본키 제약을 제거
번호 열과 그 안의 데이터는 그대로 있음
```

- 도서에 출판사번호 열이 있고, 출판사 테이블의 번호가 기본키라고 가정
```sql
[외래키 추가]

alter table 도서
add constraint fk_도서_출판사
foreign key (출판사번호)
references 출판사 (번호);
```
  - foreign key (출판사번호) : 현재 테이블인 도서의 열
  - references 출판사 (번호) : 참조 대상인 출판사의 열
  - constraint fk_도서_출판사 : 외래키 제약조건의 이름
```sql
[외래키 삭제]

alter table 도서
drop foreign key fk_도서_출판사;
```
- 외래키를 삭제할 때는 출판사번호 라는 열 이름 대신, 위에서 붙인 제약조건을 이름을 씀
```text
[시험 포인트]

기본키는 테이블당 하나라 [drop primary key]로 지정
외래키는 여러 개일 수 있어서 [drop foreign key 제약조건이름]으로 대상을 지정
```

### 데이터 무결성 제약조건 추가, 삭제
- 데이터 무결성 제약조건 : CHECK
  - CHECK : 도메인 무결성 (예시 : 가격은 0이상)
```sql
[CHECK 제약조건 추가]

alter table 도서
add constraint chk_price check (가격 >= 0);
```
  - constraint chk_price : 제약조건에 붙이는 이름
  - check (가격 >= 0) : 지켜야 할 조건, 0원은 가능하고 -1000원은 불가능
  - null도 막으려면 가격 열에 not null을 따로 지정해야 함
```sql
[CHECK 제약조건 삭제]

alter table 도서
drop constraint chk_price;
```
  - 제약조건을 삭제할 때는 가격이라는 열 이름 대신 chk_price라는 제약조건 이름을 씀

### 열 정의 변경
- MODIFY, CHANGE
  - MODIFY : 이름을 유지하면서 열 정의를 바꿈
  - CHANGE : 기존 이름과 새 이름을 써서 열 이름과 정의를 함께 지정
```sql
[MODIFY 열 정의 변경]

alter table 도서
modify 제목 varchar(50);
```
  - varchar(50)은 새 열 정
```sql
[CHANGE 열 이름과 정의 변경]

alter table 도서
change 제목 도서명 varchar(50);
```
  - 이 예제에서 제목은 기존 이름
  - 도서명은 새 이름
  - varchar(50)은 새 열 정의

### 열 정의와 기본값 변경
- MODIFY와 CHANGE 실습
  - 위에서 구입일자를 [DATETIME DEFAULT '2009-11-01']로 추가했음
  - 이제 이 열을 [DATE]로 바꿔보자
```sql
[MODIFY 실습]

alter table 도서
modify 구입일자 date;
```
- 이 명령을 실행하면 두 가지가 바뀜
  - 1. 자료형이 [datetime]에서 [date]로 바뀜 : 기존 값이 [2009-11-01 14:30:00]이라면 날짜만 남아서 [2009-11-01]이 됨
  - 2. 기존에 지정한 기본값이 빠짐 : 새 열 정의가 [date]뿐이고 [default '2009-11-01']을 다시 적지 않았기 때문임
```sql
[CHANGE 실습]

alter table 도서
change 번호 도서코드 int not null;
```
  - [번호]를 [도서코드]로 바꿈, 새 열 정의로 [int not null]을 지정
  - [default]처럼 열 정의에 포함되는 속성은 유지하려면 다시 적어야 함
    - [primary key], [unique] 같은 인덱스 관련 설정은 유지됨
```sql
[기본값만 변경]

alter table 도서
alter 구입일자 set default '2009-10-10';
```
  - 자료형은 [date] 그대로 두고 기본값만 바꾸고 싶다면 이렇게 씀
  - 이제 새 도서를 넣을 때 [구입일자]를 생략하면 [2009-10-10]이 들어감
  - 이미 저장된 날짜들은 그대로
```sql
[기본값만 삭제]

alter table 도서
alter 구입일자 drop default;
```
  - 기본값 설정을 지울 때는 [drop default]를 씀
```sql
[시험 포인트]

[MODIFY]에서 [DEFAULT]를 생략하면 기존에 지정한 기본값이 빠지고,
[ALTER ... SET DEFAULT]는 기본값만 바꿈
```

### 이름 변경과 테이블 제거
- 테이블 이름과 열 이름 바꾸기
```sql
[테이블 이름 변경]

alter table 도서 rename to book;
```
  - 테이블 이름을 [도서]에서 [book]으로 바꾸려면 [rename to]를 씀
```sql
[열 이름 변경]

alter table book rename column 번호 to 도서코드;
```
  - 열 이름을 [번호]에서 [도서코드]로 바꾸려면 [rename column]을 씀
  - 위 코드는 테이블 이름을 [book]으로 바꾼 뒤에 실행하는 예제
  - [change]로도 열 이름을 바꿀 수 있음, [rename column]은 이전 이름과 새 이름만 쓰고, [change]는 새 열 정의까지 써야 함
```sql
[테이블 제거]

drop table if exists book;
```
  - [drop table]은 테이블의 구조와 안에 저장된 데이터 전부를 삭제
  - [if exists]를 붙이면 대상 테이블이 없어도 오류 없이 넘어감
```text
[MySQL vs Oracle]

MySQL : drop table if exists book [ restrict | cascade];
- MySQL에서는 restrict, cascade는 아무 효과 없음(호환을 위해 문법만 허용)
  다른 테이블이 외래키로 참조 중이면 해당 외래키를 먼저 제거할 수 있음            

Oracle : drop table book [cascade constraints];
- Oracle에서는 cascade constrations를 붙이면 삭제 대상 테이블을 참조하는 외래키 제약조건도 함께 삭제함
```

### 데이터베이스 제거
- DROP DATABASE
```sql
[DB 제거]

drop database if exists practice;
```
- 
| 명령어 | 삭제 범위 |
|--------|-----------|
| drop table 도서; | [도서]테이블의 구조와 데이터 |
| drop database practice; | [practice] 데이터베이스와 그 안의 모든 테이블 및 데이터 |

### 데이터 삽입
- INSERT INTO : 테이블에 새 행(튜플)을 추가하는 DML 명령어
```sql
[데이터 삽입]

insert into 도서 (번호, 제목)
values (101, '데이터구조');
```
  - [values]의 값은 앞에 적은 열 순서대로 들어감
- 
| 열 | 들어가는 값 |
|----|-------------|
| 번호 | 101 |
| 제목 | '데이터구조' |
| 가격 | NULL |
  - 이 예제에서 [가격]은 [가격 int]로 정의돼 있어서 생략하면 [null]이 들어감
  - [default]가 지정된 열을 생략하면 해당 기본값이 적용

### 데이터 삭제
- DELETE, TRUNCATE
```sql
[모든 행 삭제]

delete from 도서;
```
  - [where]가 없으니까 도서 테이블의 모든 행을 삭제
  - 실행 결과에서 삭제된 행 개수를 확인 가능
```sql
[삭제된 행 개수 리턴]

truncate table 도서;
```
  - 모든 행을 비우고 테이블 구조는 남김
  - 삭제된 행의 개수가 필요 없을 때 [truncate]가 더 빠르다고 설명
```sql
[조건에 맞는 행만 삭제]

delete from 도서
where 번호 = 101;
```
  - [where]에 해당하는 행만 삭제되니까, [delete]를 쓸 때는 [where] 유무가 삭제 범위를 결정
- 
| 명령어 | 삭제 범위 |
|--------|-----------|
| delete from 도서 where 번호 = 101 | 조건에 맞는 행 |
| delete from 도서 또는 truncate table 도서 | 모든 행 |
| drop table 도서 | 모든 행과 테이블 구조 |

### 데이터 삽입 예제
```sql
[한 문장에 한 행씩 삽입]

insert into 도서 (번호, 제목, 가격)
   values (101, '데이터구조', 15000);
insert into 도서 (번호, 제목, 가격)
   values (102, '자바', 20000);
insert into 도서 (번호, 제목, 가격)
   values (103, 'C프로그래밍', 20000);
insert into 도서 (번호, 제목, 가격)
   values (104, '확률통계', 13000);
```
  - [insert into]문을 네 번 써서 도서 네 권을 넣음
  - [values] 뒤의 괄호 한 묶음이 도서 한권, 즉 행 하나
```sql
[한 문장에 여러 행 한번에 삽입]

insert into 도서 (번호, 제목, 가격)
   values
    (101, '데이터구조', 15000),
    (102, '자바', 20000),
    (103, 'C프로그래밍', 20000),
    (104, '확률통계', 13000);
```
  - 같은 네 권을 MySQL에서는 이렇게 한 문장으로 넣을 수 있음
  - [values]는 한 번만 쓰고, 행과 행 사이는 쉼표, 마지막 행 뒤에는 세미콜론을 씀
  - 각 괄호 안의 값은 앞에 적은 [번호 → 제목 → 가격] 순서에 맞추면 됨

### 데이터 검색
- 폐쇄 시스템(closed system)
  - 테이블 처리 결과가 또 다시 테이블이 되는 시스템
```sql
[예시]

select 제목, 가격
from 도서
where 가격 >= 15000;
```
- 
| 제목 | 가격 |
|------|------|
| 데이터구조 | 15000 |
| 자바 | 20000 |
| C프로그래밍 | 20000 |
  - 이 결과도 행과 열로 이루어진 테이블 형태
  - 따라서, 이 결과를 받아서 제목만 한 번 더 뽑는 쿼리를 만들 수 있음
```sql
[예시]

select 제목
from (
   select 제목, 가격
   from 도서
   where 가격 >= 15000
) as 검색결과;
```
  - 중첩 질의문(nested query)을 구성할 수 있는 이론적 기초
    - 중첩 질의 : 괄호 안의 [select] 결과를 바깥 [select]가 입력으로 사용
```text
7장 관계대수에서 σ로 행을 고른 뒤 π로 열을 골랐던 것과 같은 원리
앞 연산의 결과도 릴레이션이어서 다음 연산에 넣을 수 있는 것이 폐쇄성
```

### SQL의 테이블
- SQL과 이론적 관계 모델은 차이가 있음
- 기본키를 반드시 가져야하는 것은 아님
- 한 테이블 내에 똑같은 행 중복 가능
- 이론상 SQL의 테이블은 튜플의 집합이 아님
- 같은 원소의 중복을 허용하는 다중 집합(multiset) 또는 백(bag)

### 데이터 검색 : 테이블의 중복과 열 별칭
- 간략화된 기본 형식
```sql
[데이터 검색 기본 형식]

select 가격 from 도서;
```
  - 검색 결과에 중복이 나올 수 있음

- 열 이름에 별칭(alias) 사용
```sql
[별칭 붙이기]

select 제목, 가격 - 500 as 할인가
from 도서;
```
  - [가격 - 500] : 계산한 결과에 [할인가]라는 열 이름을 붙이는 것
  - 예를 들어 [자바]의 원래 가격이 [2000]원이면 조회 결과에 [19500]이 표시됨, 저장된 [가격]은 그대로임
  - [as]는 생략할 수 있음
    - MySQL에서는 [order by 할인가], [group by 할인가], [having 할인가 >= 15000]처럼 별칭을 쓸 수 있음
    - [where]에서 조건을 걸 때는 [할인가] 대신 [가격 - 500]을 써야 함
    - [where]로 행을 거르는 단계에서는 [select]에서 붙인 별칭을 아직 사용할 수 없음

### 데이터 검색 : 중복 제거와 정렬
- ALL, DISTINCT
```sql
[ALL, DISTINCT 예시]

select 가격 from 도서            -- 20000이 두 번 나옴
select distinct 가격 from 도서;  -- 20000이 한 번 나옴
```
  - [select]는 기본값이 [all]이라 두 행의 가격이 모두 나옴
  - [distinct]는 조회 결과의 중복을 제거
    - [select] 바로 뒤에 한 번만 쓰고, 조회한 열의 조합 전체가 같아야 중복으로 봄
```sql
[DISTINCT 예시]

select distinct 제목, 가격 from 도서;
```
  - [자바, 2000]과 [C프로그래밍, 20000]은 제목이 달라서 둘 다 나옴
- ORDER BY
  - [asc]는 오름차순 : 가격 낮은 것부터 보여줌
  - [desc]는 내림차순 : 가격이 높은 것부터 보여줌
  - 방향을 생략 : 기본값이 [asc]
```sql
[ORDER BY 예시]

select * from 도서
order by 가격 desc, 번호 asc;
```
  - 먼저 가격이 높은 순으로 정렬하고, 가격이 같은 행끼리만 번호가 작은 순으로 정렬
  - [자바(102번) → C프로그래밍(103번) → 데이터구조(101번) → 확률통계(104번)] 순서

### 데이터 검색 : LIMIT, WHERE
- LIMIT으로 조회 건수 지정
```sql
[LIMIT 예시]

select * from 도서
order by 가격
limit 3;
```
  - [order by 가격]으로 가격이 낮은 순서대로 정렬한 뒤, 앞에서 최대 3행을 가져옴
```sql
[LIMIT 예시2]

select * from 도서
order by 가격
limit 3, 2;
```
  - [limit 3, 2]는 앞의 3행을 건너뛰고 최대 2행을 가져오라는 뜻
  - 즉, 4번째 행부터 가져옴
    - 도서 데이터는 현재 총 4행이라 이 예제에서는 1행만 나옴
   
- WHERE로 조건에 맞는 행 조회
- 
| 조건 | 조회되는 행 |
|------|-------------|
| WHERE 번호 = 100 | 데이터에 100번이 없어서 0행 |
| WHERE 제목 = '확률통계' | 제목이 정확히 [확률통계]인 행 |
| WHERE 가격 > 13000 | 13,000원을 초과하는 도서 3행 |
```sql
[WHERE 예시]

select * from 도서
where 가격 > 13000
order by 제목;
```
  - 이 문장은 [where]로 조건에 맞는 행을 고르고, [order by]로 남은 행을 정렬
    - 여기에 [limit]까지 붙이면 정렬된 결과에서 지정한 범위만 가져옴
```text
[시험 포인트]

LIMIT 3, 2에서 앞의 숫자는 건너뛸 행 수, 뒤의 숫자는 가져올 최대 행 수
```

### 연산자
- 
| 종류 | 연산자 |	뜻 |
|------|--------|----|
| 산술 |	+, -, *, /, % | 더하기, 빼기, 곱하기, 나누기, 나머지 |
| 논리 | AND, OR, NOT | 둘 다 만족, 하나 이상 만족, 조건을 반대로 |
| 비교 | =, <, <=, >, >=, <>, != | 값 비교. <>와 !=는 둘 다 ‘같지 않다’는 뜻 |
  - &&, ||, !는 MySQL 기본 설정에서 각각 AND, OR, NOT에 대응
- BETWEEN ~ AND
```sql
[BETWEEN ~ AND 예시]

select * from 도서
where 가격 between 15000 and 20000;
```
  - [between]은 양쪽 끝값을 포함
  - [가격 >= 15000 and 가격 <= 20000]과 같은 조건이라, 예제의 15,000원짜리 [데이터구조]와 20,000원짜리 [자바], [C프로그래밍]이 모두 나옴
- NULL
  - IS NULL, IS NOT NULL
- IN
  - IN, NOT IN
```sql
[NULL 예시]

select * from 도서
where 가격 is not null;
```
  - [is not null]은 가격이 입력된 행을, [is null]은 가격이 [null]인 행을 찾음
  - [null] 여부는 [is null]로 검사, [가격 = null]로는 해당 행을 찾을 수 없음
```sql
[IN 예시]

select * from 도서
where 가격 in (13000, 15000);
```
  - [in]은 목록에 있는 값 중 하나와 일치하는지 검사
  - 위 조건은 [가격 = 13000 OR 가격 = 15000]과 같아서 [확률통계]와 [데이터구조]가 나옴
  - [not in]은 목록에 없는 값을 찾을 때 씀
```text
[시험 포인트]

BETWEEN 13000 AND 15000은 그 사이의 범위, IN (13000, 15000)은 나열된 두 값을 검사한다는 것
```

### LIKE와 함수 기본 형식
- LIKE로 문자열 패턴 검색
- 
