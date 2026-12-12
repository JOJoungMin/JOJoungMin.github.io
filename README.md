# 뇌 밖 저장소

머릿속에서 꺼내 둔, 내가 해결한 문제와 배운 것들을 쌓아 두는 곳입니다.

- 사이트: https://jojoungmin.github.io

## 글 쓰기

1. `_guide/troubleshooting-template.md`를 `contents/posts/<글-주소>/index.md`로 복사합니다.
2. 내용을 채우고 `npm run develop`으로 http://localhost:8000 에서 확인합니다.
3. `npm run deploy-gh`로 배포합니다. (빌드 결과가 `gh-pages` 브랜치로 올라갑니다)

공개하지 않을 초안이나 메모는 `.private/` 폴더에 둡니다. (git에 올라가지 않음)

## 테마

[Gatsby](https://www.gatsbyjs.com/)와 [gatsby-starter-hoodie](https://github.com/devHudi/gatsby-starter-hoodie) 테마로 만들었습니다. 테마는 MIT 라이선스이며 원본 저작권 표시는 [LICENSE](./LICENSE)에 있습니다.
