**[GET] 스토어화면 쇼핑몰 - /api/store**
=====
### URL
```
18.217.241.233:5000/api/store
```

### PATH
```
/store
```

### 요청 헤더
```
Content-Type: application/json
token: token
```

### 요청 바디
| key | 설명 | 타입 | 비고 |
|---|:---:|:---:|---:|
| `key` | 설명 | `타입` | 비고란 |


### 응답 바디
| key | 설명 | 타입 | 비고 |
|---|:---:|:---:|---:|
| `_id` | 이미지 별 id 값 | `string` | |
| `img` | 쇼핑몰 이미지 | `string` | S3 링크 |
| `store_idx` | 쇼핑몰 이미지 인덱스 값 | `number` | 랜덤 요청을 위함 |
| `brand` | 쇼핑몰명 | `string` | |
| `style` | 쇼핑몰 스타일 | `string` | |
| `coupon` | 쿠폰값 | `number` |  |
| `bookmark` | 즐겨찾기 | `boolean` | |



#### 성공
```
{
    "status" : 200,
    "success" : true,
    "message" : "성공",
    "data" : {
        img: store.img,
        store_idx: store.store_idx,
        brand: store.brand,
        style: store.style,
        coupon: store.coupon,
        bookmark: store.bookmark,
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