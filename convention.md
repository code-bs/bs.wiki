## 브랜치 전략
master, dev, feature 브랜치를 사용합니다.  
feature branch는 issue를 활용해서 생성합니다.  
feature/[#issue number]/[short summary]  
ex) feature/#1/login-ui  
[브랜치 네이밍 참고](https://rumblefish.tistory.com/65)

## Issue
### [작업의 크기, 난이도](https://github.com/woowa-techcamp-2020/hkb-7/wiki/%EA%B0%9C%EB%B0%9C-%EB%A3%B0#%EC%9D%B4%EC%8A%88-%EA%B7%9C%EC%B9%99)
카페인 강도로 분류합니다.
1. ☕ : 따로 학습하지 않고도 1시간 안에 해결 가능
2. ☕☕ : 따로 학습하지 않고도 1시간 ~ 3시간 안에 해결 가능
3. ☕☕☕ : 해결 하기 위해 약간의 학습이 필요하고, 학습 이후 3시간 ~ 반나절 안에 해결 가능
4. ☕☕☕☕ : 해결 하기 위해서 많은 학습과 고민이 필요하고, 하루 정도 시간을 투자해야 해결 가능
5. 🔥🔥🔥🔥🔥 : 많은 학습과 고민이 필요하고 방법론 또는 패턴 등에 대해 조사한 후 하루 이상 시간을 투자해야 해결 가능

## Commit, PR
- [#issueId] type: 동사 - 한글로
    - ex) feat: 추가 - 로그인 api
    - feat: a new feature
    - fix: a bug fix
    - docs: changes to documentation
    - style: formatting, missing semi colons, etc; no code change
    - refactor: refactoring production code
    - test: adding tests, refactoring test; no production code change
    - chore: updating build tasks, package manager configs, etc; no production code change
    - rename: 폴더, 파일 이름변경 or 이동
    - 타입은 위에 있는 내용으로 기술
- 내용
    - 왜 그렇게 했는지에 대한 내용을 기술하기
- footer (비어있으면 지우기)
    - 연관된 issue 넘버
    - 연관된 commit hash 값
- 커밋 내용 템플릿
```
[#issue] type: 동사 - 설명

내용을 기술 (최대한 이유를 작성)

related issue: #issue
related commit: commit_hash
```
## 코딩 컨벤션
- 파일명
    - 프론트 (PascalCase)
    - 백 (kebap-case)
- HTML, CSS
    - id, 클래스 (kebap-case)
- JavaScript
    - 클래스: PascalCase
    - 변수, 함수: camelCase
    - 상수: 대문자 및 Underscore
    - alias 쓰기
- TypeScript
    - TypeCasting
- 웹팩 (핸드북)
    - 유틸리티 타입
- 코딩스타일
    - ; 필수
    - '' 사용
    - tab 2칸
- eslint(airbnb), prettier

## Package Manager
- NPM 사용