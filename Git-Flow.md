# Issue

> [프로젝트](https://github.com/orgs/vivi-trip/projects/1) 에서 이슈를 생성합니다.
> 이슈는 작은 단위로 생성합니다!

### Title
```
{type}/{message}
```

### Description
```md
{피그마 캡쳐 이미지}

> todo
- [ ] 할 일 1
- [ ] 할 일 2
- [ ] 할 일 3
```

### Options
- `Assignees`: 해당 이슈를 작업할 사람입니다.
- `Projects`: 프로젝트 관련 정보입니다.
  - `Priority`: 우선순위, 중요도에 따라 `P0` > `P1` > `P2` 를 적용합니다. 수가 낮을수록 중요도가 높습니다.
  - `Start Date`: 작업을 시작할 날짜입니다.
  - `End Date`: 작업이 완료되거나 종료할 날짜입니다.
- `Development`: **Create a branch** 텍스트 버튼을 이용하여 Branch 를 생성합니다. 아래 Branch 규칙을 따릅니다.

<hr>

# Branch

### Fixed Branch
- `main`: 배포용으로, 기능 개발 및 버그 픽스가 완료된 코드가 Merge 되는 Branch 입니다.
- `dev` (default): 개발용으로, 기준이 되는 Branch 입니다.

### Type for Temporary Branch
`dev` 브랜치로부터 분기되어 개발이 진행되며, 완료 시 `dev` 브랜치로 Rebase 됩니다. Rebase 후 해당 브랜치를 삭제합니다.

- `feat/#{issue_number}`: 새로운 기능 개발
- `style/#{issue_number}`: 코드 포맷팅, 세미콜론 누락, 코드 변경이 없을 때
- `chore/#{issue_number}`: 기타 작업 브랜치, 기타 작업을 위한 브랜치
- `test/#{issue_number}`: 테스트 코드 작성
- `realese/#{issue_number}`: 배포전 최종확인
- `fix/#{issue_number}`: 버그 수정
- `refactor/#{issue_number}`: 리팩토링
- `comment/#{issue_number}`: 주석 추가 및 수정
- `rename/#{issue_number}`: 파일명, 폴더명 수정
- `docs/#{issue_number}`: 문서 작성

<hr>

# Commit Message Convention

```
[{type}/#{issue_number}] {message}
```
커밋 단위는 작은 단위로 기준을 잡는다.
- ** 타입생성
- ** 기능구현
- ** 페이지 퍼블리싱
- ** API 연결

<hr>

# Pull Request Convention

### Title
```
[{type}/#{issue_number}] {title}
```

### Description
```md
# 작업내용
- 한 일 1
- 한 일 2
- 한 일 3
- ...
```

### Code Review Rule
- 코드 리뷰는 1명 이상의 팀원이 리뷰를 진행합니다.
- 각 코멘트의 경우 해결 시 Resolve 합니다. (Resolve 는 리뷰어, 리뷰이 둘 다 가능합니다.)
- [Pn 룰](https://blog.banksalad.com/tech/banksalad-code-review-culture)을 따릅니다.
  - P1: 꼭 반영해주세요 (Request changes)
    > 리뷰어는 PR의 내용이 서비스에 중대한 오류를 발생할 수 있는 가능성을 잠재하고 있는 등 중대한 코드 수정이 반드시 필요하다고 판단되는 경우, P1 태그를 통해 리뷰 요청자에게 수정을 요청합니다. 리뷰 요청자는 p1 태그에 대해 리뷰어의 요청을 반영하거나, 반영할 수 없는 합리적인 의견을 통해 리뷰어를 설득할 수 있어야 합니다.
  - P2: 적극적으로 고려해주세요 (Request changes)
    > 작성자는 P2에 대해 수용하거나 만약 수용할 수 없는 상황이라면 적합한 의견을 들어 토론할 것을 권장합니다.
  - P3: 웬만하면 반영해 주세요 (Comment)
    > 작성자는 P3에 대해 수용하거나 만약 수용할 수 없는 상황이라면 반영할 수 없는 이유를 들어 설명하거나 다음에 반영할 계획을 명시적으로(JIRA 티켓 등으로) 표현할 것을 권장합니다. Request changes 가 아닌 Comment 와 함께 사용됩니다.
  - P4: 반영해도 좋고 넘어가도 좋습니다 (Approve)
    > 작성자는 P4에 대해서는 아무런 의견을 달지 않고 무시해도 괜찮습니다. 해당 의견을 반영하는 게 좋을지 고민해 보는 정도면 충분합니다.
  - P5: 그냥 사소한 의견입니다 (Approve)
    > 작성자는 P5에 대해 아무런 의견을 달지 않고 무시해도 괜찮습니다.

<hr>

# Merge Strategy
- Pull Request 를 통해 `Approve` 수가 **1개 이상**인 경우에 허용합니다. 
- 커밋이 많은 경우 `Squash`, 커밋이 별로 없고, 각 커밋이 의미를 담고 있는 경우 `Rebase`를 기본 전략으로 합니다.
- Target Branch 는 `dev` Branch 로 설정합니다.