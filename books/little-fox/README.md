# Little Fox, Feet on the Floor!

7 页英文亲子互动绘本，教小朋友不要爬椅子、不要爬桌子：椅子用来乖乖坐好，想要桌上的高处物品时双脚踩在地上请大人帮忙。

主角为手绘薄纸拼贴风格的橙色小狐狸 **Little Fox**，配奶油色脸颊与肚皮、深棕色爪脚与耳尖、奶油色尾巴尖和深青色短裤；搭配暖蜂蜜色木椅、同系列木桌与鲜绿色小圆球。

直接打开 `Little-Fox-Feet-on-the-Floor.html` 阅读。Patrick Hand 手写字体、全部插画与横版 A4 打印布局均已内嵌，离线可用。

## 交互与打印

- 点击插画参与故事：封面、遇到椅子、看到桌上的球点击直接翻页；练习双脚踩地、椅子上坐好、不爬桌子请大人帮忙和结尾击掌页点击出现鼓励反馈与轻柔动效。
- 支持 `Back` / `Next`、分页圆点、桌面左右方向键翻页，以及最后一页 `Read again` 重新开始。
- 支持设备英语朗读（`Read aloud`），语音由设备提供，不保证离线可用。
- 按 `Ctrl+P`（macOS 支持 `⌘P`）一次打印整本 7 张横版 A4（297 × 210 mm），自动隐藏按钮、页码和点击提示语，展示完成后的鼓励文字。

## 目录结构

- `Little-Fox-Feet-on-the-Floor.html`：独立离线互动绘本
- `originals/`：7 幅 1024 × 1024 无字 PNG 原图
- `assets/`：完整构图的阅读用 JPEG
- `story.json`：全书英文文案、动作与点击反馈配置
- `storyboard.md`：分镜和文案脚本
- `image-prompts.json`：各幅插画的生成提示词及参考图记录
- `fonts/`：Patrick Hand 字体及 OFL 授权文件
- `book.template.html` / `build.mjs`：可编辑模板与构建脚本
- `qa/`：多视口排版、互动与横版 A4 打印检查记录

在上级 `books/` 目录中保留 `print-layout.mjs`，运行 `node books/little-fox/build.mjs` 即可重建独立 HTML。不打包素材 ZIP。
