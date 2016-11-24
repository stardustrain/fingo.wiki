# Search API

### 1. 사용법
team-5 channel에 공유된 url 뒤에 해당 url을 붙여서 요청하시면 됩니다.

### 2. API
#### Boxoffice List
> 영화 정보를 담은 json data가 배열 형태로 return 됩니다.<br><br>
> 요청 : **GET**<br>
> url : /api/movie/boxoffice_list/<br><br>
> return data form : <br>
> ```
{
 "data": [
  {
    "rank": [영화 순위]
    "code": [영화 ID],
    "title": [영화 제목],
    "genre": [영화 장르],
    "movie_img": [영화 이미지],
    "score": [영화 평점],
    "viewer": [누적 관객수],
    "first_run_date": [개봉일],
    "nation_code": [국가]
  }
 ]
}
>

#### Movie Detail
> 배우와 감독, comment가 다수일 경우, 해당 data가 배열 형태로 return 됩니다.<br><br>
> 요청 : **GET**<br>
> url : /api/movie/moviedetail/[영화 ID]/<br><br>
> return data form : <br>
> ```
{
  "code": [영화 ID],
  "title": [영화 제목],
  "genre": [영화 장르],
  "director": [
    {
      "code": [감독 ID],
      "name": [감독 이름]
    }
  ],
  "actor": [
    {
      "code": [배우 ID],
      "name": [배우 이름]
    }
  ],
  "story": [줄거리],
  "movie_img": [영화 이미지],
  "stillcut_set": [
    {
      "stiicut_img": [스틸컷 1]
    },
    {
      "stiicut_img": [스틸컷 2]
    },
    {
      "stiicut_img": [스틸컷 3]
    },
    {
      "stiicut_img": [스틸컷 4]
    },
    {
      "stiicut_img": [스틸컷 5]
    }
  ],
  "comment": [
    "user": {
      "email": [user 이메일],
      "nickname": [user nickname]
   },
   "comment": [user comment]
  ]
  "score": [영화 평점],
  "viewer": [누적 관객수],
  "first_run_date": [영화 개봉일],
  "nation_code": [국가]
}
>

#### Movie Search
> return되는 형태는 위의 Movie Detail과 같습니다.<br>
> 현재는 영화 제목만 검색합니다.<br><br>
> 요청 : **GET**<br>
> url : /api/movie/search/?q=[검색어]<br>