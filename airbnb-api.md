### * 집은 149개 있습니다. 따라서 houseId 149번까지만 조회할 수 있습니다.
***
http://52.78.186.18:8080/api/airbnb/houses


### 1. 사용자가 조건을 입력했을 때 조건에 해당하는 집들을 리턴하는 API 
 - GET) http://52.78.186.18:8080/api/airbnb/houses   
#### 쿼리 파라미터 예시
```
  checkin : 2020-10-01
  checkout : 2020-10-03
  adults : 1
  children : 1
  infants : 0
  min_price : 0
  max_price : 100000
  search : new
``` 

   
 ```
 [
   {
      "houseId":1,
      "images":[
         "https://a2.muscache.com/im/pictures/9dc1cb72-60a5-45f8-a9c9-75f149b85d02.jpg?aki_policy=large\r",
         "https://a2.muscache.com/im/pictures/e6ffb84e-b386-4b48-9b00-7d7e65ca1584.jpg?aki_policy=large\r",
         "https://a2.muscache.com/im/pictures/3cef9e2e-25a6-49c5-aa86-c705c5c7cc67.jpg?aki_policy=large\r",
         "https://a0.muscache.com/im/pictures/42406933/7f25f69b_original.jpg?aki_policy=large\r",
         "https://a2.muscache.com/im/pictures/256ae775-e25b-4d99-8cd7-00855ce251f8.jpg?aki_policy=large\r"
      ],
      "houseName":"Stylish Queen Anne Apartment",
      "hostIsSuper":false,
      "roomType":"Entire home/apt",
      "bedRoomCount":1,
      "rate":95,
      "reviewCount":207,
      "favorite":false,
      "latitude":47.6363,
      "longitude":-122.371
   },
   {
      "houseId":2,
      "images":[
         "https://a1.muscache.com/im/pictures/89438360/ad8d6e7b_original.jpg?aki_policy=large\r",
         "https://a2.muscache.com/im/pictures/24731791/1bf3bc7c_original.jpg?aki_policy=large\r",
         "https://a2.muscache.com/im/pictures/79747964/7e73da70_original.jpg?aki_policy=large\r",
         "https://a2.muscache.com/im/pictures/c13e5ae7-7b09-42e3-b16f-331795400a93.jpg?aki_policy=large\r",
         "https://a2.muscache.com/im/pictures/100311920/8a1547f9_original.jpg?aki_policy=large\r"
      ],
      "houseName":"Bright & Airy Queen Anne Apartment",
      "hostIsSuper":true,
      "roomType":"Entire home/apt",
      "bedRoomCount":1,
      "rate":96,
      "reviewCount":43,
      "favorite":false,
      "latitude":47.6391,
      "longitude":-122.366
   },
   {
      "houseId":3,
      "images":[
         "https://a0.muscache.com/im/pictures/47793675/5065e764_original.jpg?aki_policy=large\r",
         "https://a2.muscache.com/im/pictures/1fc884a3-a737-4267-83d5-ef8038c0e2fe.jpg?aki_policy=large\r",
         "https://a2.muscache.com/im/pictures/2770f5e1-2dc5-40f8-9e16-6d9980db60e2.jpg?aki_policy=large\r",
         "https://a2.muscache.com/im/pictures/930c78b2-fc34-4c12-990c-e517179fb209.jpg?aki_policy=large\r",
         "https://a2.muscache.com/im/pictures/52002df2-6e03-4d19-ba9b-5fe8bfeb53dc.jpg?aki_policy=large\r"
      ],
      "houseName":"New Modern House-Amazing water view",
      "hostIsSuper":false,
      "roomType":"Entire home/apt",
      "bedRoomCount":5,
      "rate":97,
      "reviewCount":20,
      "favorite":false,
      "latitude":47.6297,
      "longitude":-122.369
   },
   {
      "houseId":10,
      "images":[
         "https://a2.muscache.com/im/pictures/df3936c4-c9f8-47f3-80ab-8b0ced4c1c5e.jpg?aki_policy=large\r",
         "https://a2.muscache.com/im/pictures/e1b627b0-0759-45a4-9b9d-adcb88548653.jpg?aki_policy=large\r",
         "https://a2.muscache.com/im/pictures/c9c72afe-ffa6-4138-aed2-f90886ecc3a9.jpg?aki_policy=large\r",
         "https://a2.muscache.com/im/pictures/e1447e1b-2860-49b8-814a-0cafaec216cb.jpg?aki_policy=large\r",
         "https://a2.muscache.com/im/pictures/1b272a66-798d-45c8-b1b6-094974829302.jpg?aki_policy=large\r"
      ],
      "houseName":"Airy + Bright Queen Anne Apartment",
      "hostIsSuper":true,
      "roomType":"Entire home/apt",
      "bedRoomCount":1,
      "rate":97,
      "reviewCount":32,
      "favorite":false,
      "latitude":47.6375,
      "longitude":-122.367
   }
]
```
 
### 2. 집 하나를 클릭했을 때 상세정보를 리턴하는 API
 - GET) http://52.78.186.18:8080/api/airbnb/houses/{houseId}/details

```
{
   "houseId":1,
   "images":[
      "https://a2.muscache.com/im/pictures/9dc1cb72-60a5-45f8-a9c9-75f149b85d02.jpg?aki_policy=large\r",
      "https://a2.muscache.com/im/pictures/e6ffb84e-b386-4b48-9b00-7d7e65ca1584.jpg?aki_policy=large\r",
      "https://a2.muscache.com/im/pictures/3cef9e2e-25a6-49c5-aa86-c705c5c7cc67.jpg?aki_policy=large\r",
      "https://a0.muscache.com/im/pictures/42406933/7f25f69b_original.jpg?aki_policy=large\r",
      "https://a2.muscache.com/im/pictures/256ae775-e25b-4d99-8cd7-00855ce251f8.jpg?aki_policy=large\r"
   ],
   "houseName":"Stylish Queen Anne Apartment",
   "address":"Gilman Dr W  Seattle  WA 98119  United States",
   "originalPrice":850,
   "salePrice":850,
   "hostName":"Maija",
   "hostImage":"https://a0.muscache.com/ac/users/956883/profile_pic/1318103129/original.jpg?interpolation=lanczos-none&resize=225:*&output-format=jpg&output-quality=70",
   "hostIsSuper":false,
   "roomType":"Entire home/apt",
   "guestCount":4,
   "bedRoomCount":1,
   "bedCount":1,
   "bathCount":1,
   "badge":{
      "cancellationPolicy":"moderate",
      "transit":"",
      "hostResponseTime":"within a few hours",
      "amenities":"TV, Cable TV ,Internet, Wireless Internet , Air Conditioning ,Kitchen,Heating, Family/Kid Friendly ,Washer,Dryer\r"
   },
   "rate":95,
   "reviewCount":207,
   "favorite":false
}
```

### 4. 집을 예약하는 API
 - POST) http://52.78.186.18:8080/api/airbnb/houses/{houseId}/reserve

#### 쿼리 파라미터 예시
```
  checkin : 2020-10-01
  checkout : 2020-10-03
  adults : 1
  children : 1
  infants : 0
``` 

### 5. 집을 즐겨찾기하는 API
 - POST) http://52.78.186.18:8080/api/airbnb/houses/{houseId}/bookmark

### 6. 즐겨찾기한 집 목록을 리턴하는 API (
 - GET)  http://52.78.186.18:8080/api/airbnb/users/{userId}/reservations

```
[
   {
      "houseId":2,
      "images":[
         "https://a1.muscache.com/im/pictures/89438360/ad8d6e7b_original.jpg?aki_policy=large\r",
         "https://a2.muscache.com/im/pictures/24731791/1bf3bc7c_original.jpg?aki_policy=large\r",
         "https://a2.muscache.com/im/pictures/79747964/7e73da70_original.jpg?aki_policy=large\r",
         "https://a2.muscache.com/im/pictures/c13e5ae7-7b09-42e3-b16f-331795400a93.jpg?aki_policy=large\r",
         "https://a2.muscache.com/im/pictures/100311920/8a1547f9_original.jpg?aki_policy=large\r"
      ],
      "houseName":"Bright & Airy Queen Anne Apartment",
      "hostIsSuper":true,
      "roomType":"Entire home/apt",
      "bedRoomCount":1,
      "rate":96,
      "reviewCount":43,
      "favorite":true,
      "latitude":47.6391,
      "longitude":-122.366
   },
   {
      "houseId":10,
      "images":[
         "https://a2.muscache.com/im/pictures/df3936c4-c9f8-47f3-80ab-8b0ced4c1c5e.jpg?aki_policy=large\r",
         "https://a2.muscache.com/im/pictures/e1b627b0-0759-45a4-9b9d-adcb88548653.jpg?aki_policy=large\r",
         "https://a2.muscache.com/im/pictures/c9c72afe-ffa6-4138-aed2-f90886ecc3a9.jpg?aki_policy=large\r",
         "https://a2.muscache.com/im/pictures/e1447e1b-2860-49b8-814a-0cafaec216cb.jpg?aki_policy=large\r",
         "https://a2.muscache.com/im/pictures/1b272a66-798d-45c8-b1b6-094974829302.jpg?aki_policy=large\r"
      ],
      "houseName":"Airy + Bright Queen Anne Apartment",
      "hostIsSuper":true,
      "roomType":"Entire home/apt",
      "bedRoomCount":1,
      "rate":97,
      "reviewCount":32,
      "favorite":true,
      "latitude":47.6375,
      "longitude":-122.367
   },
   {
      "houseId":33,
      "images":[
         "https://a2.muscache.com/im/pictures/103231881/94543500_original.jpg?aki_policy=large\r",
         "https://a2.muscache.com/im/pictures/2dd17a35-5d52-4aa3-8de1-d7d040a0bd5e.jpg?aki_policy=large\r",
         "https://a2.muscache.com/im/pictures/93094876/6ef19f1a_original.jpg?aki_policy=large\r",
         "https://a2.muscache.com/im/pictures/26e6cb7f-c4ee-4bea-98ca-9e34e04478bb.jpg?aki_policy=large\r",
         "https://a2.muscache.com/im/pictures/0eccc69d-9842-4fda-bd96-876c6a12651d.jpg?aki_policy=large\r"
      ],
      "houseName":"1914 Stunner View Ocean Mountain",
      "hostIsSuper":false,
      "roomType":"Entire home/apt",
      "bedRoomCount":3,
      "rate":88,
      "reviewCount":8,
      "favorite":true,
      "latitude":47.6406,
      "longitude":-122.373
   }
]
```

### 7. 예약을 취소하는 API
 - DELETE) http://52.78.186.18:8080/api/airbnb/reservations/{bookingId}/cancel

### 8. 예약한 집 목록을 리턴하는 APi
- GET) http://52.78.186.18:8080/api/airbnb/users/{userId}/reservations

```
{
   "bookingId":6,
   "roomType":"Entire home/apt",
   "url":"https://a0.muscache.com/im/pictures/47793675/5065e764_original.jpg?aki_policy=large\r",
   "checkInDate":"2020-05-02",
   "checkOutDate":"2020-05-04",
   "guestCount":10,
   "originalPrice":9750,
   "salePrice":9750,
   "reviewCount":20,
   "rate":97,
   "nightCount":10,
   "roomCharge":97500,
   "cleaningFee":3000,
   "serviceFee":7800,
   "taxes":9750,
   "total":118050
}
```