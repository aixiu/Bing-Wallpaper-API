# Bing Wallpaper

> 数据缓存开始时间: 2022/11/1

![夕阳下的冰岛马](https://cn.bing.com/th?id=OHR.FourGait_ZH-CN9285391293_1920x1080.webp)
Today: [夕阳下的冰岛马](https://cn.bing.com/th?id=OHR.FourGait_ZH-CN9285391293_1920x1080.webp) - 身形虽小，强健坚韧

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
    "date": "2026-12-12",
    "headline": "身形虽小，强健坚韧",
    "title": "夕阳下的冰岛马",
    "description": "冬天来临，这些冰岛马凭借短小却有力的步伐从容应对寒意。厚实的被毛和紧凑的体型，让它们在故乡经受住了数百年的强风与暴风雪。它们步履稳健，能穿越险峻地形：既能涉过冰川河流，也能驮着骑手走过冰岛的熔岩原和高地山谷。",
    "image_url": "https://cn.bing.com/th?id=OHR.FourGait_ZH-CN9285391293_1920x1080.webp",
    "image_url_jpg": "https://cn.bing.com/th?id=OHR.FourGait_ZH-CN9285391293_1920x1200.jpg&rf=LaDigue_1920x1200.jpg",
    "image_url_uhd": "https://cn.bing.com/th?id=OHR.FourGait_ZH-CN9285391293_UHD.jpg",
    "main_text": "公元982年，冰岛禁止进口其他品种的马。"
}
```

UpdateTime：2026-12-13 07:58:04
