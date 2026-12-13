# 개봉일에 어떤 사건이?
<!-- TODO README: 맨 위 제목(사이트 이름), 아래 목록과 표를 내 사이트에 맞게 채우기 -->
- 한 줄 소개 : 영화 소개와 더불어 영화 개봉일을 기준으로 해당 일시에 전세계에서 어떤 사건사고가 발생하였는지 소개해주는 사이트 입니다.
- 만든 사람 : 박현빈(binbin-ai)
- 사이트 주소 : https://binbin-ai.github.io/web-final/
- 저장소 주소 : https://github.com/binbin-ai/web-final
- Velog 글 : https://velog.io/@binbin-ai2
- 키 관리 : 키는 keys.js에 적어 저장소에 함께 올립니다(공개). 브라우저가 부르는 키는 어떻게 해도 배포 사이트에서 보이므로 무료 교육용 키만 씁니다.

## 페이지
| 페이지 | 파일 | 보여 주는 것 |
|---|---|---|
| 보드 | index.html, board.js, board.css | API 요청으로 TMDB에서 현재 상영중인 영화 리스트를 가져와 포스터이미지와 함께 띄웁니다. 검색 기능과 정렬 기능, 찜 기능도 제공합니다.|
| 박스오피스 | boxoffice.html, boxoffice.js, boxoffice.css | API 요청으로 KOBIS에서 어제 날짜 기준 박스오피스 리스트를 가져와 TMDB 포스터 이미지와 함께 띄웁니다. |
| 상세 | detail.html, detail.js, detail.css | 각 영화의 자세한 정보를 제공하는 페이지입니다. 보드 내부에있는 각 영화 카드를 클릭하여 접근할 수 있습니다. |
| 플러스원 | pages/binbin-ai/ | Article Search API를 사용해 어제 날짜 기준 기사, 사용자가 검색한 영화 개봉일 기준 기사, 사용자가 검색한 날짜 기준 기사를 보여줍니다. |

## 사용 API
| API | 제공기관 | 대표 요청 주소(키 자리는 KEY) | 키 이름 | 쓰는 페이지 |
|---|---|---|---|---|
| TMDB | TMDB | https://api.themoviedb.org/3/movie/now_playing?api_key=KEY&language=ko-KR | TMDB_KEY | 보드, 상세, 박스오피스(포스터) |
| KOBIS | 영화진흥위원회 | https://www.kobis.or.kr/kobisopenapi/webservice/rest/boxoffice/searchDailyBoxOfficeList.json?key=KEY&targetDt=YYYYMMDD | KOBIS_KEY | 박스오피스 |
| Article Search API | The New York Times | https://api.nytimes.com/svc/search/v2/articlesearch.json?begin_date=YYYYMMDD&end_date=YYYYMMDD&api-key=KEY | DATA_GO_KR_KEY | 플러스원 |

## 기능 확인표
| 기능 | 상태(완성, 일부, 없음) | 시연 방법 |
|---|---|---|
| 1 TMDB 실시간 목록 | 완성 | 메뉴 보드 => TMDB에서 받아온 현재 상영중 영화 최대 20편(1페이지 당 최대 개수) 표시(포스터 포함), 포스터 URL이 제공되지 않은 경우 해당 영화의 첫글자로 대체 표지 표시 |
| 2 요청을 바꾸는 검색 | 완성 | 메뉴 보드 => 검색바에 영화 제목 검색 후 엔터를 누르면 "검색 결과를 불러오는 중입니다." 문구 이후 검색어를 포함한 영화 표시, 존재하지 않는 영화 검색시 "조건에 맞는 영화가 없습니다." 표시, 검색바에 공란을 두고 엔터를 누를시 현재 상영중 영화로 돌아감 |
| 3 정렬 2가지 | 완성 | 메뉴 보드 => 정렬 글자 옆 드롭다운 리스트에서 평점순/최신 개봉순/제목 가나다순으로 필터 가능(검색시에도 마찬가지) |
| 4 상세 두 번째 호출(목록에 없던 정보 2개) | 완성 | 메뉴 보드 => 각 영화 카드에서 ♥가 아닌 영역 클릭시 해당 영화 상세페이지로 이동 => 보드페이지 영화 카드에는 없던 장르, 상영시간, 개봉 상세 날짜(보드에는 개봉년도만 존재), 영화 줄거리 표시 |
| 5 찜과 찜 모두 지우기 | 완성 | 메뉴 보드 => 각 영화 카드 내부 ♥ 클릭시 찜 토글 및 찜 개수 변동, 찜 모두 지우기 버튼 클릭시 카드 내부 ♥ 비활성화 및 찜 개수 "0편"으로 초기화 |
| 6 KOBIS 박스오피스 + TMDB 영화 포스터 매칭 | 완성 | 메뉴 박스오피스 => KOBIS에서 받아온 어제자 박스오피스 10편 표시, 포스터는 KOBIS에서 받아온 영화 제목과 개봉일을 다시 TMDB에 넘겨 포스터 URL을 받아 표시, 포스터 URL이 제공되지 않은 경우 해당 영화의 첫글자로 대체 표지 표시 |
| 플러스원 페이지(키가 필요한 API) | 완성 | 메뉴 내 플러스원 => (미검색시) Article Search API에서 받아온 어제자 기사 표시, 기사 카드 내부 원문 기사 보기를 통해 원문 기사로 이동 가능, Article Search API 응답에서 키에 해당하는 값이 없는 경우(소제목, 요약 등 키에 해당하는 값이 존재하지않는 경우가있음) 예외 문구 표시(ex : "소제목이 없습니다."), (검색시) 왼쪽 검색바인 영화 검색을 통해 영화를 검색하면 TMDB를 통해 검색한 영화의 대한 정보를 받아오고 그 중 제목/포스터 URL/개봉일만 표시, 개봉일 버튼을 클릭하면 해당 날짜에 개제된 기사 표시, (검색시) 오른쪽 검색바인 날짜 검색을 통해 특정 날짜의 개제된 기사 열람 가능, 날짜 검색에서 검색어가 "YYYY-MM-DD" 형식을 따르지 않으면 "검색 결과를 불러오지 못했습니다. (날짜 형식을 맞춰 주세요 => ex: 2017-08-17)" 문구 표시, 모든 검색에서 검색 결과를 불러오는 도중 "검색 결과를 불러오는 중입니다." 문구 표시, 모든 검색에서 공란을 두고 엔터를 누를시 어제의 기사 표시, 영화 검색에서 존재하지 않는 영화 검색 시 "검색 결과가 없습니다." 문구 표시|

## 주고받은 페이지
보낸 PR(아웃바운드: 내 플러스원을 받아 간 사람)

| 받아 간 사람 아이디 | PR 링크 |
|---|---|
| 030-4aud | https://github.com/030-4aud/web-final/pull/11 |
| Lunar3827 | https://github.com/Lunar3827/web-final/pull/4 |
| imzero281 | https://github.com/imzero281/web-final/pull/9 |
| hagg0707 | https://github.com/hagg0707/web-final/pull/5 |
| tnals0522 | https://github.com/tnals0522/web-final/pull/3 |
| nazign | https://github.com/nazign/web-final/pull/8 |

받은 PR(인바운드: 내 사이트 메뉴에 단 동료 페이지)

| 보낸 사람 아이디 | 페이지 이름 | PR 링크 |
|---|---|---|
| imzero281 | 옷씨 | https://github.com/binbin-ai/web-final/pull/1 |
| tnals0522 | MUPICK | https://github.com/binbin-ai/web-final/pull/3 |
| nan041768-ui | 과몰입보드 | https://github.com/binbin-ai/web-final/pull/4 |
| 030-4aud | SNS 인증 | https://github.com/binbin-ai/web-final/pull/5 |
| Lunar3827 | 독서의 즐거움 | https://github.com/binbin-ai/web-final/pull/8 |
| nazign | 날씨네(Nal-cine) | https://github.com/binbin-ai/web-final/pull/7 |

## 첫 사용자 의견과 고친 것
- 받은 의견 3줄 : 아직 없음
- 고친 것 1개 : 아직 없음

## 생성형 AI 사용 내역 (없으면 "없음")
- 없음(강의 내용 및 교재를 바탕으로 완성)
