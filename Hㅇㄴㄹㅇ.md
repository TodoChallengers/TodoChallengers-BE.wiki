## 코드 컨벤션
* 낙타 표기법(Camel Case)를 따른다.
* 클래스명은 대문자로 시작한다.
* 변수와 메서드는 소문자로 시작한다.
* 클래스명과 변수명은 주로 명사, 메서드명은 주로 동사를 사용한다.
* 클래스 이름 예 : Rectangle, LaundryList, StudentDirectory
* 변수 이름 예 : firstName, description, mediaController
* 메서드 이름 예 : getFirstName(), cancelOrder(), isDeleted()
* 들여쓰기가 3번 이상인 메서드의 경우 메서드를 분리하는 방법을 찾는다.
* 메서드 라인이 20줄을 넘어가는 경우 메서드를 분리한다.
* else는 사용을 지양하며, if절에서 값을 바로 return해서 메소드를 종료하는 것을 권장한다.

## 커밋 컨벤션
* #이슈번호/타입 "커밋 메시지 내용"으로 커밋 메시지를 작성한다. (예: #5/feat 커밋 메시지 내용)
* 아래의 타입을 사용한다. 아래의 타입에 속하지 않는 작업의 경우 적절히 판단해서 작성한다.
* feat: 새로운 기능 구현
* fix: 버그 및 에러 수정
* refactor: 버그를 수정하거나 기능을 추가하지 않는 코드 변경, 리팩토링
* style: 코드 의미에 영향을 주지 않는 변경사항 ( white space, formatting, colons )

## 패키지 구조
* 패키지는 관심사별로 나눌 수 있으며, 하위 구조는 아래와 같아야 한다.
```bash
- name
    ├── entity
    ├── repository
    └── service
    └── controller
    └── config
    └── exception
    └── etc (기타 필요할 경우 추가)
``` 

## 기본 개발 사이클
1. 이슈 개방
- #이슈번호/타입 "이슈 내용" 
- Assignee, Label을 필수로 지정한다.
2. 개발
- #이슈번호/타입 이름으로 브랜치를 생성한다.
- 코드 컨벤션, 커밋 컨벤션에 맞게 개발을 진행한다.
3. Pull Request
- #이슈번호/타입 "PR 내용"
- 적어도 한 명의 Approve가 있어야 Merge할 수 있다.