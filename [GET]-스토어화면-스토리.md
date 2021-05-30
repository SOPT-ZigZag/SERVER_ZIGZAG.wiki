[METHOD] 이름
=====
### URL
```
18.217.241.233:5000/api/story
```

### PATH
```
/story
```

### 요청 헤더
```
Content-Type: application/json
token: token
```

### 요청 바디
| key | 설명 | 타입 | 비고 |
|---|:---:|:---:|---:|


### 응답 바디
| key | 설명 | 타입 | 비고 |
|---|:---:|:---:|---:|
| `_id` | 이미지 별 id 값 | `string` | |
| `img` | 스토리 이미지 | `string` | S3 링크 |
| `story_idx` | 스토리 이미지 인덱스 값 | `number` | 랜덤 요청을 위함 |
| `brand` | 스토리를 올린 브랜드명 | `string` | |
| `view` | 스토리 조회수 | `number` | |



#### 성공
```
{
    "status" : 200,
    "success" : true,
    "message" : "성공",
    "data" : {
        img: story.img,
        story_idx: story.story_idx,
        brand: story.brand,
        view: story.view,
    }
}
```

#### 실패
- 서버 내부 오류
```
{
    "status": 500,
    "success": false,
    "message": "Server Error"
}
```