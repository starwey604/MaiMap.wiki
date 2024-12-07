你可使用API与MaiMap进行交互，如获取附近机厅、获取机厅地址、获取机厅评论等。

### 机厅(Arcades)

#### 获取附近机厅

- BASE_URL:
  ```https://maimap.tech/api/arcades/get/nearby```
- Method: `GET`
- Params:
  - `lat`:目标点纬度,number,必填;
  - `lng`:目标点经度,number,必填;
  - `range`:搜索范围,圆形半径,number,必填;
  - `sortMethod`:排序方法,string,可选。[类型参考](https://github.com/MoonBite666/MaiMap/blob/master/stores/useArcades.tsx#L5-L11)
- Response: `arcade[]`[类型参考](https://github.com/MoonBite666/MaiMap/blob/master/types/arcades.ts)
- 示例：
  - URL：`https://maimap.tech/api/arcades/get/nearby?lat=39.909333&lng=116.397183&range=40&sortMethod=DistanceAscending`
  - 结果：

  ```json
    [
      {
        "store_name": "风云再起北京西单明珠店",
        "store_address": "北京市西城区横二条59号楼7层1－263号7025风云再起",
        "store_id": 768,
        "store_lat": 39.91046,
        "store_lng": 116.375932,
        "store_type": "mai",
        "arcade_dead": false,
        "distance": 1818.9037088013138
      },
      {...},
    ]
  ```

#### 通过机厅ID获取机厅

- 提示：机厅ID实为华立官网机厅列表的index
- BASE_URL:
  ```https://maimap.tech/api/arcades/get/byId```
- Method: `GET`
- Params:
  - `id`:机厅ID,number,必填;
- Response: `arcade` [类型参考](https://github.com/MoonBite666/MaiMap/blob/master/types/arcades.ts)
- 示例：
  - URL：`http://maimap.tech/api/arcades/get/byId?id=962`
  - 结果：

  ```json
    {
      "store_name": "酷玩联盟哈尔滨南岗西城红场店",
      "store_address": "黑龙江省哈尔滨市南岗区哈西大街西城红场三楼",
      "store_id": 962,
      "store_lat": 45.704421,
      "store_lng": 126.59152,
      "store_type": "mai",
      "arcade_dead": false
    }
  ```

#### 通过机厅名称进行模糊搜索

- BASE_URL:
  ```https://maimap.tech/api/arcades/get/byName```
- Method: `GET`
- Params:
  - `name`:机厅名称的一部分,string,必填;
- Response: `arcade` [类型参考](https://github.com/MoonBite666/MaiMap/blob/master/types/arcades.ts)
- 示例：
  - URL：`https://maimap.tech/api/arcades/get/byName?name=环游嘉年华`
  - 结果：

  ```json
    [
      {
          "_id": "674c5234a80e0000ea001955",
          "store_name": "环游嘉年华天河店",
          "store_address": "广东省广州市天河区天河路208号天河城6楼",
          "store_id": 1,
          "store_lat": 23.132291,
          "store_lng": 113.322642,
          "store_type": "mai",
          "arcade_dead": false
      },
      {
          "_id": "674c5234a80e0000ea001956",
          "store_name": "环游嘉年华番禺易发店",
          "store_address": "广东省广州市番禺区市桥街易发商业街新大新百货5楼",
          "store_id": 2,
          "store_lat": 22.94102,
          "store_lng": 113.362788,
          "store_type": "mai",
          "arcade_dead": false
      },
      {...}
    ]
  ```

### 评论（Reviews）

注意：review中的created_at字段为UTC时间，使用时一般需要通过转换得到GMT+8时间。

#### 通过机厅ID获取机厅下评论

- BASE_URL:
  ```https://maimap.tech/api/reviews/get/byStoreId```
- Method: `GET`
- Params:
  - `id`:机厅ID,number,必填;
- Response: `review[]` [类型参考](https://github.com/MoonBite666/MaiMap/blob/master/types/reviews.ts)
- 示例：
  - URL：`https://maimap.tech/api/reviews/get/byStoreId?id=1514`
  - 结果：

  ```json
    [
      {
          "_id": "674c50f1a80e0000ea001928",
          "comment": "正常美团币价是0.5/枚，如果能在咸鱼上找到币佬就是0.4左右（只有超大量购入币价才能到0.3）\n机厅没有风扇，但空调力度还是够的\n爱琴海内的超市离机厅较远，建议是下了地铁去-1楼的超市买了大水再前往机厅，不然就得跨越整个爱琴海去买大水力\n这里人略多，b队纵横（节假日）一台机5卡的情况很常见，建议错峰出勤，如果没条件错峰出行，非常建议堵门，这里9.40左右就会开门，可以一直霸机到12点左右才会慢慢上人",
          "created_at": "2024-11-19T02:07:20.000Z",
          "rating": 4,
          "store_id": 492,
          "user_id": null,
          "vote": 0
      },
      {
          "_id": "674c50f1a80e0000ea001935",
          "comment": "非常好机厅 机况非常不错除了外机可能会吃星 手感很好",
          "created_at": "2024-11-19T13:01:27.000Z",
          "rating": 5,
          "store_id": 492,
          "user_id": null,
          "vote": 0
      }
    ]
  ```

#### 通过用户ID获取用户发布过的评论

- BASE_URL:
  ```https://maimap.tech/api/reviews/get/byUserId```
- Method: `GET`
- Params:
  - `id`:用户ObjectID,string,必填;
- Response: `review[]` [类型参考](https://github.com/MoonBite666/MaiMap/blob/master/types/reviews.ts)
- 示例：
  - URL：`https://maimap.tech/api/reviews/get/byUserId?id=674c540024832a6c2836a429`
  - 结果：

  ```json
    [
      {
        "_id": "674c50f1a80e0000ea001903",
        "comment": "有饮水机、电风扇和排卡板，就是币价挺贵的",
        "created_at": "2024-11-18T03:00:03.000Z",
        "rating": 4,
        "store_id": 1514,
        "user_id": "674c540024832a6c2836a429",
        "vote": 0
      }
    ]
  ```

### 标签（Tags）

注意：tag中的created_at字段为UTC时间，使用时一般需要通过转换得到GMT+8时间。

#### 通过机厅ID获取标签

- BASE_URL:
  ```https://maimap.tech/api/tags/get/byStoreId```
- Method: `GET`
- Params:
  - `id`:机厅ID,number,必填;
- Response: `tag[]` [类型参考](https://github.com/MoonBite666/MaiMap/blob/master/types/tags.ts)
- 示例：
  - URL：`https://maimap.tech/api/tags/get/byStoreId?id=1155`
  - 结果：

  ```json
    [
        {
            "_id": "674e5f1b24832a6c2836a433",
            "user_id": "674e5c7224832a6c2836a430",
            "name": "小熊",
            "store_id": 1155,
            "created_at": "2024-12-03 09:30:02",
            "vote": 0
        }
    ]
  ```

### 用户（Users）

- `user`类型如下：

```typescript
export interface User {
    id?: string;
    name?: string | null;
    email?: string | null;
    image?: string | null;
}
```

#### 通过用户ID获取用户对象

- BASE_URL:
  ```https://maimap.tech/api/users/get/byId```
- Method: `GET`
- Params:
  - `id`:用户ObjectID,string,必填;
- Response: `user`
- 示例：
  - URL：`https://maimap.tech/api/users/get/byId?id=674c540024832a6c2836a429`
  - 结果：

  ```json
    {
        "name": "MoonFeather",
        "email": "moonbite233@gmail.com",
        "image": "https://avatars.githubusercontent.com/u/50356892?v=4",
        "id": "674c540024832a6c2836a429"
    }
  ```