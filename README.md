# Bing Wallpaper

> 数据缓存开始时间: 2022/11/1

![冬日里的驯鹿，拉普兰大区，芬兰](https://cn.bing.com/th?id=OHR.LittleReindeer_ZH-CN2132257653_1920x1080.webp)
Today: [冬日里的驯鹿，拉普兰大区，芬兰](https://cn.bing.com/th?id=OHR.LittleReindeer_ZH-CN2132257653_1920x1080.webp) - 节日快乐！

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
    "date": "2026-12-25",
    "headline": "节日快乐！",
    "title": "冬日里的驯鹿，拉普兰大区，芬兰",
    "description": "这只小驯鹿从芬兰拉普兰大区的树林里探出头来，走在结冰的地面上也毫不费力。",
    "image_url": "https://cn.bing.com/th?id=OHR.LittleReindeer_ZH-CN2132257653_1920x1080.webp",
    "image_url_jpg": "https://cn.bing.com/th?id=OHR.LittleReindeer_ZH-CN2132257653_1920x1200.jpg&rf=LaDigue_1920x1200.jpg",
    "image_url_uhd": "https://cn.bing.com/th?id=OHR.LittleReindeer_ZH-CN2132257653_UHD.jpg",
    "main_text": "驯鹿是鹿科中唯一雌雄通常都长角的动物，不过成年雌鹿的角比成年雄鹿的小。"
}
```

UpdateTime：2026-12-25 13:45:47
