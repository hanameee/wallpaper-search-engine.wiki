# Open API (Public API) 소개

* 소프트웨어 개발자들이 자유롭게 사용 가능한 API
* 사용이 완전히 자유로운 Open API도 있지만, `OAuth`나 `개인 API key`가 필요한 것들도 존재한다.
* 사용 가능한 Open API 모음 저장소: https://github.com/public-apis/public-apis

# 비동기 요청 (ajax) 라이브러리 소개

## fetch API vs axios

비동기 요청을 위해 대표적으로 사용되는 도구들

|   | [fetch](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API) | [axios](https://github.com/axios/axios) |
|---|-------|-------|
| 설치 필요 여부 |  대부분의 모던 브라우저에 내장되어 있으므로 별도의 설치 불필요     |   설치 필요    |
| 요청 취소 기능  |   X    |    O   |
| 요청 timeout 기능  |   X    |   O    |
| 브라우저 호환성  |  일부 모던 브라우저만 지원   |  우수  |
| JSON 데이터 변환 |  .json() 메소드 호출 필요   |  자동  |

참고: https://www.geeksforgeeks.org/difference-between-fetch-and-axios-js-for-making-http-requests/

## 기타 라이브러리

+) 상태 관리 라이브러리로 Redux를 사용한다면? [redux-saga](https://redux-saga.js.org/), [redux-thunk](https://github.com/reduxjs/redux-thunk)

+) React 함수형 컴포넌트를 사용하고, 원격에서 fetch해오는 서버 상태가 많다면? [swr](https://swr.vercel.app/ko), [react-query](https://react-query.tanstack.com/)로 서버 상태 관리하기

# 배경화면 검색 기능

* URL의 구조: https://developer.mozilla.org/ko/docs/Learn/Common_questions/What_is_a_URL

![image](https://user-images.githubusercontent.com/25149664/162634263-4233a8a0-4315-4e19-82fb-ece771d873f7.png)

* https://developer.mozilla.org/ko/docs/Web/API/URLSearchParams

# 다크 모드 구현하기

* CSS 에서 접근하기: https://developer.mozilla.org/ko/docs/Learn/HTML/Howto/Use_data_attributes#css_%EC%97%90%EC%84%9C_%EC%A0%91%EA%B7%BC%ED%95%98%EA%B8%B0
