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
| `_id` | 설명 | `string` | 비고란 |
| `img` | 설명 | `string` | 비고란 |
| `store_idx` | 설명 | `number` | 비고란 |
| `brand` | 설명 | `string` | 비고란 |
| `style` | 설명 | `string` | 비고란 |
| `coupon` | 설명 | `number` | 비고란 |
| `bookmark` | 설명 | `boolean` | 비고란 |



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

 - 원인은 여기에 작성
```
{
    "status": 500,
    "success": false,
    "message": "로그인 실패."
}
```