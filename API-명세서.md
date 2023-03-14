# 회원 가입
### POST /user/sign-up
**Request**
```json
Body
{
    "email" : "userId@email.com"
    "password" : "password"
    "name" : "name"
    "nickname" : "nickname"
    "details" : "user detail info"
    "locationLatitude" : 24.124355
    "locationLongitude" : 25.30192
}
```
**Response**
```json
201 CREATED
{
    "email" : "userId@email.com"
}
```
# 로그인
### POST /form-login
**Request**
```json
Body
{
    "email" : "userId@email.com",
    "password" : "password"
}
```
**Response**
```json
Header
{
    "Authorization" : "accessToken"
    "AuthorizationRefresh" : "refreshToken"
}
```