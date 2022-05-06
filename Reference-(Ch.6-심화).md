# 무한 스크롤

* Intersection Observer API: https://developer.mozilla.org/ko/docs/Web/API/Intersection_Observer_API

# 성능 최적화

## 구글에서 제안하는 성능 파악을 위한 지표 - Core Web Vitals

| 지표 이름                          | 측정 요소                        |  설명                                                      |
| ---------------------------------- | -------------------------------- | ------------------------------------------------------------ |
| **LCP** (Largest Contentful Paint) | 로딩 (Loading)                   | 페이지 최초 로딩 후, **viewport 내 가장** 큰 이미지/텍스트 요소를 **렌더링 하기까지 걸리는 시간** |
| **FID** (First Input Delay)        | 상호작용 (Interactivity)         | 유저가 처음 페이지와 **상호작용** (클릭, 스크롤 등) 한 후, 실제 브라우저가 반응 (=상호작용을 처리하기 위한 **이벤트 핸들러 실행 시작**)할 때까지의 시간 |
| **CLS** (Cumulative Layout Shift)  | 시각적 안정성 (Visual Stability) | 페이지의 전체 생애주기에서 일어나는 예측하지 못한 (=유저 상호작용으로 촉발된 것이 아닌) 레이아웃 변경 정도에 따라 매겨지는 값 |

* 참고 링크: https://web.dev/vitals/

## 지표 별 개선 방안

### LCP

| 주요 저해 원인               | 개선 방안                                                    |
| ---------------------------- | ------------------------------------------------------------ |
| 느린 서버 응답 시간          | - 서버 성능 최적화<br />- CDN 사용<br />                     |
| 렌더를 막는 자바스크립트/CSS | - CSS, JS 최적화 (minify)<br />- 우선 사용되는 파일을 제외하고는 다운로드 연기 (defer) |
| 느린 리소스 로딩 시간        | - 이미지 최적화 (압축, 최신 포맷 사용 등)<br />- 캐싱<br />- 우선 사용되는 리소스 preload |

* 참고 링크: https://web.dev/optimize-lcp/

### FID

| 주요 저해 원인                  | 개선 방안                                                    |
| ------------------------------- | ------------------------------------------------------------ |
| 메인 스레드를 막는 자바스크립트 | - 연산이 오래 걸리는 자바스크립트 작업 쪼개기<br />- Web Worker을 사용해 메인 스레드의 작업 부담 덜기<br />- 자바스크립트 실행 시간 줄이기 (코드 최적화, 초기에 사용 되지 않은 코드는 다운로드 연기 = defer, code splitting) |

* 참고 링크: https://web.dev/optimize-fid/

### CLS

| 주요 저해 원인                                               | 개선 방안                                      |
| ------------------------------------------------------------ | ---------------------------------------------- |
| 문서 상단에 동적으로 추가되는 엘리먼트                       | 문서 상단에 동적으로 요소를 추가하는 방식 지양 |
| 사이즈가 지정되지 않은 미디어 (이미지, 비디오, iframe) 엘리먼트 | 미디어 엘리먼트에 미리 width, height 속성 지정 |

* 참고 링크: https://web.dev/optimize-cls/#images-without-dimensions

### Critical Rendering Path

중요 렌더링 경로 (Critical Rendering Path)란? 브라우저가 HTML, CSS, Javascipt를 화면에 렌더링 하기까지의 일련의 단계

중요 렌더링 경로: https://developer.mozilla.org/ko/docs/Web/Performance/Critical_rendering_path 
How browser rendering works — behind the scenes: https://blog.logrocket.com/how-browser-rendering-works-behind-scenes/

## Lighthouse와 개발자 도구를 통한 성능 측정

### Lighthouse (Chrome 개발자 도구 > Lighthouse 탭)

* (실제 유저 사용 환경이 아닌) 시뮬레이션 환경에서 측정한 Web Vitals 지표 별 점수와, 개선이 필요한 세부 항목 및 각 항목 별 개선 방안을 제공한다.

<img src="https://user-images.githubusercontent.com/25149664/167071179-d5e73d85-329e-4855-808a-c238847cd223.png" width=800/>

### 개발자 도구 (Chrome 개발자 도구 > Performance 탭)

* 개별 네트워크 요청에 소요된 시간, 세부적인 Web Vitals 지표 값 등을 시간의 순서에 따라 확인할 수 있다.

<img src="https://user-images.githubusercontent.com/25149664/167071529-30357f8b-83c4-480c-a80f-b7d01a793fda.png" width=800/>

## 최적화 기법

* 로딩 최적화: Lazy loading
* 이벤트 핸들링 최적화: debouncing, throttling

두 패턴 모두 어떤 함수가 지나치게 자주 실행되는 것을 제한해 브라우저 성능을 향상시키기 (or 비용 절감) 위한 방법

| 이름                  | 설명                                                         | 대표적인 사용 예시                                           |
| --------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| debouncing (디바운싱) | 함수를 **그룹화**하여 특정 시간이 지난 후 하나의 함수만 실행<br />i.e) 100ms보다 짧은 간격으로 실행된 함수는 모두 무시하고, 가장 마지막 함수만 실행 | input에 따른 API call (i.e. 자동 완성, 연관 검색어)          |
| throttling (쓰로틀링) | 특정 주기 마다 실행될 수 있는 **함수의 실행 횟수**를 제한<br />i.e) 100ms마다 최대 1번만 함수 실행 | 연속적인 상호작용(scroll, resize 등)에 따른 이벤트 처리 (i.e. 무한 스크롤, 진행도 표시 UI) |

참고 예시 (codepen): https://codepen.io/tutsplus/pen/wvgVyJM

# 리팩토링

리팩토링이란? 성능/기능 상의 변경 없이, 가독성을 높이고 유지보수가 용이하도록 코드를 개선하는 작업.

* import 간결화 (index.js 활용 / module alias 활용)
* 한 컴포넌트는 가급적 한가지 역할을 하도록 하기
* 기능 별로 파일 분리하기 (유틸, 타입 등)
* 역할을 잘 드러내는 일관성 있는 네이밍
* 함께 변경되는 state라면 하나로 묶기