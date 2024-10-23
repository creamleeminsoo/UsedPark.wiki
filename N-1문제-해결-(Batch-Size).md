# 👀 N+1문제 Troubleshooting(Batch Size)

## 개요

JPA를 사용할 때 자주 발생하는 **N+1** 문제와 그 해결 방법에 대해 설명합니다.

**JPA**는 객체 지향 프로그래밍(OOP)과 데이터베이스 간의 불일치 문제를 해소하고,

복잡한 SQL 쿼리를 작성할 필요 없이 데이터를 쉽게 다룰 수 있게 도와줍니다. 또한, **PSA**를 통해 

특정 DBMS에 종속되지 않고 다양한 데이터베이스와 호환이 가능해 유지보수성도 뛰어납니다.

그러나 이러한 장점에도 불구하고, **N+1** 문제라는 성능 저하 문제가 발생할 수 있습니다. 

**N+1** 문제는 연관된 데이터를 조회할 때 원하지 않는 다수의 추가 쿼리가 발생하는 현상을 말합니다. 

쿼리의 횟수가 많아질수록 성능이 저하되고, DB에 대한 비용이 증가하는 문제가 있습니다.

## :zap: 고민

### :closed_book: 지연로딩 일떄 N+1문제

**JPA**에서는 연관된 데이터를 필요할 때만 조회하는 **지연 로딩(Lazy Loading)** 기능을 제공합니다.

지연 로딩을 사용하면 연관된 **엔티티**는 **프록시** 객체로 초기화되며, 

실제로 필요할 때 **DB**에서 데이터를 조회하여 **프록시** 객체를 실제 **엔티티**로 변환합니다.

그러나 이때 **N+1 문제**가 발생할 수 있습니다.

게시판 `Board`와 게시글`Post`가 지연로딩이고 1개의 `Board`에 10개의 `Post` 가 있을때 

`Board`에서 `Post`를 조회할때

```sql
select * from post where board_id = ?
``` 
이 쿼리가 10번이 발생되었습니다. 만약 1억개의 `Post`가있을시 1억개의 쿼리가 추가적으로 발생해

큰 문제점이라 판단했습니다

```sql
select * from post where board_id in (?, ?, ? ) 
```
그래서 지연로딩일떄 `in`절을 이용해 한번에 조회할수있는 BatchSize를 사용했습니다.


```java
spring.jpa.properties.hibernate.default_batch_fetch_size: 200
```
application.yml에 추가하면 전역적으로 모든 지연로딩 인 상황에서

**hibernate**가 `in`절을 사용해 한번에 조회할수 있게되었습니다.

## :love_letter: 지연로딩이 아닌경우에도 BatchSize 사용

그런데 지연로딩 뿐 만 아니라 즉시로딩일떄 일대다 관계가 여러개있으면 

BatchSize를 사용해야 하는 경우도 생겼습니다.

**1, 글과 댓글 좋아요를 한번에 FetchJoin으로 조회하는경우**

예)글 1개의 댓글이 3개있고 좋아요가 3개있는 경우 교차곱이 발생해 총 9개의 레코드가 발생

이렇게 일대다 관계가 2개이상일시 결과데이터를 해석하기 어려워서 문제가 생겼습니다.

이럴때 **글과 댓글을 FetchJoin으로 즉시로딩 하고** 좋아요는 **BatchSize** 를 사용해서

N+1 문제를 해결할수있도록 설계하였습니다. 

**2, 페이징을 사용하는경우**

페이징 처리에서도 Fetch Join을 사용하면 마찬가지로 교차곱 문제가 발생할 수 있습니다.

이는 데이터를 조회할 때 중복된 레코드로 인해 페이징의 정확성이 떨어지는 문제를 일으킵니다.

이 경우에도 BatchSize를 사용하여 N+1 문제를 해결하도록 설계 하였습니다.

## :closed_book: 결과

쿼리 횟수를 확인하기위해 `Hibernate Statistics` 를 사용해 테스트를 진행하였습니다.

**좋아요 12개 글 10 개 글쓴이가 3명인 1번 게시판을 조회하는경우**

### N+1 문제 해결전
![batchSize 적용전](https://github.com/user-attachments/assets/07bd1fec-7afe-4155-9ebe-ffe85d9e5f58)

### N+1 문제 해결후(Batch Size)
![batchSize 적용후](https://github.com/user-attachments/assets/f47f5e28-c18c-4136-bd80-3e5ac1ad64fd)

### N+1 해결후 쿼리

![쿼리 변경](https://github.com/user-attachments/assets/3bc6821e-3481-4cc7-8a7a-dfc16da98cf8)

16개의 쿼리에서 4개의 쿼리로 줄이고 

의도한대로 `in`절을 통해 한번에 조회하도록 쿼리가 변환되는걸 확인했습니다. 

## 100명이 동시에 1번 게시판에 접근했을떄 성능테스트

`JMeter`를 이용해 총 100개의 쓰레드가 동시에 접근했을때

N+1문제 해결전과 후의 응답시간 처리량등의 차이를 확인하기 위해 테스트를 진행해봤습니다.

### 결과

**N+1문제 해결전**

![n+1문제 개선전 100명 테스트](https://github.com/user-attachments/assets/06ffc873-9922-4a74-97ab-c5a630ca1b50)

![적용전 성능테스트 2](https://github.com/user-attachments/assets/6656be8a-0db4-4e56-88c7-dc491f4b2a0d)

**N+1문제 해결후**

![적용후 100명](https://github.com/user-attachments/assets/290bd795-621d-4db0-b5ca-b5e1b4c0addd)


![적용후 성능테스트](https://github.com/user-attachments/assets/3e63649a-5352-4c31-bc6c-b8905cb242b8)

- N+1 문제를 해결한 후, 성능 지표에서 다음과 같은 개선이 있었습니다
  - 평균응답시간 52.5% 향상
  - 처리량 약 28.5% 향상
  - 수신 및 전송속도 123.3%향상 

그리고 특히 100명이 동시에 접근할때 N+1문제 개선전 1283개의 쿼리에서

N+1문제를 해결한후 195개의 쿼리만 사용해 1100개의 쿼리를 더 적게 사용 하게 되었습니다

