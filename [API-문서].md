
# Status code
---
## Success
- 200 OK
- 201 POST Created

## Error
- 401
    - 인증(세션, 쿠키 문제) -> 로그인 화면으로 돌아가야 함
- 403
    - 권한 문제 -> 악의적인 API 사용
- 500
    - 서버 로직 문제

## Error message response
```
{
    message : string
}
```

---
# API Document


## 데이터 타입 정리
```
boolean : true -> 1, false, -> 0 으로 주시면 됩니다.

datetime: `2020-12-31 23:59:59`
    
date: `2020-12-13`
    
user: {
    no: number,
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
    milestone: { no, title, isClosed, isDeleted, dueDate, description } | null,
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

---
# Issue

## 이슈들 가져오기 (검색)

| Method |     uri     | session |
|:------:|:-----------:|:-------:|
|  GET   | /api/issues |    X    |

- Query


|   query   |        data        |              comment               |
|:---------:|:------------------:|:----------------------------------:|
|   isOpened    |    1, 0 |        열린 이슈, 닫힌 이슈        |
|  author   | @me, user_nickname | 내가 쓴 글, 특정 유저가 쓴 글 검색 |
| assignee  | @me, user_nickname |      담당자 (할당된 이슈)검색      |
| milestone |  milestone_title   |           마일스톤 검색            |
|  comment  |    1, 0 |        내가 댓글을 단 이슈         |
|   label   |     label_name     |  레이블 검색 **여러개 작성 가능**  |
| keyword  | string | 검색할 키워드 문자열  |

Example
```
/api/issues?isOpened=1&label=bug&label=document
-> 이렇게 하면 label이 배열형태로 전달됨.
```

- Req
```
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
            commentCount: number
        }
    ]
}
```

## 특정 이슈 조회

| Method |         uri         | session |
|:------:|:-------------------:|:-------:|
|  GET  | /api/issues/:no |    O    |


- Req
```
{

}
```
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
    assigneeNos: [number],
    milestoneNo: number,
    labelNos: [number],
    content: string
}
```
- Res
```
{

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
- Res
```
{

}
```


## 이슈 assignee 추가

| Method |             uri              | session |
|:------:|:----------------------------:|:-------:|
|  POST  | /api/issues/:no/assignees |    O    |


- Req
```
{
    assigneeNo: number
}
```
- Res
```
{

}
```

## 이슈 assignee 삭제

| Method |                  uri                  | session |
|:------:|:-------------------------------------:|:-------:|
| DELETE | /api/issues/:no/assignees/:assigneeNo |    O    |


- Req
```
{

}
```
- Res
```
{

}
```



## 이슈 label 추가

| Method |          uri          | session |
|:------:|:---------------------:|:-------:|
|  POST  | /api/issues/:no/labels |    O    |


- Req
```
{
    labelNo: number
}
```
- Res
```
{

}
```

## 이슈 label 삭제

| Method |          uri          | session |
|:------:|:---------------------:|:-------:|
| DELETE | /api/issues/:no/labels/:labelNo |    O    |


- Req
```
{

}
```
- Res
```
{

}
```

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
- Res
```
{

}
```


## 이슈 open

| Method |         uri          | session |
|:------:|:--------------------:|:-------:|
| PATCH  | /api/issues/:no/open |    O    |


- Req
```
{

}
```
- Res
```
{

}
```


## 이슈 close

| Method |          uri          | session |
|:------:|:---------------------:|:-------:|
| PATCH  | /api/issues/:no/close |    O    |


- Req
```
{

}
```
- Res
```
{

}
```

## 이슈 comment 추가

| Method |         uri         | session |
|:------:|:-------------------:|:-------:|
|  POST  | /api/comments |    O    |


- Req
```
{
    issueNo: number,
    content: string
}
```
- Res
```
{

}
```

## 이슈 comment 변경

| Method |           uri           | session |
|:------:|:-----------------------:|:-------:|
| PATCH  | /api/comments/:no |    O    |


- Req
```
{
    content: string,
}
```
- Res
```
{

}
```

## 이슈 comment 삭제

| Method |           uri           | session |
|:------:|:-----------------------:|:-------:|
| DELETE | /api/comments/:no |    O    |


- Req
```
```
- Res
```
{

}
```

# Label

## 레이블 조회

| Method |     uri     | session |
|:------:|:-----------:|:-------:|
|  GET   | /api/labels |    O    |

- Req
```
```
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
    description: string,
    color: string
}
```
- Res
```
{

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
    description: string,
    color: string
}
```
- Res
```
{

}
```

## 레이블 삭제

| Method |       uri       | session |
|:------:|:---------------:|:-------:|
| DELETE | /api/labels/:no |    O    |


- Req
```
```
- Res
```
{

}
```

# Milestone

## 모든 마일스톤 조회

| Method |       uri       | session |
|:------:|:---------------:|:-------:|
|  GET   | /api/milestones |    O    |


- Req
```
```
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


- Req
```
```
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
- Res
```
{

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
- Res
```
{

}
```

## 마일스톤 삭제

| Method |         uri         | session |
|:------:|:-------------------:|:-------:|
| DELETE | /api/milestones/:no |    O    |


- Req
```
```
- Res
```
{

}
```

## 마일스톤 열기

| Method |           uri            | session |
|:------:|:------------------------:|:-------:|
| PATCH  | /api/milestones/:no/open |    O    |


- Req
```
```
- Res
```
{

}
```

## 마일스톤 닫기

| Method |            uri            | session |
|:------:|:-------------------------:|:-------:|
| PATCH  | /api/milestones/:no/close |    O    |


- Req
```
```
- Res
```
{

}
```