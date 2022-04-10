| 과제 제한시간 | 사용 언어 |
| --- | --- |
| 3시간 | React |

# 주의사항 ❗️

1. HTML, styled-component(CSS-in-JS)의 **css 속성은 수정하지 않고 그대로 사용**합니다.
2. `asset` 디렉토리 하위의 svg 파일들은 과제를 위해 필요한 아이콘 파일이므로, 수정하지 않고 그대로 사용해주세요.
3. 기본적으로 `src/component` 하위의 컴포넌트들을 사용해서 구현하고, 추가로 컴포넌트를 분리하거나 생성하는 것도 가능합니다.
4. API 호출을 위한 key는 `.env` 파일에 작성하고, .env는 .gitignore에 추가해 **공개된 저장소에 업로드를 하지 않습니다.**

# 권장사항 👍

1. API 요청을 위한 함수는 별도의 파일로 분리하는 것을 권장합니다.
2. 일관성 있는 네이밍을 유지해주세요.
3. 반복되는 기능은 하나로 통일해주세요.
4. ES6(ES2015) 이후의 모던 자바스크립트 문법을 활용해주세요.

# 요구사항 ✅

## 1. pixabay API 연동하기

* `main` 브랜치의 보일러플레이트 코드는 `src/asset/dummyData.js에 위치한 더미 데이터를 사용해 화면을 렌더링하고 있습니다.
* [pixabay에서 제공하는 이미지 조회 API](https://pixabay.com/api/docs/)를 연동해 화면을 렌더링하도록 구현해주세요.
* pixabay API 호출을 위해서는 **pixabay 회원가입** 후, **API Key**를 발급받아야 합니다.
* API 사용은 무료지만, 해당 API Key로는 1분에 100개까지의 request 전송이 가능합니다. 이처럼 **Rate Limit**이 존재하므로 개인 API Key가 노출되지 않도록 .env에 별도에 작성해주세요. 
* 데이터 연동을 위해 사용하는 라이브러리의 종류는 제한하지 않으며, 강의에서는 fetch API를 사용합니다.

> request URL 예시
```
https://pixabay.com/api/?key={ 개인 API Key }&q=yellow+flowers&image_type=photo
```

### API 설명

가능한 모든 요청 parameter과, 응답 데이터에 대한 API 스펙은 [pixabay API 공식 docs](https://pixabay.com/api/docs/)를 참고해주세요.

#### 과제에서 사용하는 request query parameter

| parameter | 설명 | 비고 |
| --- | --- | --- |
| key | API 호출을 위해 필요한 **개인 Key 값**으로, pixabay 회원가입 후 [pixabay API 공식 docs](https://pixabay.com/api/docs/)에서 확인할 수 있습니다. | 필수 값 |
| q | 검색 키워드로, URL encoded 형태여야 합니다. |  |
| safesearch | 전체 연령에 적절한 이미지만을 필터링 할 수 있는 값입니다. | 기본값: `false` 옵션: `true`, `false` |
| orientation | 이미지의 방향 (가로/세로) 으로 검색 결과를 필터링 할 수 있는 값입니다. 검색 옵션 구현에 사용합니다. | 기본값: `all` 옵션:  `all`, `horizontal`, `vertical` |
| order | 응답 결과가 어떤 기준으로 정렬될 지를 결정하는 값입니다. 검색 옵션 구현에 사용합니다. | 기본값: `popular` 옵션: `popular`, `latest` |
| page | 몇번째 페이지를 요청할지 결정하는 값입니다. 페이지네이션 기능 구현에 사용합니다. | 기본값: `1` |
| per_page | 한 페이지 당 몇개의 결과를 제공할지 결정하는 값입니다. 페이지네이션 기능 구현에 사용합니다. | 기본값: `20` 옵션: `3` ~ `200` |

#### response field

```js
{
"total": 4692, // 총 검색 결과의 갯수
"totalHits": 500, // API를 통해 열람 가능한 검색 결과 이미지의 수 (한 쿼리 당 max: 500)
"hits": [
    {
        "id": 195893,
        "pageURL": "https://pixabay.com/en/blossom-bloom-flower-195893/",
        "type": "photo",
        "tags": "blossom, bloom, flower", # 이미지 관련 태그 - 이미지 상세보기 모달 구현에 사용
        "previewURL": "https://cdn.pixabay.com/photo/2013/10/15/09/12/flower-195893_150.jpg"
        "previewWidth": 150,
        "previewHeight": 84,
        "webformatURL": "https://pixabay.com/get/35bbf209e13e39d2_640.jpg",  // 가로, 세로 최대 640px 사이즈의 이미지 URL - 이미지 검색 결과 목록 구현에 사용
        "webformatWidth": 640,
        "webformatHeight": 360,
        "largeImageURL": "https://pixabay.com/get/ed6a99fd0a76647_1280.jpg", // 가로, 세로 최대 1280px 사이즈의 이미지 URL - 이미지 상세보기 모달 구현에 사용
        "fullHDURL": "https://pixabay.com/get/ed6a9369fd0a76647_1920.jpg",
        "imageURL": "https://pixabay.com/get/ed6a9364a9fd0a76647.jpg",
        "imageWidth": 4000,
        "imageHeight": 2250,
        "imageSize": 4731420,
        "views": 7671,
        "downloads": 6439,
        "likes": 5, // 좋아요 수 - 이미지 상세보기 모달 구현에 사용
        "comments": 2,
        "user_id": 48777,
        "user": "Josch13",
        "userImageURL": "https://cdn.pixabay.com/user/2013/11/05/02-10-23-764_250x250.jpg",
    },
    {
        "id": 73424,
        ...
    },
    ...
]
}
```