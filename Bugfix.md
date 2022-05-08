# 22.05.08 Bugfix

| 이슈/버그                                                    | 원인                                                         | 해결 commit                                                  |
| ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| 미사용 코드 삭제                                             | -                                                            | [commit](https://github.com/hanameee/wallpaper-search-engine/commit/ce19fc19c84da6d4261b480b3db397e5d974cdb4) |
| 검색 옵션에서 태그 삭제 시 (SearchTag) 삭제와 동시에 해당 태그로 검색이 되는 버그 | **이벤트 버블링**으로 인해 x 아이콘 클릭 시 상위 버튼의 onClick 핸들러까지 trigger | [event.stopPropagation](https://developer.mozilla.org/ko/docs/Web/API/Event/stopPropagation)을 통해 이벤트가 버블링 되지 않도록 조치<br />[commit](https://github.com/hanameee/wallpaper-search-engine/commit/9ad9c63320f2b98cfa58bd8f3d52221dab211088) |
| 검색 옵션 여닫을 시 기존에 선택한 옵션이 유지 되지 않는 버그 | searchOption 상태값에 따라 검색 옵션 컴포넌트의 렌더링 여부가 결정됨 (여닫을 때마다 매번 다시 마운트 실행 - 선택 옵션 초기화) | searchOption 상태값에 따라 검색 옵션 컴포넌트의 가시성 여부를 결정 (hidden 속성)<br />[commit](https://github.com/hanameee/wallpaper-search-engine/commit/a533dd13e600b15ab306e0bc526736bd7d0e61f8) |
| duplicate key 이슈                                           | id를 key 값으로 사용해왔는데, pixabay 응답에서 간혹 동일한 id 값을 가진 중복된 이미지 응답을 보내주는 경우가 있음 | 이미지의 id와 응답값 내의 순서(index) 값을 조합해 key로 사용<br />[commit](https://github.com/hanameee/wallpaper-search-engine/commit/87f879f4d0324bd65cd1755c46010471392b05c3) |


