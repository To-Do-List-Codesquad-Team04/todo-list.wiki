# TODO 리스트 서비스 개발🏠

코드스쿼드 팀 프로젝트 1차 미션 Todo List의 4번 팀입니다.

📱 iOS : 쏭, YJ  
💻 BE : Bibi, Starve

## ❓ 무엇을 의도했나요?
- 📱 iOS : BE에서 만들어주신 API를 최대한 반영해서 화면에 보여주기
- 💻 BE : 투두리스트의 기본 기능이 오류 없이 잘 동작하는 서버 제공하기

## ❓ 어떤 것을 만들었나요?
- 📱 iOS 
  - 3가지 컬럼이 있는 TODO 리스트 (카드 등록, 삭제, 이동 등)
  - 자세한 사항은 [iOS 기능구현 Wiki](https://github.com/To-Do-List-Codesquad-Team04/todo-list/wiki/(iOS)-기능-구현) 참고
- 💻 BE 
  - Spring Boot, Todo Card의 CRUD 기능을 하는 스프링 애플리케이션
  - MySQL, Todo Card를 저장하는 데이터베이스
  - AWS EC2 (Linux Ubuntu), 스프링 애플리케이션(`.jar`)과 데이터베이스의 배포 서버

## ❗ 기술적인 도전
- 💻 BE Bibi
  - 사실 저는 주어진 요구사항대로 구현하는 것 만으로도 약간 벅찼습니다😅 그래서 도전을 하기보다는 주어진 기본 기능이라도 잘 만들어 보자는 마음으로 미션을 진행했던 것 같습니다. 
- 💻 BE Starve
  - 매 기능들이 익숙치 않았기 때문에, 모든것이 도전이었지만, 그 중 제일 어려움을 느꼈던 것은 API 구현이 아닐까 싶습니다. 이전에 Spring을 사용 해본것과 다른 느낌의 API제작이었기에 어떻게 해야 데이터를 잘 넘길 수 있을지 고민했고, 뭐가 더 나은지 비교하며 겨우 입문하여 완성할 수 있었던 것 같습니다. 
- 📱 iOS 쏭
  - 테이블뷰 드래그앤드랍: 같이 모각코를 하는 크리 도움으로 좋은 참고 예제를 많이 구해 구현에 성공할 수 있었습니다🥳
  - API 반영: 이렇게 프로젝트를 위해 새로 만들어진 API를 붙이는 것은 처음이라 어려움을 많이 느꼈습니다. 처음 API 구조를 짤 때부터 적극적으로 의사소통해야 그 내용이 모델에도 반영될 수 있음을 알게 되었습니다.

## 🏋️‍♂️ 힘들었지만 극복했던 에피소드
- 💻 BE Bibi
  - 구현해야 할 기능은 많은데 방법은 모를 때. 개인 미션일 때는 좀(사실 많이) 느려도 차근차근 방법을 찾으면 됐지만, 팀 프로젝트는 '내가 못 해서 Starve와 iOS 분들께 폐가 된다'는 심리적 압박감을 견디는 것이 사실 가장 힘들었습니다. 하지만 프로젝트의 일정 부분을 맡아서 진행하면서 성취감도 느끼고, 문제해결사 Starve(👍) 그리고 늘 격려해 주시는 쏭(👍) 덕분에 잘 극복한 것 같습니다😄👍
- 💻 BE Starve
  - 현재의 지식으로 해결 할 수 없는 에러를 해결할 때가 제일 힘들었던 것 같습니다. 검색을 해도 키워드가 잘못되었는지 잘 안나오는 것들이 많아, 계속 비교 하고 시도하며 해결하는 과정이 계속되다 보니 신체적으로 좀 지쳤지만, 좋은 팀원분들과 함께 으쌰으쌰 하며 코딩을 하니, 혼자할 때보다는 정신적으로 더 힘차게 해결할 수 있었던 것 같습니다. 👍
- 📱 iOS 쏭
  - 원인을 모르는 에러가 날때🥲 BE와 iOS가 함께하는 팀 프로젝트라 iOS측에 원인이 있는지, BE측에 원인이 있는지 불분명해 디버깅이 더 어려웠던 것 같습니다. 특히 데모 전 발생한 문제는 시간이 촉박해 얼른 해결해야 하는데, BE에서 테스트볼 때는 문제가 없고 시뮬레이터에서만 문제가 나타나 원인 찾기가 더 어려웠습니다. 다행히 함께 모각코를 하는 다른 팀분들도 디버깅에 동참해 주셔서 빠르게 해결되었습니다. 모두 감사합니다🙏

## 🥇 가장 잘 한 일
- 💻 BE Bibi
  - 싸우지 않고 둥글게 다 같이 협업을 잘 해낸 점. Starve, 쏭과 함께 매콤한 식사 한 번 할 수 있었던 점🍜
- 💻 BE Starve
  - 마지막까지 소통을 열심히 하고 협업에 힘냈던 점!
- 📱 iOS 쏭
  - 팀원 간에 소통이 잘되어 협업이 원만했던 점! (개인적으로는 처음 써보는 Github project나 wiki를 시도해본 점!)

## 구현 사항 설명
* [iOS feature](https://github.com/To-Do-List-Codesquad-Team04/todo-list/wiki/(iOS)-기능-구현)
* [BE feature](https://github.com/To-Do-List-Codesquad-Team04/todo-list/wiki/(BE)-%EA%B8%B0%EB%8A%A5-%EA%B5%AC%ED%98%84)

## API URL convention
- CREATE
  - `POST "/cards"`
- READ
  - `GET "/cards"`
    ```JSON
    {
todo: [
{
id: 57,
title: "리드미 작성",
contents: "위키 내용 링크로 반영",
status: "todo",
dateTime: "2021-04-16T05:23:06"
},
{
id: 59,
title: "데모 준비",
contents: "비비, 스타브와 이야기",
status: "todo",
dateTime: "2021-04-16T07:44:00"
}
],
doing: [
{
id: 54,
title: "GitHub 공부하기",
contents: "add, commit, push, merge",
status: "doing",
dateTime: "2021-04-16T05:20:29"
}
],
done: [
{
id: 53,
title: "블로그에 포스팅할 것",
contents: "input 태그 실습하기",
status: "done",
dateTime: "2021-04-16T05:19:26"
}
]
}
```
- UPDATE
  - `UPDATE "/cards/{id}"`
- DELETE
  - `DELETE "/cards/{id}"`

