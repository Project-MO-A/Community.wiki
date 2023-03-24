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
### POST /user/login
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
### POST /recruitment
**Request**
```json
Body
{
    "title": "title",
    "content": "content",
    "memberFields": [
        {
            "field": "백엔드",
            "total": 3
        },
        {
            "field": "프론트엔드",
            "total": 3
        }
    ],
    "categories": [
        "프로젝트",
        "웹",
        "Java",
        "MySQL"
    ]
}
```
**Response**
```json
201 CREATED
{
    2
}
```

# 모집글 수정
### PATCH /recruitment/{recruitmentId}
**Request**
```json
Body
{
    "title": "udate title",
    "content": "update content",
    "state": 2,
    "memberFields": [
        {
            "field": "디자이너",
            "total": 1
        },
        {
            "field": "백엔드",
            "total": 3
        },
        {
            "field": "프론트엔드",
            "total": 3
        }
    ],
    "categories": [
        "프로젝트",
        "node.js",
        "MySQL",
        "AWS"
    ]
}
```
**Response**
```json
200 OK
{
    1
}
```

# 모집글 상태 변경
### POST /recruitment/{recruitmentId}?statusCode=
**Request**
```
/recruitment/1?statusCode=2
```
**Response**
```json
200 OK
{
    "COMPLETE"
}
```

# 모집글 삭제
### DELETE /recruitment/{recruitmentId}
**Request**
```
http://localhost:8080/recruitment/2
```
**Response**
```json
200 OK
{
    2
}
```