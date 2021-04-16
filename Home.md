# TODO 리스트 서비스 개발🏠

코드스쿼드 팀 프로젝트 1차 미션 Todo List의 4번 팀입니다.

📱 iOS : 쏭, YJ  
💻 BE : Bibi, Starve

❓ 무엇을 의도했나요?
- 📱 iOS : BE에서 만들어주신 API를 최대한 반영해서 화면에서 보여주기
- 💻 BE : 투두리스트의 기본 기능이 오류 없이 잘 동작하는 서버 제공하기

❓ 어떤 것을 만들었나요?
- 📱 iOS 
  - 3가지 컬럼이 있는 TODO 리스트
  - 자세한 사항은 [iOS 기능구현 Wiki](https://github.com/To-Do-List-Codesquad-Team04/todo-list/wiki/(iOS)-기능-구현) 참고
- 💻 BE 
  - Spring Boot, Todo Card의 CRUD 기능을 하는 스프링 애플리케이션
  - MySQL, Todo Card를 저장하는 데이터베이스
  - AWS EC2 (Linux Ubuntu), 스프링 애플리케이션(`.jar`)과 데이터베이스의 배포 서버

❗ 기술적인 도전
- 💻 BE Bibi
  - 사실 저는 주어진 요구사항대로 구현하는 것 만으로도 약간 벅찼습니다😅 그래서 도전을 하기보다는 주어진 기본 기능이라도 잘 만들어 보자는 마음으로 미션을 진행했던 것 같습니다. 
- 📱 iOS 쏭
  - 테이블뷰 드래그앤드랍: 처음 접해보는 데다 자료가 많지는 않아 구현에 어려움을 느꼈습니다. 같이 모각코를 하는 크리 도움으로 그래도 구현에 성공할 수 있었습니다🥳
  - API 반영: 공개 API는 몇번 가져다 사용해본 적이 있는데 이렇게 프로젝트를 위해 새로 만들어진 API를 붙이는 것은 처음이라 어려움을 많이 느꼈습니다. 모델 부분과 직접적인 연관이 있기에 API가 수정되면서 모델도 바꾸고 그러다 보니 코드 구조가 깔끔하지 않은 것 같습니다.

🏋️‍♂️ 힘들었지만 극복했던 에피소드
- 💻 BE Bibi
  - 구현해야 할 기능은 많은데 방법은 모를 때. 개인 미션일 때는 좀(사실 많이) 느려도 차근차근 방법을 찾으면 됐지만, 팀 프로젝트는 '내가 못 해서 Starve와 iOS 분들께 폐가 된다'는 심리적 압박감을 견디는 것이 사실 가장 힘들었습니다. 하지만 프로젝트의 일정 부분을 맡아서 진행하면서 성취감도 느끼고, 문제해결사 Starve(👍) 그리고 늘 격려해 주시는 쏭(👍) 덕분에 잘 극복한 것 같습니다😄👍
- 📱 iOS 쏭
  - 원인을 모르는 에러 디버깅. 팀 프로젝트라 iOS측에 원인이 있는지, BE측에 원인이 있는지 불분명해 디버깅이 더 어려웠던 것 같습니다. 특히 데모 전날 저녁 발생한 문제는 시간이 촉박해 얼른 해결해야 하는데, BE가 아닌 iOS에서만 나타나는 문제라 더 해결이 어려웠습니다. 다른 팀 같은 조원분들도 디버깅에 동참해 주셔서 다행히 빠르게 해결되었습니다. 모두 감사합니다🙏

🥇 가장 잘 한 일
- 💻 BE Bibi
  - 싸우지 않고 둥글게 다 같이 협업을 잘 해낸 점. Starve, 쏭과 함께 매콤한 식사 한 번 할 수 있었던 점🍜
- 📱 iOS 쏭
  - 팀원 간에 소통이 잘 되었고, 협업이 원만했던 것이 가장 잘 한 것 같습니다!

## 구현 사항
* [iOS feature](https://github.com/To-Do-List-Codesquad-Team04/todo-list/wiki/(iOS)-기능-구현)
* [BE feature](https://github.com/To-Do-List-Codesquad-Team04/todo-list/wiki/(BE)-%EA%B8%B0%EB%8A%A5-%EA%B5%AC%ED%98%84)

## API URL convention
- CREATE
  - `POST "/cards"`
- READ
  - `GET "/cards"`
- UPDATE
  - `UPDATE "/cards/{id}"`
- DELETE
  - `DELETE "/cards/{id}"`

