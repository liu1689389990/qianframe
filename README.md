# 幕成 MUCHENG — 官网复刻

静态站点，部署于 GitHub Pages：https://liu1689389990.github.io/qianframe/

- `index.html`：全站自包含页面（内联 CSS/JS），v2 编辑台风格重设计；案例播放器支持暂停/播放、拖进度、静音、放大（剧场模式）与全屏
- `data/cases.json`：8 条案例清单（标题、描述、标签、视频、封面）；新增案例只需在此追加一条
- `media/cases/`：7 条新增案例视频与封面（960×536，保留原音轨，无水印）
- `favicon.ico` / `og-image.png`：品牌标识与分享图
- `media/bg/flow-loop.mp4` + `.jpg`：用户提供的《浪里条·大肥鱼》片段，已去除左上角 RunningHub AI 水印，保留原 AAC 音轨，960×536 / 15 秒；背景层轻微压暗，预览窗内原画播放
- `download/installer.json`：版本 / 大小 / SHA-256 数据接口
- 下载按钮指向原站 `qianframe.com/download/` 的真实安装包

旧版居中毛玻璃风格的页面与三段仙侠轮播视频已移除。
