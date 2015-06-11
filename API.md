## 分享

初始化：

```js
var share = new Share();
```

数据结构：
```js
{
  "objectId" : "556ff581e4b008cbbbd972f3", //String, 分享ID
  "helper"   : 2, //Integer, 剩余需要帮助的人数
  "host"     : 0, //Integer, 0 为酒仙网，1 为三人醉
  "ticketId" : "" //String, 获得优惠券的ObjectId，可能为空
}
```

- [ ] 新建分享: `Share()` -> `JSON: {objectId: {{String}}, helper: {{Integer}} }`
- [ ] 该分享信息：`.info` -> `JSON: {objectId: {{String}}, helper: {{Integer}} }`