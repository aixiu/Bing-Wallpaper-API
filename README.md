# Bing Wallpaper

> 数据缓存开始时间: 2022/11/1

![跨年夜午夜的大本钟，伦敦，英格兰](https://cn.bing.com/th?id=OHR.LondonNYE_ZH-CN5407461757_1920x1080.webp)
Today: [跨年夜午夜的大本钟，伦敦，英格兰](https://cn.bing.com/th?id=OHR.LondonNYE_ZH-CN5407461757_1920x1080.webp) - 再见，2026！

## 接口

接口地址：

```html
https://aixiu.github.io/Bing-Wallpaper-API/
```

请求方式：

```html
https://aixiu.github.io/Bing-Wallpaper-API/<year>/<month>/<day>.json
```

参数说明

| 参数 | 类型 | 说明 |
| - | - | - |
| year | str | 4位年份, 例如：2022 |
| month | str | 2位月份, 例如：02、12 |
| day | str | 2位日期, 例如：02、25 |

例如

[https://aixiu.github.io/Bing-Wallpaper-API/2022/11/01.json](https://aixiu.github.io/Bing-Wallpaper-API/2022/11/01.json)

返回数据

```json
{
    "date": "2026-12-30",
    "headline": "再见，2026！",
    "title": "跨年夜午夜的大本钟，伦敦，英格兰",
    "description": "午夜钟声响起，旧的一年落下帷幕。大本钟的钟声是伦敦庆祝活动的一大标志，也拉开了盛大烟花表演的序幕，焰火随即点亮城市天际线。自1863年以来，英国国会大厦附近这座著名的钟楼一直为伦敦市民报时；而从1923年起，跨年夜的钟声通过广播传得更远，邀请世界各地的人们在分针走向12点时一同倒数。无论你以焰火告别旧年，唱起《友谊地久天长》，观看时报广场水晶球降落仪式，还是参与世界各地数不尽的其他跨年传统，我们都祝你新年快乐。明年见！",
    "image_url": "https://cn.bing.com/th?id=OHR.LondonNYE_ZH-CN5407461757_1920x1080.webp",
    "image_url_jpg": "https://cn.bing.com/th?id=OHR.LondonNYE_ZH-CN5407461757_1920x1200.jpg&rf=LaDigue_1920x1200.jpg",
    "image_url_uhd": "https://cn.bing.com/th?id=OHR.LondonNYE_ZH-CN5407461757_UHD.jpg",
    "main_text": "在大本钟所在钟楼的大钟钟摆上加放一枚英国货币十进制改革前的便士，时钟每天就会多走0.4秒。"
}
```

UpdateTime：2026-12-31 05:58:54
