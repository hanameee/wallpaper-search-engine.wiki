# 프론트엔드 테스팅이 필요한 이유

* 개발 단계에서 코드의 결함을 미리 확인할 수 있음.
* 신규 기능 개발/리팩토링 시, 기존 기능들이 여전히 잘 동작하는지를 체크할 수 있음.

# 프론트엔드 테스트의 유형과 대표 라이브러리 

| 테스트 종류          | 설명                                                         | 대표 test runner                                             | 예시 시나리오                                            |
| -------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ | -------------------------------------------------------- |
| **Unit** Test        | 최소 단위의 한가지 기능이 잘 작동하는지 확인하는 테스트      | [Jest](https://jestjs.io/), [Mocha](https://mochajs.org/), [Jasmine](https://jasmine.github.io/) | util 함수가 잘 동작하는지                                |
| **Integration** Test | 어플리케이션의 여러 통합된 요소들이 함께 잘 동작하는지 확인하는 테스트 | [React Testing Library](https://testing-library.com/docs/react-testing-library/intro/), [Enzyme](https://enzymejs.github.io/enzyme/) | 버튼을 클릭했을 때 의도한 대로 UI가 변경되는지  |
| **E2E** Test         | 실제 유저 관점에서, 어플리케이션이 브라우저 상에서 의도한 대로 동작하는지 확인하는 테스트 | [Selenium](https://www.selenium.dev/), [Puppeteer](https://github.com/puppeteer/puppeteer), [Cypress](https://www.cypress.io/) | 로그인부터 로그아웃까지의 기능이 문제 없이 잘 작동하는지 |