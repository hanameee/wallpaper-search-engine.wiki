# Typescript란?

* 타입스크립트 = 자바스크립트 + 정적 타입 문법
* 공식 문서 https://www.typescriptlang.org/
> TypeScript adds additional syntax to JavaScript to support a tighter integration with your editor. Catch errors early in your editor.
* 타입스크립트는 컴파일 되면 자바스크립트! [테스트 환경](https://www.typescriptlang.org/ko/play)

# Why Typescript?

* 컴파일 타임에 미리 **버그 방지**
* 개발 **생산성** (autocomplete 등)

# CRA에 Typescript 적용하기

1) 필요 deps 설치 (참고: https://create-react-app.dev/docs/adding-typescript/)
2) tsconfig.json 생성 (타입스크립트 컴파일러 설정파일)
3) 기존 파일들을 확장자 수정 (js/jsx --> ts/tsx)

* React 공식 문서: https://create-react-app.dev/docs/adding-typescript/

## 유용한 도구

* React TypeScript Cheatsheets: https://react-typescript-cheatsheet.netlify.app/
* json > typescript 타입 변환: https://transform.tools/json-to-typescript