# 圣诞素材包 · with icons Christmas

24 枚统一风格的圣诞小素材，**MIT 协议**，个人和商用都可以，不需要署名（保留许可证文件即可）。

先看总览：[overview.png](overview.png)

- 风格：with icons 的 **Christmas** 风格 —— 蔓越莓红、松针绿、金色，每个物件顶部带一小团雪。
- 来源：[with icons · Free Christmas icons](https://withicons.com/free/christmas-icons.html)（作者 Evergrow）
- 版本：`@withicons/holiday@0.7.2`，取自 `dist/svg/christmas/`
- 获取日期：2026-12-24
- 许可证：MIT，见 [LICENSE-withicons.txt](LICENSE-withicons.txt)

## 文件

| 路径 | 内容 |
| --- | --- |
| `overview.png` | 24 枚素材的总览图 |
| `svg/` | 24 个原始 SVG，24×24 矢量，可任意放大 |
| `png/` | 从 SVG 渲染的 512×512 透明底 PNG |
| `manifest.json` | 每枚素材的中文名、分类、来源页、下载地址和文件大小 |
| `LICENSE-withicons.txt` | 上游 MIT 许可证 |

## 素材清单

### 圣诞树与星星
| 文件名 | 中文 | 
| --- | --- |
| `christmas-tree` | 圣诞树 |
| `north-star` | 树顶星 |
| `star` | 星星 |
| `sparkles` | 星光 |

### 礼物
| 文件名 | 中文 |
| --- | --- |
| `gift-stack` | 礼物堆 |
| `gift` | 礼物盒 |

### 挂饰与摆件
| 文件名 | 中文 |
| --- | --- |
| `bauble` | 圣诞彩球 |
| `wreath` | 圣诞花环 |
| `stocking` | 圣诞袜 |
| `jingle-bells` | 铃铛 |
| `holly` | 冬青 |
| `mistletoe` | 槲寄生 |
| `poinsettia` | 一品红 |
| `snowflake` | 雪花 |
| `snow-globe` | 水晶球 |
| `snowman` | 雪人 |
| `candy-cane` | 拐杖糖 |
| `gingerbread-man` | 姜饼人 |
| `nutcracker` | 胡桃夹子 |
| `christmas-candle` | 圣诞蜡烛 |
| `santa-hat` | 圣诞帽 |

### 场景小物
| 文件名 | 中文 |
| --- | --- |
| `fireplace` | 壁炉 |
| `sleigh` | 雪橇 |
| `reindeer` | 驯鹿 |

## 用法

SVG 可直接作为 `<img>` 使用，放大不会糊：

```html
<img src="assets/christmas/svg/christmas-tree.svg" alt="圣诞树" width="160">
<img src="assets/christmas/svg/gift-stack.svg" alt="礼物堆" width="96">
```

需要 PNG 时：

```html
<img src="assets/christmas/png/gift-stack.png" alt="礼物堆" width="96">
```

小提示：
- 这是一套**彩色图标**，颜色已经写在 SVG 里，不能用 CSS `color` 直接改色；要改色请打开 SVG 编辑填充值。
- PNG 已铺满 512×512 透明画布；如果要超过 512px 使用，建议直接上 SVG。
- 图标本身带一点雪和金色小星光，放在淡蓝雪天或暖棕木屋里都能融进去。

## 许可证

MIT License，版权归 with icons contributors 所有。使用时请把 `LICENSE-withicons.txt` 一并保留在项目里。

上游链接：
- 素材页：<https://withicons.com/free/christmas-icons.html>
- 项目仓库：<https://github.com/withevergrow/withicons>
- 许可证：<https://github.com/withevergrow/withicons/blob/main/LICENSE>
