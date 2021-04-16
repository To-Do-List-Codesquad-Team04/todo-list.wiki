💁‍♀️백엔드반의 [Starve, Bibi]가 담당했습니다.

# BE 기능 구현
👭기본 CRUD 기능 중심으로 구현했습니다.
> 💻[배포 링크](http://13.125.136.48:8080/cards)

> 👩‍💻[프로젝트 저장소 링크](https://github.com/To-Do-List-Codesquad-Team04/todo-list/tree/mysqlConnect)

## TodoList 설계

### domain
#### Card
- 주요 프로퍼티 : `Long id`, `String title`, `String contents`, `LocalDateTime datetime`, `Status status`
#### enum Status
- Card의 내부 클래스
  - `deleted`, `todo`, `doing`, `done`
### Dto
#### CardDto
- DB에 데이터를 넣고 뺄 때 사용하기 위해 DTO 생성
#### CardList
- API에서 객체로 반환하기 위해 별도의 클래스로 리스트를 생성
### controller
#### CardController
- CRUD 구현을 위한 GET, POST, PUT, DELETE 맵핑
- 실제 로직은 CardService로 분리
### service
#### CardService
- CRUD 로직 구현
- 생성된 CardRepository를 주입받아 사용
### repository
#### CardRepository
- `CrudRepository<Card, Long>`을 extend
- Read 메서드는 쿼리문을 이용해 DB에서 직접 조회
```java
@Query("select * from card c where not c.status = 'DELETED'")
    List<Card> findByStatusIsNotDeleted();
```


## DB 설계
- MySQL에 `todoList` 데이터베이스, `CARD` 테이블로 구현했습니다.
- DB 테이블 예시 이미지  
![image](https://user-images.githubusercontent.com/67407678/114841383-bb113880-9e12-11eb-9b7a-6116eebb0216.png)
