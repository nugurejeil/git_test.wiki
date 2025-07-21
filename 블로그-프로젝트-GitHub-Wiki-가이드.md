Welcome to the git_test wiki!
🚀 블로그 프로젝트 GitHub Wiki 가이드
안녕하세요! 우리 블로그 프로젝트의 원활한 협업을 위해 간단한 가이드를 만들었어요. 모두가 편안하게 개발에 참여할 수 있도록 약속을 정하는 것이니, 꼭 한번씩 읽어주세요!

🎨 코드 컨벤션 (Code Convention)
우리 프로젝트의 코드는 Google Style Guide를 기반으로 작성해요. 일관성 있는 코드는 가독성을 높이고 유지보수를 쉽게 만들어준답니다.

HTML
들여쓰기: 스페이스 2칸을 사용해요.

태그: 소문자로 작성하고, 속성값은 큰따옴표(")로 감싸주세요.

시맨틱 태그: header, nav, main, article, section, footer 등 의미에 맞는 태그를 적극적으로 사용해요.

HTML
```html
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <title>블로그 제목</title>
  <link rel="stylesheet" href="css/style.css">
</head>
<body>
  <header>
    <h1><a href="/">블로그</a></h1>
  </header>
  <main>
    <article>
      <h2>첫 번째 글</h2>
      <p>내용...</p>
    </article>
  </main>
  <script src="js/main.js"></script>
</body>
</html>
```


`<!DOCTYPE html>`
`<html lang="ko">`
`<head>`
  `<meta charset="UTF-8">`
  `<title>블로그 제목</title>`
  `<link rel="stylesheet" href="css/style.css">`
`</head>`
`<body>`
  `<header>`
    `<h1><a href="/">블로그</a></h1>`
  `</header>`
  `<main>`
    `<article>`
      `<h2>첫 번째 글</h2>`
      `<p>내용...</p>`
    `</article>`
  `</main>`
  `<script src="js/main.js"></script>`
`</body>`
`</html>`
CSS/Sass
클래스명: BEM(Block, Element, Modifier) 방법론을 사용해요. (.block__element--modifier)

들여쓰기: 스페이스 2칸을 사용해요.

속성 순서: 논리적인 순서(예: 레이아웃 → 박스 모델 → 폰트/색상)로 작성해요.

Sass: 변수($), 믹스인(@mixin), 중첩(nesting)을 적극 활용하되, 3단계 이상 깊어지지 않도록 주의해요.

SCSS

// 변수
$primary-color: #3498db;

// BEM
.card {
  display: block;
  padding: 16px;
  border: 1px solid #ddd;

  &__title {
    font-size: 20px;
    color: $primary-color;
  }

  &--dark {
    background-color: #333;
    color: #fff;
  }
}
JavaScript
변수 선언: const를 기본으로 사용하고, 재할당이 필요한 경우에만 let을 사용해요. (var는 사용하지 않아요.)

세미콜론(;): 문장 끝에 항상 붙여줘요.

네이밍: 함수와 변수는 camelCase로 작성해요.

JavaScript

const blogTitle = 'My Awesome Blog';

function addPost(post) {
  // ... 기능 구현
}
📁 파일/폴더 구조
프로젝트 구조는 아래와 같이 기능별로 파일을 정리해요.

project-root/
├── index.html
├── css/
│   └── style.css
├── scss/
│   ├── main.scss       // 모든 scss 파일을 import
│   ├── base/           // 기본 스타일 (reset, typography)
│   ├── components/     // 재사용 가능한 컴포넌트 (button, card)
│   ├── layout/         // 레이아웃 (header, footer)
│   └── utils/          // 변수, 믹스인
└── js/
    └── main.js
💬 커밋 컨벤션 (Commit Convention)
커밋 메시지는 Angular/Conventional Commits 형식을 따라요. 누가, 무엇을, 왜 변경했는지 쉽게 알 수 있게 해줘요!

🌿 브랜치 전략: GitHub Flow
간단하고 빠른 개발을 위해 GitHub Flow 전략을 사용해요.

main 브랜치에서 항상 최신 코드를 유지해요.

새로운 기능 개발이나 버그 수정 시 main 브랜치에서 새로운 브랜치를 만들어요. (feat/login, fix/header-bug)

개발 완료 후 main 브랜치로 Pull Request (PR)를 보내요.

팀원의 리뷰를 받고, 승인되면 main 브랜치에 병합(merge)해요.

📝 커밋 메시지 형식
type(scope): subject
<BLANK LINE>
body (optional)
<BLANK LINE>
footer (optional)
type: 커밋의 종류를 나타내요.

scope: 변경된 파일의 범위를 나타내요. (선택사항)

subject: 제목은 50자 이내로, 현재형 동사로 시작해요. (예: 'Fix' not 'Fixed')

✨ 자주 사용하는 커밋 타입
feat: 새로운 기능 추가

fix: 버그 수정

style: 코드 포맷팅, 세미콜론 누락 등 (코드 변경 없음)

refactor: 코드 리팩토링

docs: 문서 수정

chore: 빌드 업무, 패키지 매니저 설정 등

예시)

feat(login): 소셜 로그인 기능 추가

- 구글, 카카오 로그인 API 연동
- 로그인 성공 시 메인 페이지로 이동

Resolves: #12
🔗 이슈 연결 방법
커밋 메시지 본문이나 마지막 줄에 Resolves: #이슈번호, Fixes: #이슈번호, Closes: #이슈번호 형식으로 작성하면 해당 이슈와 자동으로 연결되고, PR이 병합될 때 이슈가 닫혀요.

✅ PR (Pull Request) 템플릿과 사용법
PR은 내 코드를 팀원에게 공유하고 리뷰를 요청하는 과정이에요. 친절하고 명확하게 작성하는 것이 중요해요!

🛠️ 기능 개발용 PR 템플릿
Markdown

## 🚀 기능 추가

### ✅ 주요 작업 내용
- [ ] 작업 내용 1
- [ ] 작업 내용 2

### 📸 스크린샷 (선택)
(화면 변경이 있다면 스크린샷을 첨부해주세요.)

### 💬 리뷰어에게 전달할 말
(특별히 확인해주길 바라는 부분이나, 고민한 지점을 적어주세요.)

Closes: #이슈번호
🐛 버그 수정용 PR 템플릿
Markdown

## 🐞 버그 수정

### 🚨 어떤 버그인가요?
(버그 발생 상황을 자세히 설명해주세요.)

### 🛠️ 어떻게 해결했나요?
(수정 내용을 간략하게 설명해주세요.)

### 📸 스크린샷 (선택)
(수정 전/후 스크린샷을 첨부하면 좋아요.)

Fixes: #이슈번호
🤝 PR 리뷰 가이드라인
칭찬으로 시작하기: 잘한 점을 먼저 언급하며 긍정적인 분위기를 만들어요. 👍

명령조보다는 제안하기: "이렇게 바꾸세요" 보다는 "이렇게 해보는 건 어떨까요?" 와 같이 부드럽게 제안해요.

의도를 명확히 설명하기: 왜 변경이 필요하다고 생각하는지 이유를 함께 설명해주세요.

PR 작성자는 리뷰에 감사 표현하기: 리뷰는 성장을 위한 소중한 피드백이에요. 감사한 마음으로 의견을 받아들여요. ❤️