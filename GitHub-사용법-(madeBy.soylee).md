Welcome to the backend wiki!
# 1. Fork

- `Create a new fork` 클릭
- 자신의 repo 리스트에 fork된 repo 확인

# 2. Issue 생성

- `Issues` 탭 → `new issue` 클릭

- 이슈 내용 생성
    - `Assignees`: 이슈 참여자
    - `Labels`: 이슈 종류 (중복 선택 가능)
    - `Projects`: project와 연동

- 이슈 생성 완료
- 이슈 생성 시 입력한 정보 수정 가능하다.

# 3. branch 생성

- fork된 repo에서 `branch` 클릭

- `new branch` 클릭

- 브랜치명: `Feature/#n-이슈-제목`
- source: 원 repo의 `develop` 브랜치

# 4. 로컬 브랜치에서 작업하기

1. `git branch` 로 로컬 브랜치 확인
    1. 안 보이면 `git pull` 해 볼 것! (어떤 branch든 상관 없다…
2. `git checkout 브랜치명` 으로 브랜치 이동
3. `**열심히 작업^^**`
4. `commit`
5. fork된 repo에 `push`

# 5. Pull-Request

- `new pull request` 클릭

- 풀리퀘할 브랜치 선택
    - base repo: `izone00/webserv` `Featur/#1-develop`
    - head repo: fork된 repo의 작업한 브랜치

- 이슈 작성과 마찬가지로 속성 값 설정
    - `reviewer`
    - `assignees`
    - `label`

## 5.1. 이슈 연동
- `이슈` → `development`: 연동할 브랜치 또는 풀리퀘 선택

- 풀리퀘 페이지에서도 가능한 듯…?

# 6. 리뷰하기

- 풀리퀘 → `Files changed` 선택

- comment 달고싶은 줄 앞 `+` 눌러 작성하기

- `Review changes` 클릭
    - `Comment`: (머지)승인과 무관, 일반적인 피드백 작성
    - `Approve`: 머지 승인 및 피드백
    - `Request changes`: 해당  풀리퀘에 대한 변경 요청, 사실 상 승인 거부
- `Approve`인 경우 바로 merge 및 해당 풀리퀘 close
- `Comment` or `Request changes`인 경우 로컬에서 작업 후 자신의 Repo에 pull 하면 자동으로 풀리퀘에 변경사항이 반영된다.
