# API Document


## 데이터 타입 정리
```
boolean : true -> 1, false, -> 0 으로 주시면 됩니다.

datetime: `2020-12-31 23:59:59`
    
date: `2020-12-13`
    
user: {
    no: number,
    id : string,
    nickname: string,
    image: string
}

issue: {
    no: number,
    title: string,
    author: user,
    assignees: [user],
    labels: [label],
    isOpened: boolean,
    createdAt: datetime,
    closedAt: datetime | null,
    milestone:  milestone | null,
    comments: [comment]
}

label: {
    no: number,
    name: string,
    description: string,
    color: string
}

milestone: {
    no: number,
    title: string,
    totalTasks: number,
    closedTasks: number,
    isClosed: boolean,
    isDeleted: boolean,
    dueDate: date | null,
    description: string | null,
}

```

## 보내는 데이터, 받는 데이터 정리

> **각 API에서 사용하지 않는 데이터 필드는 생략 됨**

- Query
    - [쿼리 스트링](https://en.wikipedia.org/wiki/Query_string)

- Request HTTP Header
    > 모든 API에서 공통으로 사용
```
'Content-Type': 'application/json'
```

- Response HTTP Header

- Request HTTP header
    > Session 인증이 필요한 API에 사용
```
'Cookie': 'connect.sid=s%3ATtpKjLtSCEGWk.bZmdM71To' <- 예시 값
```

- Req(request)
    > json 데이터

- Res(response)
    > json 데이터

- HTTP Status code

    - Success
        - 200 OK
        - 201 POST Created

    - Error
        - 401
            - 인증(세션, 쿠키 문제) -> 로그인 화면으로 돌아가야 함
        - 403
            - 권한 문제 -> 악의적인 API 사용
        - 500
            - 서버 로직 문제

- Error message response
```
{
    message : string
}
```

---
# 로그인, 회원가입

## 로그인

| Method |       uri       | session |
|:------:|:---------------:|:-------:|
|  POST  | /api/auth/login |    X    |

- Req
```
{
    id : string,
    pw : string
}
```

- Response Headers
```
{
    Set-Cookie: string
}
```

## 회원가입

| Method |       uri       | session |
|:------:|:---------------:|:-------:|
|  POST  | /api/auth/signup |    X    |

- Req
```
{
    id : string,
    nickname : string,
    pw : string | null,
    auth : "DEFAULT" | "GITHUB" | "APPLE"
}
```

- Res
```
{

}
```

# Issue

## 이슈들 가져오기 (검색)

| Method |     uri     | session |
|:------:|:-----------:|:-------:|
|  GET   | /api/issues |    X    |

- Query


|   query   |        data        |              comment               |
|:---------:|:------------------:|:----------------------------------:|
| isOpened  |        1, 0        |        열린 이슈, 닫힌 이슈        |
|  author   | @me, user_nickname | 내가 쓴 글, 특정 유저가 쓴 글 검색 |
| assignee  | @me, user_nickname |      담당자 (할당된 이슈)검색      |
| milestone |  milestone_title   |           마일스톤 검색            |
|  comment  |        1, 0        |        내가 댓글을 단 이슈         |
|   label   |     label_name     |  레이블 검색 **여러개 작성 가능**  |
|  keyword  |       string       |        검색할 키워드 문자열        |

---
## **11.12(목) 추가 사항**
- assignee을 문자열 @null으로 전달하면 assignee가 없는 이슈로 필터링 됩니다.
- 마찬가지로 milestone도 문자열 @null으로 주면 milestone이 없는 이슈가 필터링 됩니다.
- label은 문자열 @null으로 주거나 ['@null'] 으로 주면 label이 없는 이슈가 필터링 됩니다.
---

Example
```
/api/issues?isOpened=1&label=bug&label=document
-> 이렇게 하면 label이 배열형태로 전달됨.
```

- Res
```
{
    issues: [
        {
            no: number,
            title: string,
            author: string,
            assignees: [user],
            labels: [label],
            isOpened: boolean,
            createdAt: datetime,
            closedAt: datetime | null,
            milestoneNo: milestoneNo | null,
            milestoneTitle: milestoneTitle | null,
            commentCount: number,
            comment: comment <-Head Comment
        }
    ]
}
```

## 특정 이슈 조회

| Method |       uri       | session |
|:------:|:---------------:|:-------:|
|  GET   | /api/issues/:no |    O    |

- Res
```
{
    issue : issue
}
```

## 이슈 생성

| Method |     uri     | session |
|:------:|:-----------:|:-------:|
|  POST  | /api/issues |    O    |

- Req
```
{
    title: string,
    content: string,
    assigneeNos: [number] | null,
    milestoneNo: number | null,
    labelNos: [number] | null
}
```

## 이슈 제목 수정

| Method |          uri          | session |
|:------:|:---------------------:|:-------:|
| PATCH  | /api/issues/:no/title |    O    |


- Req
```
{
    title: string
}
```


## 이슈 assignee 추가 (여러개 동시에 추가 가능)

| Method |            uri            | session |
|:------:|:-------------------------:|:-------:|
|  POST  | /api/issues/:no/assignees |    O    |


- Req
```
{
    assigneeNos: [number]   --> 한 개 줄때도 배열로 주세요
}
```

## 이슈 assignee 삭제

| Method |                  uri                  | session |
|:------:|:-------------------------------------:|:-------:|
| DELETE | /api/issues/:no/assignees/:assigneeNo |    O    |



## 이슈 label 추가  (여러개 가능)

| Method |          uri           | session |
|:------:|:----------------------:|:-------:|
|  POST  | /api/issues/:no/labels |    O    |


- Req
```
{
    labelNos: [number]   ---> 한 개여도 배열로 주세요
}
```

## 이슈 label 삭제

| Method |               uri               | session |
|:------:|:-------------------------------:|:-------:|
| DELETE | /api/issues/:no/labels/:labelNo |    O    |



## 이슈 milestone 변경

| Method |            uri            | session |
|:------:|:-------------------------:|:-------:|
| PATCH  | /api/issues/:no/milestone |    O    |


- Req
```
{
    milestoneNo: number | null
}
```


## 이슈 open

| Method |         uri          | session |
|:------:|:--------------------:|:-------:|
| PATCH  | /api/issues/:no/open |    O    |



## 이슈 여러개 한꺼번에 open
| Method |       uri        | session |
|:------:|:----------------:|:-------:|
| PATCH  | /api/issues/open |    O    |

- Req
```
{
    issueNos: [number]  --> 오픈할 이슈들을 배열로 넣어주세요. 1개 일때도!
}
```


## 이슈 close

| Method |          uri          | session |
|:------:|:---------------------:|:-------:|
| PATCH  | /api/issues/:no/close |    O    |


## 이슈 여러개 한꺼번에 close
| Method |       uri        | session |
|:------:|:----------------:|:-------:|
| PATCH  | /api/issues/close |    O    |

- Req
```
{
    issueNos: [number]  --> 클로즈할 이슈들을 배열로 넣어주세요. 1개 일때도!
}
```



## 이슈 comment 추가

| Method |      uri      | session |
|:------:|:-------------:|:-------:|
|  POST  | /api/comments |    O    |


- Req
```
{
    issueNo: number,
    content: string
}
```

## 이슈 comment 변경

| Method |        uri        | session |
|:------:|:-----------------:|:-------:|
| PATCH  | /api/comments/:no |    O    |


- Req
```
{
    content: string,
}
```

## 이슈 comment 삭제

| Method |        uri        | session |
|:------:|:-----------------:|:-------:|
| DELETE | /api/comments/:no |    O    |


# Label

## 레이블 조회

| Method |     uri     | session |
|:------:|:-----------:|:-------:|
|  GET   | /api/labels |    O    |

- Res
```
{
    labels: [label]
}
```

## 레이블 추가

| Method |     uri     | session |
|:------:|:-----------:|:-------:|
|  POST  | /api/labels |    O    |


- Req
```
{
    name: string,
    description: string | null,
    color: string
}
```


## 레이블 변경

| Method |       uri       | session |
|:------:|:---------------:|:-------:|
|  PUT   | /api/labels/:no |    O    |

- Req
```
{
    name: string,
    description: string | null,
    color: string
}
```

## 레이블 삭제

| Method |       uri       | session |
|:------:|:---------------:|:-------:|
| DELETE | /api/labels/:no |    O    |


# Milestone

## 모든 마일스톤 조회

| Method |       uri       | session |
|:------:|:---------------:|:-------:|
|  GET   | /api/milestones |    O    |

- Res
```
{
    milestones: [milestone]
}
```

## 하나의 마일스톤 조회

| Method |       uri       | session |
|:------:|:---------------:|:-------:|
|  GET   | /api/milestones/:no |    O    |

- Res
```
{
    milestone: milestone
}
```

## 마일스톤 추가

| Method |       uri       | session |
|:------:|:---------------:|:-------:|
|  POST  | /api/milestones |    O    |


- Req
```
{
    title: string,
    description: string | null,
    dueDate: string | null
}
```

## 마일스톤 변경

| Method |         uri         | session |
|:------:|:-------------------:|:-------:|
|  PUT   | /api/milestones/:no |    O    |


- Req
```
{
    title: string,
    description: string | null,
    dueDate: string | null
}
```

## 마일스톤 삭제

| Method |         uri         | session |
|:------:|:-------------------:|:-------:|
| DELETE | /api/milestones/:no |    O    |


## 마일스톤 열기

| Method |           uri            | session |
|:------:|:------------------------:|:-------:|
| PATCH  | /api/milestones/:no/open |    O    |


## 마일스톤 닫기

| Method |            uri            | session |
|:------:|:-------------------------:|:-------:|
| PATCH  | /api/milestones/:no/close |    O    |


# User

## 모든 유저 조회

| Method |    uri     | session |
|:------:|:----------:|:-------:|
|  GET   | /api/users |    X    |

- Res
```
{
    users: [user]
}
```

# Upload

## 이미지 업로드
| Method |        uri         | session |
|:------:|:------------------:|:-------:|
|  POST  | /api/upload/images |    X    |

Req
```
ContentType이 multipart/form-data 입니다.
form-data에 imgs 라는 키 값으로 파일을 추가해서 해당 form을 보내주시면 됩니다. 
여러 파일도 가능합니다.
```
- iOS form-data 전송 예시
https://nsios.tistory.com/39 


Res
```
{
    "fileList" : [string]
}
```

Res 예시
```
{
    "fileList": [
        "http://localhost:3000/imgs/1604818567095_123123.jpg",
        "http://localhost:3000/imgs/1604818567100_123123.jpg"
    ]
    // 이렇게 업로드한 각각의 이미지 경로를 줍니다. 
    // hostname(위에서 localhost:3000 부분)은 서버 실행 환경에 따라 동적으로 넣어주기 때문에 걱정하지 않으셔도 됩니다~
}
```
