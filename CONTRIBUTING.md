# Frontend Fundamentals 문서에 기여하기

고민되는 코드나 새로 소개하고 싶은 코드 패턴이 있다면 [GitHub Discussions](https://github.com/toss/frontend-fundamentals/discussions)에 올려 주세요. 문서의 잘못된 설명이나 깨진 링크를 수정할 때는 변경 내용을 풀 리퀘스트로 제안할 수 있어요.

## 로컬에서 문서 확인하기

1. 이 저장소를 포크하고 내 포크를 로컬에 복제해요. 저장소 루트에서 Node.js 22와 Corepack을 사용해 의존성을 설치해요.

   ```sh
   corepack yarn install --immutable
   ```

2. 수정할 문서의 개발 서버를 실행해요. 터미널에 표시된 주소에서 수정할 페이지를 열어요.

   | 문서      | 디렉터리                    | 개발 서버                       |
   | --------- | --------------------------- | ------------------------------- |
   | 코드 품질 | `fundamentals/code-quality` | `corepack yarn docs:dev`        |
   | 번들링    | `fundamentals/bundling`     | `corepack yarn docs:bundle:dev` |
   | 접근성    | `fundamentals/a11y`         | `corepack yarn docs:a11y:dev`   |
   | 디버깅    | `fundamentals/debug`        | `corepack yarn docs:debug:dev`  |

3. 문서를 수정한 뒤 페이지에서 변경 내용을 확인해요. 링크를 바꿨다면 클릭해서 올바른 페이지로 이동하는지 확인해요. 저장소 루트의 `package.json`에서 해당 문서의 `:build` 스크립트를 찾아 실행해요. 예를 들어 번들링 문서는 `corepack yarn docs:bundle:build`로 빌드해요.

## 풀 리퀘스트 열기

내 포크에 변경 사항을 올리고 원본 저장소의 `main` 브랜치로 풀 리퀘스트를 열어요. 수정 이유와 확인 방법을 적고, 관련 이슈나 토론이 있다면 링크를 남겨요.
