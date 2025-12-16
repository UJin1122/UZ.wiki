# 목록

- [1. 네이밍 & 구조 규칙](#1-네이밍--구조-규칙)
  - [1-1. 파일 & 폴더 네이밍](#1-1-파일--폴더-네이밍)
  - [1-2. CSS 네이밍 (BEM)](#1-2-css-네이밍-bem)
  - [1-3. JS / TS 네이밍](#1-3-js--ts-네이밍)
  - [1-4. HTML 속성](#1-4-html-속성)
- [2. 코드 스타일 & 설정](#2-코드-스타일--설정)
  - [2-1. 코드 포맷팅](#2-1-코드-포맷팅)
  - [2-2. 설정 파일](#2-2-설정-파일)
- [3. 주석 작성](#3-주석-작성)
- [4. 구조 & 권장 사항](#4-구조--권장-사항)
  - [4-1. 구조 원칙](#4-1-구조-원칙)
  - [4-2. 추가 권장 사항](#4-2-추가-권장-사항)
  - [4-3. 예시 프로젝트 구조](#4-3-예시-프로젝트-구조)

---

# 1. 네이밍 규칙

## 1-1. 파일 & 폴더

| 항목                | 규칙                    | 예시                                                              |
| ------------------- | ----------------------- | ----------------------------------------------------------------- |
| HTML/CSS/JS/TS 파일 | 소문자 + kebab-case     | `user-profile.js`, `main.css`                                     |
| TypeScript          | 동일하게 kebab-case     | `user-service.ts`                                                 |
| 리소스 파일         | 타입별 폴더, kebab-case | `/assets/images/user-avatar.png`<br> `/fonts/inter-regular.woff2` |
| 폴더 이름           | 소문자 + kebab-case     | `components/`, `utils/`, `pages/`                                 |

## 1-2. CSS

| 구분      | 설명            | 예시                         |
| --------- | --------------- | ---------------------------- |
| Block     | 독립적 컴포넌트 | `.card`, `.button`           |
| Element   | 하위 구성 요소  | `.card__title`               |
| Modifier  | 상태/변형       | `.button--disabled`          |
| 단순 구조 | kebab-case 허용 | `.main-nav`, `.footer-links` |

## 1-3. JS / TS

| 항목            | 규칙                    | 예시                          |
| --------------- | ----------------------- | ----------------------------- |
| 변수/함수       | camelCase               | `userName`, `getUser()`       |
| 상수            | UPPER_SNAKE_CASE        | `API_URL`                     |
| 클래스          | PascalCase              | `UserProfile`                 |
| 타입/인터페이스 | PascalCase (I 접두사 X) | `UserData`                    |
| 이벤트 핸들러   | handle/ on 접두사       | `handleClick()`, `onSubmit()` |
| 비동기 함수     | 필요 시 async 접두사    | `async fetchData()`           |

## 1-4. HTML 속성

| 항목    | 규칙                | 예시                  |
| ------- | ------------------- | --------------------- |
| id      | camelCase           | `id="mainContent"`    |
| class   | kebab-case 또는 BEM | `class="card__title"` |
| data-\* | kebab-case          | `data-item-id="10"`   |
| aria    | 표준 속성           | `aria-label="Close"`  |

---

# 2. 코드 스타일 & 설정

```ini
root = true

[*]
indent_style = space
indent_size = 2
end_of_line = lf
charset = utf-8
trim_trailing_whitespace = true
insert_final_newline = true
```

```json
{
  "semi": true,
  "singleQuote": true,
  "tabWidth": 2,
  "trailingComma": "es5",
  "printWidth": 100
}
```

## 2-1. 코드 포맷팅

| 항목     | 규칙                  | 예시                              |
| -------- | --------------------- | --------------------------------- |
| 들여쓰기 | 2 spaces              | `if (x) { ... }`                  |
| 문자열   | `'` 또는 `"` 일관     | `'hello'`                         |
| 세미콜론 | JS/TS에서 사용        | `const x = 1;`                    |
| 중괄호   | 여는 중괄호는 같은 줄 | `if (x) {}`                       |
| import   | 외부 → 내부 → 스타일  | `import utils from "./utils.js";` |

## 2-2. 포맷팅 도구 기본 설정

| 기능      | `.editorconfig`                                                    | `.prettierrc`          | 설명                                      |
| --------- | ------------------------------------------------------------------ | ---------------------- | ----------------------------------------- |
| 들여쓰기  | `indent_style = space`<br>`indent_size = 2`                        | `tabWidth: 2`          | 들여쓰기를 스페이스 2칸으로 통일          |
| 줄바꿈    | `end_of_line = lf`                                                 | —                      | 줄바꿈을 LF 방식으로 통일                 |
| 인코딩    | `charset = utf-8`                                                  | —                      | 파일 인코딩 UTF-8 사용                    |
| 공백 관리 | `trim_trailing_whitespace = true`<br>`insert_final_newline = true` | —                      | 줄 끝 공백 제거, 파일 마지막에 빈 줄 추가 |
| 세미콜론  | —                                                                  | `semi: true`           | 세미콜론 사용                             |
| 문자열    | —                                                                  | `singleQuote: true`    | 문자열에 작은따옴표 사용                  |
| 줄 길이   | —                                                                  | `printWidth: 100`      | 한 줄 최대 길이 100자                     |
| 쉼표      | —                                                                  | `trailingComma: "es5"` | ES5 호환 가능한 곳에 쉼표 자동 추가       |

---

# 3. 주석 작성

| 언어      | 규칙                                                                            | 설명                                                            |
| --------- | ------------------------------------------------------------------------------- | --------------------------------------------------------------- |
| **HTML**  | `<!-- 설명 -->`                                                                 | 페이지 구조나 섹션 이름 등을 표시할 때 사용                     |
| **CSS**   | `/* ==== Header ==== */`                                                        | 스타일 구역을 시각적으로 구분하거나 섹션 이름을 표시할 때 사용  |
| **JS/TS** | `/** 설명 */` <br>`* @param {number[]} items`<br>`* @returns {number}` <br>`*/` | 함수, 변수, 클래스 설명, @param/@returns 타입<br> 문서화에 사용 |

---

# 4. 구조 & 권장 사항

## 4-1. 구조 원칙

| 항목        | 설명                                         |
| ----------- | -------------------------------------------- |
| 단일 책임   | 함수/모듈은 한 기능만(SRP)                   |
| 전역 최소화 | IIFE 또는 모듈 패턴 사용                     |
| DOM 접근    | `querySelector`,`querySelectorAll`           |
| 상태 클래스 | JS와 CSS분리 후 `.is-active`, `.hidden` 활용 |
| 재사용성    | 의존성 최소화로 재사용성 높임                |

## 4-2. 추가 권장 사항

| 항목               | 설명              |
| ------------------ | ----------------- |
| ESLint & Prettier  | 자동 포맷팅       |
| TypeScript strict  | `strict: true`    |
| CSS 변수           | `--color-primary` |
| 컴포넌트 중심 폴더 | `/components`     |

## 4-3. 예시 프로젝트 구조

```text
/project-root
│
├── 📁 .github/
├── 📁 .vscode/
├── 📁 api/
├── 📁 node_modules/
├── 📁 public/
│
├── 📁 src/
│   ├── 📁 components/
│   ├── 📁 images/
│   ├── 📁 pages/
│   │   ├── 📄 cart.html
│   │   ├── 📄 footer.html
│   │   ├── 📄 header.html
│   │   ├── 📄 itemdetail.html
│   │   ├── 📄 itemlist.html
│   │   ├── 📄 signin.html
│   │   └── 📄 signup.html
│   │
│   ├── 📁 ts/
│   │   ├── 📄 cart.ts
│   │   ├── 📄 item-list.ts
│   │   ├── 📄 itemdetail.ts
│   │   ├── 📄 sign-in.ts
│   │   └── 📄 sign-up.ts
│   │
│   ├── 📁 types/
│   ├── 📁 utils/
│   ├── 📄 style.css
│   └── 📄 temp.ts
│
├── 📁 vanilla-05-NanNilla.wiki
│
├── 📄 .env
├── 📄 .gitignore
├── 📄 .prettierignore
├── 📄 .prettierrc.cjs
├── 📄 convention.md
├── 📄 eslint.config.js
├── 📄 index.html
├── 📄 package-lock.json
├── 📄 package.json
├── 📄 README.md
├── 📄 tsconfig.json
└── 📄 vite.config.js

```
