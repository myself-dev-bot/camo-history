# 迷彩发展史 · 静态网站

**入口：** `index.html`（双击即可离线打开，不依赖后端/外部字体）

## 页面结构

```
网站/
├── index.html                 # 首页 + 顶部对比图板
├── comparisons.html           # 对比图核验 + Nano Banana 提示词
├── overview.html              # 发展史总览
├── eras/                      # 6 个时代页
├── countries/                 # 7 个国家/文明页
├── types/                     # 4 类迷彩页
├── patterns/<id>/             # 26 个图案：index.html + gallery.html
├── compare.html               # 对比系统
├── methodology.html           # 研究方法与口径
├── references.html            # 参考资料
├── gallery/index.html         # 总图包
└── assets/
    ├── css/style.css
    ├── js/site.js
    ├── js/compare.js
    ├── data/camo.json|js|csv
    └── images/
        ├── photos/            # 10 张 Wikimedia Commons 公开参考图
        └── plates/            # 16 张 SVG 纹样示意（其余 10 个图案由 photos 替换）
```

## 如何扩展

1. 在 `工作文件/data/camo_items.py` 追加一条图案，字段参照现有条目。
2. 在 `工作文件/data/camo_data.py` 补国家/时代/类型（如需要）。
3. 运行 `python3 工作文件/build_site.py` 重新生成全部页面。
4. 图片放到 `网站/assets/images/photos/`，在 `工作文件/data/photo_map.json` 登记文件、credit 与来源链接；没有通过清晰度/水印检查的公开图就继续用 SVG 纹样。
5. 运行链接检查与浏览器抽检。

## 图片与数据

- 10 张 Wikimedia Commons 公开参考图 + 16 张 SVG 纹样示意；两者都不是官方色卡/布样扫描。
- 用户提供的 7 张对比图未作为权威图采用；核验与提示词见 `comparisons.html`。
- 数据口径见 `methodology.html` 与 `references.html`。
