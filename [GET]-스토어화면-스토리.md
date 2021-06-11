[GET] 스토어화면 스토리 - /api/story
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
```typescript
{
    "status": 200,
    "success": true,
    "message": "스토어 API 불러오기 성공",
    "data": {
        "story": [
            {
                "_id": "60b1d70e8f3e585068eb83dc",
                "img": "https://soptzigzag.s3.us-east-2.amazonaws.com/story_2.png",
                "story_idx": 1,
                "brand": "귓속말",
                "view": 94711
            }
        ]
    }
}
```

#### 실패
- 서버 내부 오류
```typescript
{
    "status": 500,
    "success": false,
    "message": "Server Error"
}
```