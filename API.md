## 分享

初始化：

```js
// 若不是已由Share，初始化
var share = new Share();

// 若有已经存在Share，则
var share = new Share("556ff581e4b008cbbbd972f3"); // 插入objectId
```

数据结构：
```js
{
  "objectId" : "556ff581e4b008cbbbd972f3", //String, 分享ID
  "helper"   : 0, //Integer, 已帮助人数
  "host"     : 0, //Integer, 0 为酒仙网，1 为三人醉
  "ticketType" : 0 //Ingeter, 获得优惠券的Type，默认是undefined
}
```

- [x] 新建分享: `.create({"host": 0})`, 无返回值，对象数值自动更新
- [x] 帮助： `.help()` -> true，若不为true，则未成功操作
- [x] 是否已绑定优惠券： `.hasTicket()` -> Boolean
- [x] 是否已经完成帮助指标： `.status()` -> Boolean
- [x] 获取优惠券： `.getTicket(domain)` -> `{"objectId":"优惠券ObjectId", " url": "优惠代码", "type":0, "times":9999999}`，同时更新分享自身的`ticketType`

## 优惠券

初始化：

```js
// domain 为当前服务对象， 可使用 `jxw` 或 `srx`
var ticket = new Ticket("domain");
```

数据结构：
```js
{
  "objectId" : "优惠券ObjectId",
  "url"      : "对应链接",
  "type"     : 0, // 哪种类型的优惠券
  "times"    : 9999 // 还剩多少
}
```

- [x] 使用: `.getByType(type)` -> `{"objectId":"优惠券ObjectId", " url": "优惠代码", "type":0, "times":9999999}`，获得票的地址
- [x] 使用: `.use("分享Object"`, 无返回值，对象数值自动更新

## 统计

函数：`App.analyse(platform, pageName)`

如，微信上打开首页，使用 `App.analyse("wechat", "index")`

数据规范：

platform: `wechat`, `weibo`
pageName: `index`, `game`, `help`, `ticket`

## Cookie

读取所有： `Cookie.info()`

设置：`Cookie.set('target','value')`

读取单个： `Cookie.get('target')`

删除： `Cookie.delete('target')`