# BE 기능 구현
[Starve, Bibi]
👭기본 CRUD 기능 중심으로 구현했습니다.

[github 저장소 링크](https://github.com/To-Do-List-Codesquad-Team04/todo-list/tree/mysqlConnect)


## TodoList 설계
<controller>

<domain>
Card
- 주요 프로퍼티 : `Long id`, `String title`, `String contents`, `LocalDateTime datetime`, `Status status`
- 내부 클래스 : `enum Status`
  - `deleted`, `todo`, `doing`, `done`



## DB 설계
- MySQL에 todoList 데이터베이스, CARD 테이블로 구현했습니다.