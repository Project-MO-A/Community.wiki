# 참고
로그인 후 작업들
**Request**
```json
Header
{
    "Authorization" : "accessToken"
    "AuthorizationRefresh" : "refreshToken"
}
```  

# 메인 홈화면

**📌검색 파라미터**
```java
page: 조회할 페이지 번호 (1부터 시작)   [ex) page=1]
size: 한 번에 불러올 데이터 개수        [ex) size=5]
sort: 정렬 조건 (생략시 최신순 정렬)    [ex) sort=createdDate,desc]

// 검색 조건
category: 카테고리 (정확히 일치)   [ex) category=어학]
title: 제목        (글자 포함)    [ex) title=스터디 모집]
tag: 태그          (글자 포함)    [ex) tag=백엔드]
stateCode: 모집글 상태 코드       [ex) stateCode=1]
daysAgo: N일전에 작성된 글        [ex) daysAgo=3]

// 정렬 조건
createdDate: 글 생성일
modifiedDate: 글 수정일 

desc: 내림차순
asc: 오름차순
```

## 검색 조건에 맞는 하나의 글 검색
### GET /recruitment/search/one
**Request**
```
http://localhost:8080/recruitment/search/one?stateCode=1&title=토이프로젝트 프로젝트 모집 인원 구합니다&category=취미
```
**Response**
```json
201 OK
{
  "id": 21,
  "title": "토이프로젝트 프로젝트 모집 인원 구합니다!!!!",
  "author": "kai",
  "createdDate": "2023-04-13 21:29:24 PM",
  "recruitStatus": "모집중",
  "category": "취미",
  "tags": [
    "독서",
    "교양",
    "힐링",
    "자기개발"
  ],
  "totalCount": 7,
  "approvedCount": 0,
  "profileImage": null,
  "replyCount": 0
}
```

## 검색 조건에 맞는 여러개의 글 검색 (페이지 번호 포함)
### GET /recruitment/search/page
**Request**
```
http://localhost:8080/recruitment/search/page?page=1&size=2&sort=createdDate,desc&title=프로젝트&category=프로그래밍

검색되는 전체 모집글 개수 - 10
```
**Response**
```json
201 OK
{
  "content": [
    {
      "id": 10,
      "title": "프로젝트 인원 모집 10",
      "author": "kai",
      "createdDate": "2023-04-13 21:38:49 PM",
      "recruitStatus": "진행중",
      "category": "프로그래밍",
      "tags": [
        "백엔드",
        "DevOps",
        "Infra",
        "Java",
        "CI/CD"
      ],
      "totalCount": 9,
      "approvedCount": 0,
      "profileImage": null,
      "replyCount": 0
    },
    {
      "id": 9,
      "title": "프로젝트 인원 모집 9",
      "author": "kai",
      "createdDate": "2023-04-13 21:38:49 PM",
      "recruitStatus": "모집중",
      "category": "프로그래밍",
      "tags": [
        "백엔드",
        "DevOps",
        "Infra",
        "Java",
        "CI/CD"
      ],
      "totalCount": 9,
      "approvedCount": 0,
      "profileImage": null,
      "replyCount": 0
    }
  ],
  "sort": {
    "sorted": true,
    "direction": "DESC",
    "orderProperty": "createdDate"
  },
  "currentPage": 1,
  "size": 2,
  "first": true,
  "last": false,
  "totalElement": 10,
  "totalPage": 5
}
```

## 검색 조건에 맞는 여러개의 글 검색 (페이지 번호 X)
- 무한 스크롤에 사용하시면 됩니다 (last 가 false일 경우 다음 page 조회 가능)
### GET /recruitment/search/slice
**Request**
```
http://localhost:8080/recruitment/search/slice?page=2&size=2&sort=createdDate,desc&title=프로젝트&category=프로그래밍

검색되는 전체 모집글 개수 - 10
```
**Response**
```json
201 OK
{
  "content": [
    {
      "id": 8,
      "title": "프로젝트 인원 모집 8",
      "author": "kai",
      "createdDate": "2023-04-13 21:47:06 PM",
      "recruitStatus": "모집중",
      "category": "프로그래밍",
      "tags": [
        "백엔드",
        "DevOps",
        "Infra",
        "Java",
        "CI/CD"
      ],
      "totalCount": 9,
      "approvedCount": 0,
      "profileImage": null,
      "replyCount": 0
    },
    {
      "id": 7,
      "title": "프로젝트 인원 모집 7",
      "author": "kai",
      "createdDate": "2023-04-13 21:47:06 PM",
      "recruitStatus": "진행중",
      "category": "프로그래밍",
      "tags": [
        "백엔드",
        "DevOps",
        "Infra",
        "Java",
        "CI/CD"
      ],
      "totalCount": 9,
      "approvedCount": 0,
      "profileImage": null,
      "replyCount": 0
    }
  ],
  "sort": {
    "sorted": true,
    "direction": "DESC",
    "orderProperty": "createdDate"
  },
  "currentPage": 2,
  "size": 2,
  "first": false,
  "last": false
}
```

## 인기 글 (10개 목록)
### GET /home/recruitment/popular
**Request**
/home/recruitment/popular?page=1&size=2
**Response**
```json
200 OK
Body
{
    "content": [
    {
            "id" : "1",
            "title" : "title1",
            "author" : "username1",
            "createDate" : "2023-04-01",
            "recruitStatus" : "모집중",
            "category" : "프로그래밍",
            "tags" : [
                "tag1",
                "tag2"
            ],
            "totalCount" : 10,
            "approvedCount" : 5,
            "profileImage" : "image", // 추후 이미지 기능 추가 후 변경 예정
            "replyCount" : 5
        }
    ],
    "pageResponse": {
        "first": true,
        "last": true,
        "currentPage": 0,
        "size": 12,
        "sort": {
            "empty": true,
            "sorted": false,
            "unsorted": true
        },
        "hasNext": false
    }
}
```

## 추천 글
### GET /home/recruitment/recommend

**Response**
```json
200 OK
Body
{
    "value" : [
        {
            "id" : "1",
            "title" : "title1",
            "author" : "username1",
            "createDate" : "2023-04-01",
            "recruitStatus" : "모집중",
            "category" : "프로그래밍",
            "tags" : [
                "tag1",
                "tag2"
            ],
            "totalCount" : 10,
            "approvedCount" : 5,
            "profileImage" : "image", // 추후 이미지 기능 추가 후 변경 예정
            "replyCount" : 5
        },
        {
            "id" : "2",
            "title" : "title2",
            "author" : "username1",
            "createDate" : "2023-04-04",
            "recruitStatus" : "모집중",
            "category" : "프로그래밍",
            "tags" : [
                "tag1",
                "tag2"
            ],
            "totalCount" : 10,
            "approvedCount" : 5,
            "profileImage" : "image", // 추후 이미지 기능 추가 후 변경 예정
            "replyCount" : 5
        }
    ]
}
```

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

# 회원 탈퇴
### DELETE /user/withdraw
**Response**
```json
200 OK
```
# 유저 정보 수정
### PUT /user/info

**Request**
```json
{
    "email" : "user@email.com",
    "name" : "user",
    "nickname" : "nickname",
    "locationLatitude" : 23.43,
    "locationLongitude" : 34.54,
    "details" : "user details",
    "interests" : [
        "content1",
        "content2"
    ],
    "links" : [
        "link1",
        "link2"
    ]
}
```

# 비밀번호 변경
### POST /user/pw
**Request**
```json
{
    "email" : "user@email.com",
    "currentPassword" : "currentPassword"
    "newPassword" : "newPassword"
}
```

# 유저 기본 정보
### GET /user/info/profile?userId=
**Request Param**
userId - type : Long, optional
**Response**
```json
200 OK
Body
{
    "email" : "userId@email.com",
    "name" : "username",
    "nickname" : "nickname"
    "locationLatitude" : 34.545,
    "locationLongitude" : 34.545234,
    "popularity" : {
        "rate" : 2.3,
        "count" : 3
    },
    "details" : "details",
    "interests" : [
        "백엔드",
        "자바"
    ],
    "link" : [
         "https://github.com"
    ]
}
```

# 유저 작성 글
### GET /user/info/writing
**Response**
```json
200 OK
Body
{
    "value" : [
        {
            "id" : "1",
            "title" : "title1",
            "author" : "username1",
            "createDate" : "2023-04-01",
            "recruitStatus" : "모집중",
            "category" : "프로그래밍",
            "tags" : [
                "tag1",
                "tag2"
            ],
            "totalCount" : 10,
            "approvedCount" : 5,
            "profileImage" : "image", // 추후 이미지 기능 추가 후 변경 예정
            "replyCount" : 5
        },
        {
            "id" : "2",
            "title" : "title2",
            "author" : "username1",
            "createDate" : "2023-04-04",
            "recruitStatus" : "모집중",
            "category" : "프로그래밍",
            "tags" : [
                "tag1",
                "tag2"
            ],
            "totalCount" : 10,
            "approvedCount" : 5,
            "profileImage" : "image", // 추후 이미지 기능 추가 후 변경 예정
            "replyCount" : 5
        }
    ]
}
```

# 유저 활동 내역
### GET /user/info/activity
**Response**
```json
200 OK
Body
{
    "approvedProjects" : {
        "CONCURRENT" : [
            {
                "title" : "title1"
            }
        ],
        "FINISH" : []
    },
    "etcProjects" : [
        {
            "title" : "title2",
            "field" : "백엔드"
            "status" : "대기중"
        }
    ]
}
```

# 유저 관심 글
### GET /user/info/concern
**Response**
```json
200 OK
Body
{
    "value" : [
        {
            "id" : "1",
            "title" : "title1",
            "author" : "username1",
            "createDate" : "2023-04-01",
            "recruitStatus" : "모집중",
            "category" : "프로그래밍",
            "tags" : [
                "tag1",
                "tag2"
            ],
            "totalCount" : 10,
            "approvedCount" : 5,
            "profileImage" : "image", // 추후 이미지 기능 추가 후 변경 예정
            "replyCount" : 5
        },
        {
            "id" : "2",
            "title" : "title2",
            "author" : "username1",
            "createDate" : "2023-04-04",
            "recruitStatus" : "모집중",
            "category" : "프로그래밍",
            "tags" : [
                "tag1",
                "tag2"
            ],
            "totalCount" : 10,
            "approvedCount" : 5,
            "profileImage" : "image", // 추후 이미지 기능 추가 후 변경 예정
            "replyCount" : 5
        }
    ]
}
```

# 사용자 링크 추가
### POST /user/link?uri=

```json
201 created
Body
{
    "value" : 1
}
```

&nbsp;
# 모집글 보기
```java
enum Category {
    LANGUAGE("어학"),
    PROGRAMMING("프로그래밍"),
    EMPLOYMENT("취업"),
    HOBBY("취미"),
    CERTIFICATE("자격증"),
    EXAMINATION("고시"),
    INTERVIEW("면접"),
    AUTONOMY("자율"),
    ETC("기타")
    ;
}
```
### GET /recruitment/{recruitmentId}
**Request**
```
http://localhost:8080/recruitment/1
```
**Response**
```json
Body
{
    "recruitInfo": {
        "title": "project 모집",
        "content": "project 인원 모집합니다",
        "state": 1,
        "category": "프로그래밍",
        "postUser": {
            "userId": 1,
            "userName": "name"
        },
        "tags": [
            "프론트",
            "자바스크립트"
        ],
        "members": [
            {
                "recruitMemberId": 1,
                "recruitField": "backend",
                "currentCount": 0,
                "totalCount": 2
            },
            {
                "recruitMemberId": 2,
                "recruitField": "frontend",
                "currentCount": 0,
                "totalCount": 2
            },
            {
                "recruitMemberId": 3,
                "recruitField": "LEADER",
                "currentCount": 1,
                "totalCount": 1
            }
        ]
    },
    "repliesInfo": {
        "info": [
            {
                "replyId": 1,
                "userId": 1,
                "author": "nickname",
                "content": "안녕하세요",
                "createDate": "2023-04-18 20:37:54 PM",
                "subReplies": [
                    {
                        "replyId": 2,
                        "userId": 1,
                        "author": "nickname",
                        "content": "안녕하세요",
                        "createDate": "2023-04-18 20:37:58 PM",
                        "subReplies": [
                            {
                                "replyId": 3,
                                "userId": 1,
                                "author": "nickname",
                                "content": "안녕하세요",
                                "createDate": "2023-04-18 20:37:59 PM",
                                "subReplies": []
                            }
                        ]
                    }
                ]
            },
            {
                "replyId": 4,
                "userId": 1,
                "author": "nickname",
                "content": "안녕하세요",
                "createDate": "2023-04-18 20:38:01 PM",
                "subReplies": [
                    {
                        "replyId": 5,
                        "userId": 1,
                        "author": "nickname",
                        "content": "안녕하세요",
                        "createDate": "2023-04-18 20:38:04 PM",
                        "subReplies": []
                    }
                ]
            }
        ]
    }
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
    "categoryName": "PROGRAMMING"
    "tags": [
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

# 모집글 좋아요 신청
### POST /recruitment/{recruitmentId}/concern

**Response**
```json
{
    "value" : 1
}
```

# 모집글 좋아요 삭제
### DELETE /recruitment/{recruitmentId}/concern

**Response**
```json
{
    "value" : 1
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
            "recruitMemberId": '' 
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

**recruitMemberId** 설명
```
memberFields의 recruitMemberId는 새롭게 추가되는 신청 분야일 경우 null이나 값을 입력하지 않으시면 되고
기존 신청 분야를 수정하는 경우는 기존 recruitMemberId를 입력해서 요청해주시면 됩니다.
```

**Response**
```json
200 OK
{
    1
}
```

# 모집글 상태 변경
### POST /recruitment/{recruitmentId}?status=
- **statusCode**: 모집글 상태 
```java
enum RecruitStatus {
    RECRUITING(1, "모집중"),
    CONCURRENT(2, "진행중"),
    FINISH(3, "종료");
}
```
**Request**
```url
URL
/recruitment/1?statusCode=2
```
**Response**
```json
200 OK
{
    "CONCURRENT"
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

# 모집글 참여 신청
### POST /recruitment/{recruitmentId}/apply?position=
**Request**
```
http://localhost:8080/recruitment/2/apply?position=
```
**Response**
```json
201 OK
{
    "value" : "PENDING"
}
```

<br>
</br>

# 모집글 취소 신청
### POST/recruitment/{recruitmentId}/cancel
**Request**
```
http://localhost:8080/recruitment/2/cancel
```
**Response**
```json
200 OK
{
    "value" : 1
}
```

<br>
</br>

# 모집글 댓글 작성
### POST /recruitment/{recruitmentId}/reply?content=&parent

**Request Params**
- content : 댓글 내용 (mandatory)
- parent : 상위 댓글 아이디(optional)

Ex)
> /recruitment/1/reply?content=안녕하세요
> /recruitment/1/reply?content=안녕하세요&parent=1

**Response**
```json
{
    "value" : 1
}
```

# 모집글 댓글 수정
### PUT /recruitment/{recruitmentId}/reply/{replyId}

**Request**
```json
{
    "content" : "update content"
}
```

**Response**
```json
{
    "value" : 1
}
```

# 모집글 댓글 삭제
### DELETE /recruitment/{recruitmentId}/reply/{replyId}

**Response**
```json
{
    "value" : 1
}
```

# 공지글 작성
### POST /recruitment/{recruitmentId}/notice
- **recruitmentId** : 모집글 ID

**Request**
```json
{
    "content" : "content",
    "checkVote" : true
}
```
**Response**
공지글 아이디
```json
{
    "value" : 1
}
```

# 공지글 수정
### Patch /recruitment/{recruitmentId}/notice/{noticeId}
- **recruitmentId** : 모집글 ID
- **noticeId** : 공지글 ID

**Request**
```json
{
    "content" : "content",
    "checkVote" : true
}
```
**Response**
공지글 아이디
```json
{
    "value" : 1
}
```

# 공지글 삭제
### DELETE /recruitment/{recruitmentId}/notice
- **recruitmentId** : 모집글 ID
- **noticeId** : 공지글 ID

**Response**
공지글 아이디
```json
{
    "value" : 1
}
```

# 공지글 전체 조회
### GET /recruitment/{recruitmentId}/notice
- **recruitmentId** : 모집글 ID

**Response**
공지글 아이디
```json
{
    "notices": [
        {
            "noticeId": 1,
            "content": "content",
            "createdAt": "23.04.18",
            "members": {
                "ATTENDANCE": [
                    "member1",
                    "member4",
                ],
                "NONATTENDANCE": [
                    "member3"
                ],
                "NONE": [
                    "member2"
                ]
            }
        }
    ]
}
```

# 참석 투표
### POST /recruitment/{recruitmentId}/notice/{noticeId}/vote/{attendance}
- **recruitmentId** : 모집글 ID
- **noticeId** : 공지글 ID
- **attendance** : 참석 여부 ("ATTENDANCE", "NONATTENDANCE", "NONE")

**Response**
참석자 등록 번호
```json
{
    "value" : 1
}
```

# 🤵 Admin
## 신청 멤버 조회
### GET /recruitment/{recruitmentId}/apply/members?statusCode=
- **recruitmentId** : 모집글 ID
- **statusCode**: 신청 멤버 상태 (대기중, 거절, 강퇴 ..)
```java
enum ApprovalStatus {
    PENDING(1, "대기중"),
    APPROVED(2, "승인"),
    REFUSE(3, "거절"),
    KICK(4, "강퇴");
}
```

**Request**
- ex) 1번 모집글에서 신청 멤버의 상태가 '대기중'인 멤버 조회
```url
URI
/recruitment/1/apply/members?statusCode=1
```

**Response**
```json
200 OK
[
    {
        "userId": 2,
        "applyId": 2,
        "nickname": "nickname2",
        "recruitField": "백엔드",
        "status": "대기중"
    },
    {
        "userId": 3,
        "applyId": 3,
        "nickname": "nickname3",
        "recruitField": "프론트엔드",
        "status": "대기중"
    }
]
```
<br>

## 신청 멤버 상태 변경 (승인, 거절, 강퇴, [‘대기중’으로 변환 불가])
### POST /recruitment/{recruitmentId}/apply/{applyId}?statusCode=
- **applyId** : 신청 멤버 ID
- **statusCode**: 신청 멤버 상태 (대기중, 거절, 강퇴 ..)
```java
enum ApprovalStatus {
    PENDING(1, "대기중"),
    APPROVED(2, "승인"),
    REFUSE(3, "거절"),
    KICK(4, "강퇴");
}
```

**Request**
- ex) 1번 모집글에서 2번 신청 멤버의 상태를 '승인'으로 변경
```url
URI
/recruitment/1/apply/2?statusCode=2
```

**Response**
```json
200 OK
{
    APPROVED
}
```
<br>


## 승인된 멤버 조회 (참여도, 인기도 데이터 포함)
### GET /recruitment/{recruitmentId}/approved/members

**Request**
- ex) 1번 모집글의 승인된 멤버 조회
```url
URI
/recruitment/1/approved/members
```

**Response**
```json
200 OK
[
    {
        "userId": 1,
        "applyId": 1,
        "nickname": "nickname",
        "recruitField": "LEADER",
        "popularity": 0.0,
        "totalAttend": 0,
        "attend": 0
    },
    {
        "userId": 2,
        "applyId": 2,
        "nickname": "nickname2",
        "recruitField": "백엔드",
        "popularity": 0.0,
        "totalAttend": 0,
        "attend": 0
    }
]
```
- totalAttend: 전체 참여횟수
- attend: 실제 참여횟수
<br>


## 인기도 평가 (모집장이 팀원들에게)
### POST /recruitment/{recruitmentId}/approved/{applyId}/popularity

**Request**
- ex) 1번 모집글의 2번 멤버의 인기도 평가
```url
URI
/recruitment/1/approved/2/popularity
```
```json
Body
{
    "popularity" : 3.5
}
```

**Response**
```json
200 OK
{
    3.5
}
```
<br>

# ⏰ 시간 조율 관련

## 모든 멤버의 참여 가능 시간 조회
### GET /recruitment/{recruitmentId}/time/all
**Request**
- ex) 1번 모집글의 모든 멤버의 참여 가능 시간 조회
```url
URI
/recruitment/1/time/all
```

**Response**
```json
200 OK
[
    {
        "nickname": "nickname",
        "possibleTimeData": [
            {
                "day": "MONDAY",
                "startTime": "09:00",
                "endTime": "14:00"
            },
            {
                "day": "MONDAY",
                "startTime": "20:00",
                "endTime": "23:00"
            },
            {
                "day": "FRIDAY",
                "startTime": "10:30",
                "endTime": "14:00"
            },
            {
                "day": "SUNDAY",
                "startTime": "10:30",
                "endTime": "23:00"
            }
        ]
    },
    {
        "nickname": "nickname2",
        "possibleTimeData": [
            {
                "day": "MONDAY",
                "startTime": "13:00",
                "endTime": "19:00"
            },
            {
                "day": "SUNDAY",
                "startTime": "14:00",
                "endTime": "20:00"
            }
        ]
    },
    {
        "nickname": "nickname3",
        "possibleTimeData": [
            {
                "day": "MONDAY",
                "startTime": "10:00",
                "endTime": "23:00"
            },
            {
                "day": "SUNDAY",
                "startTime": "18:00",
                "endTime": "22:00"
            }
        ]
    }
]
```
<br>


## 로그인 사용자의 참여 가능 시간 조회
### GET /recruitment/{recruitmentId}/time
**Request**
- ex) 1번 모집글에서 로그인 사용자의 참여 가능 시간 조회 (개인)
```url
URI
/recruitment/1/time
```

**Response**
```json
200 OK
{
    "nickname": null,
    "possibleTimeData": [
        {
            "day": "MONDAY",
            "startTime": "13:00",
            "endTime": "19:00"
        },
        {
            "day": "SUNDAY",
            "startTime": "14:00",
            "endTime": "20:00"
        }
    ]
}
```
<br>

## 시간 조정
### PUT /recruitment/{recruitmentId}/time
**Request**
- ex) 1번 모집글에서 로그인 사용자의 참여 가능 시간 수정
```url
URI
/recruitment/1/time
```

```json
Body
{
    "possibleTimeDataList": [
        {
            "day": "MONDAY",
            "startTime": "13:00",
            "endTime": "19:00"
        },
        {
            "day": "TUESDAY",
            "startTime": "14:00",
            "endTime": "20:00"
        },
        {
            "day": "FRIDAY",
            "startTime": "14:00",
            "endTime": "20:00"
        },
        {
            "day": "SUNDAY",
            "startTime": "14:00",
            "endTime": "20:00"
        }
    ]
}
```

**Response**
- 변경된 시간 응답 (수정후 개인 참여 가능 시간 조회 url로 redirection)
```json
200 OK
{
    "nickname": null,
    "possibleTimeData": [
        {
            "day": "MONDAY",
            "startTime": "13:00",
            "endTime": "19:00"
        },
        {
            "day": "TUESDAY",
            "startTime": "14:00",
            "endTime": "20:00"
        },
        {
            "day": "FRIDAY",
            "startTime": "14:00",
            "endTime": "20:00"
        },
        {
            "day": "SUNDAY",
            "startTime": "14:00",
            "endTime": "20:00"
        }
    ]
}
```
<br>