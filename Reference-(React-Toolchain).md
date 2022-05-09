# Toolchain이란?

* Toolchain: 소프트웨어 제품을 만드는 데 사용되는 컴퓨터 프로그램 개발 도구들의 집합
* React를 사용해 Single Page Application을 만드는 툴체인들 (참고: [공식 문서](https://ko.reactjs.org/docs/create-a-new-react-app.html))
  * **Create React App**
  * Next.js
  * Gatsby
  * ...

# Create React App

> Under the hood, we use webpack, Babel, ESLint, and other amazing projects to power your app. 
출처: CRA 공식 홈페이지 (https://create-react-app.dev)

* Create React App = `React` + `webpack` + `eslint` + `babel` + `jest` + ...

## Create React App에 포함된 구성요소 

| 구성요소    | 역할          | 설명                                                         |
| ----------- | ------------- | ------------------------------------------------------------ |
| **webpack** | 번들러        | 자바스크립트 어플리케이션을 위한 모듈 번들러.<br />JS를 모듈 방식으로 작성할 수 있게 도와주고, 기타 asset들 간의 의존 관계를 파악해 번들링을 실행한다. |
| **babel**   | 컴파일러      | 최신 JavaScript 코드를 구형 브라우저에서에도 실행되게 변환하고 (하위호환성), React의 JSX 문법을 변환해주는 역할도 담당한다. |
| **eslint**  | 린터 (linter) | 코드를 분석해 문법 상의 오류를 감지하고, 수정한다.           |
| **jest**    | 테스트 러너   | 테스트 코드를 작성할 수 있는 도구이다.                       |

* 즉, CRA는 유저가 React를 사용해 손쉽게 빌드 파이프라인을 설정하고 (webpack), 트랜스파일하고 (babel), 테스트 코드를 작성할 수 있도록 **미리 설정**해둔 프로젝트
* [react-scripts](https://github.com/facebook/create-react-app/tree/main/packages/react-scripts)에 dependency, scripts, 설정 파일들이 숨겨져 있음.

* CRA 소스코드 파악하기: https://github.com/facebook/create-react-app/blob/main/packages/react-scripts/package.json

# CRA eject

* 세부적인 설정 수정이 필요할 때, CRA는 커스터마이징에 어려움이 있음.

## 대안 1 - eject

* 장점: 자유로운 커스터마이징 가능
* 단점: **One Dependency**라는 장점을 잃게 됨 (관리의 어려움)

## 대안 2 - CRA 커스터마이징 라이브러리

eject를 하지 않고 CRA의 설정을 override 할 수 있는 라이브러리

* [craco](https://github.com/gsoft-inc/craco)
* [customize-cra](https://github.com/arackaf/customize-cra)
https://github.com/facebook/create-react-app/blob/main/packages/react-scripts/package.json