### JWT Token 만료시 요청

> 이종찬

| Method | URL            | Description               |
| ------ | -------------- | ------------------------- |
| GET    | /user/jwttoken | JWT Token 만료시 요청 API |



- 요청 헤더

  ```javascript
  Content-Type : application/json
  
  authorization
  
  refreshtoken
  ```

- 파라미터

  ```javascript
  
  ```

- 응답 성공

  ```javascript
  // 200
  {
      "message": "Success",
      "data": {
          "authorization": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWR4IjoxLCJpYXQiOjE1NjI1OTM3NDUsImV4cCI6MTU2MzkwNzc0NX0.XDahk9XAGXabrYI6DSNS2xYUwu1ZeEqwMYUDZ3FgCw8",
          "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWR4IjoxLCJpYXQiOjE1NjI1OTM3NDUsImV4cCI6MTU5NDEyOTc0NX0.6SC1IioossWulz-wCNKW3VLIyNyhuj8XklzDp5ohP-I"
      }
  }
  ```

- 응답 실패

  ```javascript
  // 401
  {
      "message": "expired refreshtoken"
  }
  ```

  ```javascript
  
  ```

  ```javascript
  
  ```
