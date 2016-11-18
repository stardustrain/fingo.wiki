# Search API

### 1. 사용법
team-5 channel에 공유된 url 뒤에 해당 url을 붙여서 요청하시면 됩니다.

### 2. API
#### Boxoffice List
> 요청 : GET<br>
> url : /api/movie/boxoffice_list/<br>
> return data form<br>
> ```json
[
  {
    "code": [영화 ID],
    "title": [영화 제목],
    "genre": [영화 장르],
    "movie_img": [영화 이미지],
    "score": [영화 평점],
    "viewer": [누적 관객수],
    "first_run_date": [개봉일],
    "nation_code": 국가
  }
]
> ```