# SOPT 36기 JPA 스터디

회원, 주문, 상품을 관계형 데이터베이스에 매핑하며 JPA의 엔티티 관계와 트랜잭션을 공부하는 예제입니다. [SOPT 스터디 저장소](https://github.com/SOPT-all/36-STUDY-SERVER-JPA)의 개인 포크입니다.

## 코드에서 보는 내용

- [Member](src/main/java/jpabook/domain/Member.java)와 [Order](src/main/java/jpabook/domain/Order.java)는 다대일 관계입니다.
- [OrderItem](src/main/java/jpabook/domain/OrderItem.java)은 주문과 상품을 연결하고 주문 당시 가격과 수량을 기록합니다.
- [JpaMain](src/main/java/jpabook/JpaMain.java)은 EntityManager를 열고 트랜잭션을 시작·종료하는 예제입니다.

## 빌드와 실습

Java 21과 Maven으로 컴파일 상태를 확인할 수 있습니다.

```sh
mvn compile
```

현재 포크는 [`Item.java`](src/main/java/jpabook/domain/Item.java)의 `@Column` 선언에서 컴파일이 멈춥니다. DB 연결 예제도 [`JpaMain.java`](src/main/java/jpabook/JpaMain.java)와 [`persistence.xml`](src/main/resources/META-INF/persistence.xml)의 영속성 유닛 이름이 서로 달라 추가 수정이 필요합니다. H2를 연결할 경우 스키마 설정이 `create`이므로 기존 데이터가 없는 실습 전용 DB를 사용합니다.

**스택** · Java 21 · Jakarta Persistence · Hibernate · H2 · Maven
