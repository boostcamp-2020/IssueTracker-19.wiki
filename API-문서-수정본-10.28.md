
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

### 10.27 21:07 수정 by 권현준
### [수정 내역]

### 1. 검색 조건에서 키워드가 빠져서 추가
- 필터 조건말고 키워드로도 검색이 가능해야합니다.

### 2. issues 관련 모든 api 오류 수정
- /api/issues/:no/... 형태가 되어야합니다. ( '어떤' 이슈의 마일스톤, 레이블, 코멘트 등을 추가하는지를 알아야하기 때문)
- 기존은 /api/issues/label/:no 와 같은 형태여서 바꿨습니다.
### 3. comment 조회 api가 빠져서 추가

### 4. query, params으로 오는 변수를 camelCase로 변경

- 프론트나 서버에서 camelCase로 변경하는 부분이 필요합니다. 저는 프론트에서 camelCase로 변경하고 서버에서는 그대로 받아쓰도록 하는게 좋을것 같은데, 그걸 어디서 하는게 좋을 지 논의해보면 좋을 것 같아요. 우선 현재 문서에 있는 변수는 모두 camelCase로 바꿨습니다.
- 
### 5. DELETE 메소드는 body가 없는데, body로 값을 준 api가 있어서 params으로 변경했습니다.
---
# Issue

## 이슈들 가져오기 (검색)

| Method |     uri     | session |
|:------:|:-----------:|:-------:|
|  GET   | /api/issues |    X    |

- Query


|   query   |        data        |              comment               |
|:---------:|:------------------:|:----------------------------------:|
|   open    |    true, false     |        열린 이슈, 닫힌 이슈        |
|  author   | @me, user_nickname | 내가 쓴 글, 특정 유저가 쓴 글 검색 |
| assignee  | @me, user_nickname |      담당자 (할당된 이슈)검색      |
| milestone |  milestone_title   |           마일스톤 검색            |
|  comment  |    true, false     |        내가 댓글을 단 이슈         |
|   label   |     label_name     |  레이블 검색 **여러개 작성 가능**  |
| keyword  | string | 검색할 키워드 문자열  |

Example
```
/api/issues?open=true&label=bug&label=document
-> 이렇게 하면 label이 배열형태로 전달됨.
```

- Req
```
```
- Res
```
{
    issues: []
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
    issue: {
        comments: [],
        milestone : string,
        labels : [],
        assignees: [],
    }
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
    assignee_no: [number],
    milestone_no: number,
    label_no: [number]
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
|  POST  | /api/issues/:no/comments |    O    |


- Req
```
{
    issueNo: number,
    content: string,
    isHead: boolean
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
| PATCH  | /api/issues/:no/comments/:commentNo |    O    |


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
| DELETE | /api/issues/:no/comments/:commentNo |    O    |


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
    labels: []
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

## 마일스톤 조회

| Method |       uri       | session |
|:------:|:---------------:|:-------:|
|  GET   | /api/milestones |    O    |


- Req
```
```
- Res
```
{
    milestones: []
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