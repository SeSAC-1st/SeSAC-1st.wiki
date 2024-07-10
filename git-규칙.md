- commit 메세지 규칙  

  prefix | 의미  
  -- | --
  Feat: | 새로운 기능 추가
  Fix: | 버그 수정 또는 오타 수정
  Design: | CSS 등 사용자 UI 디자인 변경
  Comment: | 필요한 주석 추가 및 변경
  Add: | Feat 이외의 코드 or 라이브러리 or View, Activity 추가  
  Init: | 브랜치 생성  
  Refactor: | 코드의 기능을 변경 x, 파일 위치 변경
  PR: | pull request시 사용  

- branch 생성 : 기능 별로 브랜치 구분(ex. B-Register, F-Post)
- 개발 전에 각자 B-dev/F-dev 브랜치에서 pull 받고 시작, 각자 개발 후  각자 브랜치에 push
- 하루 마지막 회의 때  B-dev/F-dev 브랜치에  pull request 생성하고 merge까지 진행
- 테스트 날짜에 main branch 에 나머지 branch 를 merge해 테스트 진행
- main branch에 merge할 때는 다 함께 진행하며 conflict 발생 시 즉시 해결
- conflict 발생 시 conflict 를 핸들링 후 다시 push 진행  


