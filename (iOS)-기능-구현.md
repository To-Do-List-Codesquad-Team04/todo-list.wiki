# iOS 기능 구현 사항📱

### [Table of contents]
1. [메인화면](https://github.com/To-Do-List-Codesquad-Team04/todo-list/wiki/(iOS)-기능-구현#1-메인화면)
2. [새로운 카드 등록](https://github.com/To-Do-List-Codesquad-Team04/todo-list/wiki/(iOS)-기능-구현#2-새로운-카드-등록)
3. [카드 삭제](https://github.com/To-Do-List-Codesquad-Team04/todo-list/wiki/(iOS)-기능-구현#3-카드-삭제)
4. [카드 이동 (Drag and Drop)](https://github.com/To-Do-List-Codesquad-Team04/todo-list/wiki/(iOS)-기능-구현#4-카드-이동-drag-and-drop)
5. [카드 깊게 누르기](https://github.com/To-Do-List-Codesquad-Team04/todo-list/wiki/(iOS)-기능-구현#5-카드-깊게-누르기)

## 1. 메인화면
<img src="https://user-images.githubusercontent.com/56751259/114805725-7370b980-9dde-11eb-87b6-494f736dbe3a.png" alt="mainUI" width="796"/>

* 앱을 열면 `해야할 일`, `하고 있는 일`, `완료한 일` 기본 세 가지 컬럼과 리스트(컬럼)에 속한 카드 목록이 보인다.
* 리스트에 속한 카드 개수는 리스트 타이틀 옆 배지를 통해 확인 가능하다.
* 카드는 최신순으로 정렬되어있다. (추후 구현 예정)

## 2. 새로운 카드 등록
![add_new_card](https://user-images.githubusercontent.com/56751259/114819943-3534c380-9df9-11eb-98a3-259d6f911a96.gif)

* 리스트 타이틀 옆 `+` 버튼을 눌러서 새로운 카드를 추가할 수 있는 모달창을 띄운다.
* 텍스트필드를 누르면 키보드가 올라온다. 키보드와 함께 모달창도 함께 올라가기 때문에 키보드가 모달창을 가리지 않는다. (Thanks to Lollo🙏)
* 등록 버튼을 누르면 모달창이 사라지고 등록된 새로운 카드가 리스트 목록 가장 위에 나타난다.
* 배지 카운트가 1 올라간다.
* 텍스트필드를 채워야만 등록 버튼이 활성화된다. (추후 구현 예정)
* 내용 텍스트필드에 입력할 수 있는 글자수는 500자로 제한한다. (추후 구현 예정)

## 3. 카드 삭제
![delete_card](https://user-images.githubusercontent.com/56751259/114820632-40d4ba00-9dfa-11eb-8913-dbc0c6d431c5.gif)

* 카드를 왼쪽으로 스와이프하면 삭제 버튼이 나온다.
* 삭제 버튼을 누르면 카드가 삭제된다.
* 배지 카운트가 1 내려간다.

## 4. 카드 이동 (Drag and Drop)
### 같은 리스트 내 위아래 이동
![move_card_same_table](https://user-images.githubusercontent.com/56751259/114822398-f3a61780-9dfc-11eb-8220-308163f29b54.gif)

### 다른 리스트로 이동
![move_card_different_table](https://user-images.githubusercontent.com/56751259/114823692-d4a88500-9dfe-11eb-8088-5685740d230b.gif)

* (Thanks to Cri🙏)
* 이동하려는 카드를 꾹 누르면 카드가 살짝 커지면서 주변에 음영이 생긴다.
* 카드를 다른 위치로 끌면 살짝 투명해진다.
* 카드가 출발한 위치에는 카드의 잔상(`placeholder`)이 생긴다. 이동이 완료되면 잔상은 사라진다.
* 카드 이동 결과를 반영해 리스트의 배지 카운트 숫자가 변한다.

## 5. 카드 깊게 누르기
* 카드를 꾹 누르면 Context menu가 나타난다.
#### 카드 수정
![edit_card](https://user-images.githubusercontent.com/56751259/114977010-ea32b300-9ec1-11eb-8f3e-f3c8f04be90e.gif)

* Context menu의 수정하기 메뉴를 눌러서 카드를 수정할 수 있는 모달창을 띄운다.
* 모달창의 레이아웃은 모달창 타이틀(카드 수정), 버튼 텍스트(수정)를 제외하면 카드 등록 모달과 동일하다.
* 등록된 카드의 내용이 텍스트필드에 보인다.
* 텍스트필드를 누르면 키보드가 올라온다. 키보드와 함께 모달창도 함께 올라가기 때문에 키보드가 모달창을 가리지 않는다.
* 등록 버튼을 누르면 모달창이 사라지고 수정된 내용이 카드에 반영된다.