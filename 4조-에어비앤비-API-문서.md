### AIRBNB 4조 API 문서

https://hackmd.io/yVvCcxdxTC-MAft6x9ViwA?both

- 첫 화면은 로그인으로, 로그인한 사용자
- authorization header에 토큰 담아서 로그인 정보 받음

1. 첫 화면
    - GET api/airbnb/main (미정)
    - GET api/airbnb/homes?checkin=2020-05-23&checkout=2020-05-31&adults=8&children=10&infants=1&price_min=12345&price_max=87654&search=검색어
    - 첫 화면 Api와 검색 Api 분리할 것인지 아닌지
    - 쿼리 파라미터는 옵셔널?
    - 데이터 
        ```
        {
            "id": 1,
            "images": [
            "image1",
            "image2",
            "image3"
                ],
            "name": "한강 전망",
            "badge": "슈퍼 호스트",
            "roomType": "아파트 전체",
            "bedroomCount": 2,
            "rate": 4.5,
            "reviewCount": 200,
            "favorite": false
        }
        ```


2. 달력 (체크인/체크아웃 선택)
    - 날짜 선택 후 완료 누르면 바로 필터링된 데이터 응답

3. 가격
    - GET api/airbnb/prices?checkin=2020-05-23&checkout=2020-05-31&adults=8&children=10&infants=1&price_min=12345&price_max=87654&search=검색어
    - 데이터
        ```
        {
        "min_price" : 10000,
        "max_price" : 90000,
        "average_price" : 50000,
        "distribution" : [
            {"price": 10000,
             "count": 10}, 
            {"price": 20000,
             "count": 2},
            {"price": 30000,
             "count": 8}
            ]
        }
        ```
        
4. 상세화면 
    - GET api/airbnb/homes/{id}
    - 데이터 
        ```
        {
            "id": 1,
            "images": [
            "image1",
            "image2",
            "image3"
                ],
            "name": "한강 전망",
            "location": "서울",
            "originalPrice": 234534,
            "salePrice": 178976,
            "hostName": "조현지",
            "hostImage": "img",
            "badge": "슈퍼 호스트",
            "roomType": "아파트 전체",
            "guestCount": 2,
            "bedroomCount": 2,
            "bedCount": 4,
            "bathCount:" 12
            "info": [
                {"tag": "집 전체",
                 "description": "로프트 전체를 단독으로 사용하시                    게 됩니다.
                    "},
                {"tag": "셀프 체크인",
                 "description": "최근 숙박한 게스트 중 95%가 체크인 과정에 별점 5점을 준 숙소입니다."},
                {"tag": "높은 청결도",
                 "description": "최근 게스트 12명이 이 숙소가 티 없이 깨끗하다고 후기를 남겼습니다."}
            ] 
            "rate": 4.5,
            "reviewCount": 200,
            "favorite": false
        }
        ```
        
5. 즐겨찾기
    - GET api/airbnb/favorites
    - 데이터 
        ```
        {
            "id": 1,
            "images": [
            "image1",
            "image2",
            "image3"
                ],
            "title": "한강 전망",
            "badge": "슈퍼 호스트",
            "roomType": "아파트 전체",
            "bedroomCount": 2,
            "rate": 4.5,
            "reviewCount": 200,
            "favorite": false
        }
        ```
        
6. 즐겨찾기 추가
    - POST api/airbnb/favorite/homes/{id}


7. 즐겨찾기 삭제
    - DELETE api/airbnb/favorite/homes/{id}

8. 예약
    - POST api/airbnb/reservation/homes/{id}?checkin=2020-05-23&checkout=2020-05-31&adults=8&children=10&infants=1


9. 예약 화면
    - GET

10. 예약 상세
    - GET 

11. 예약 취소
    - DELETE 