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
&nbsp;
# 모집글 보기
### GET /recruitment/{recruitmentId}
**Request**
```
http://localhost:8080/recruitment/1
```
**Response**
```json
Body
{
    "title": "title",
    "content": "content",
    "state": "RECRUITING",
    "postUser": {
        "userId": 1,
        "userName": "name"
    },
    "categories": [
        "프로젝트",
        "웹",
        "Java",
        "MySQL"
    ],
    "members": [
        {
            "recruitField": "백엔드",
            "currentCount": 0,
            "totalCount": 5
        },
        {
            "recruitField": "프론트엔드",
            "currentCount": 0,
            "totalCount": 5
        }
    ]
}
```

# 모집글 등록
### POST /recruitment/
**Request**
```json
Body
{
    
}
```
**Response**
```json
201 CREATED
{
    
}
```

# 모집글 수정
### POST /recruitment/
**Request**
```json
Body
{
    
}
```
**Response**
```json
201 CREATED
{
    
}
```

# 모집글 삭제
### POST /recruitment/
**Request**
```json
Body
{
    
}
```
**Response**
```json
201 CREATED
{
    
}
```

# 모집글 상태 변경
### POST /recruitment/
**Request**
```json
Body
{
    
}
```
**Response**
```json
201 CREATED
{
    
}
```