### * 집은 149개 있습니다. 따라서 houseId 149번까지만 조회할 수 있습니다.
***

### 1. 사용자가 조건을 입력했을 때 조건에 해당하는 집들을 리턴하는 API 
 - GET) http://192.168.1.5:8080/api/airbnb/houses 
 
### 2. 집 하나를 클릭했을 때 상세정보를 리턴하는 API
 - GET) http://192.168.1.5:8080/api/airbnb/houses/{houseId}/details

### 4. 집을 예약하는 API
 - POST) http://192.168.1.5:8080/api/airbnb/houses/{houseId}/reserve

### 5. 집을 즐겨찾기하는 API
 - POST) http://192.168.1.5:8080/api/airbnb/houses/{houseId}/bookmark

### 6. 즐겨찾기한 집 목록을 리턴하는 API (
 - GET)  http://192.168.1.5:8080/api/airbnb/users/{userId}/reservations

### 7. 예약을 취소하는 API
 - DELETE) http://192.168.1.5:8080/api/airbnb/reservations/{bookingId}/cancel

