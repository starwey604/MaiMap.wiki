## API
可使用API与MaiMap进行交互，如获取附近机厅、获取机厅地址、获取机厅评论等。

### 机厅(Arcades)

#### 附近机厅获取
- BASE_URL:
  ```https://maimap.tech/arcades/get/nearby?```
- Method: `GET`
- Params:
  - `lat`:目标点纬度,number,必填;
  - `lng`:目标点经度,number,必填;
  - `range`:搜索范围,圆形半径,number,必填;
  - `sortMethod`:排序方法,string,可选。[类型参考](https://github.com/MoonBite666/MaiMap/blob/master/stores/useArcades.tsx#L5-L11)
- Response: `arcade[]`[类型参考](https://github.com/MoonBite666/MaiMap/blob/master/types/arcades.ts)
- 示例：
![image](https://github.com/user-attachments/assets/55f56c52-d2f6-4c94-b5a7-478e632e3dee)

