# 무한 스크롤

* Intersection Observer API: https://developer.mozilla.org/ko/docs/Web/API/Intersection_Observer_API

# 성능 최적화

## 성능 파악을 위한 지표 - Core Web Vitals

* https://web.dev/vitals/

| 지표 이름                          | 측정 요소                        |                                                              |
| ---------------------------------- | -------------------------------- | ------------------------------------------------------------ |
| **LCP** (Largest Contentful Paint) | 로딩 (Loading)                   | 페이지 최초 로딩 후, **viewport 내 가장** 큰 이미지/텍스트 요소의 **렌더링 하기까지 걸리는 시간** |
| **FID** (First Input Delay)        | 상호작용 (Interactivity)         | 유저가 처음 페이지와 **상호작용** (클릭, 스크롤 등) 한 후, 실제 브라우저가 반응 (=상호작용을 처리하기 위한 **이벤트 핸들러 실행 시작**)할 때까지의 시간 |
| **CLS** (Cumulative Layout Shift)  | 시각적 안정성 (Visual Stability) | 페이지의 전체 생애주기에서 일어나는 예측하지 못한 (=유저 상호작용으로 촉발된 것이 아닌) 레이아웃 변경 정도에 따라 매겨지는 값 |

## Lighthouse와 개발자 도구를 통한 성능 측정

### Lighthouse (Chrome 개발자 도구 > Lighthouse 탭)

* (실제 유저 사용 환경이 아닌) 시뮬레이션 환경에서 측정한 Web Vitals 지표 별 점수와, 개선이 필요한 세부 항목 및 각 항목 별 개선 방안을 제공한다.

<img src="https://user-images.githubusercontent.com/25149664/167071179-d5e73d85-329e-4855-808a-c238847cd223.png" width=800/>

### 개발자 도구 (Chrome 개발자 도구 > Performance 탭)

<img src="https://user-images.githubusercontent.com/25149664/167071529-30357f8b-83c4-480c-a80f-b7d01a793fda.png" width=800/>
