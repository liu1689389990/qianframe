# 幕成 MUCHENG — AI 剧集自动流水线官网

静态站点，部署于 GitHub Pages：https://liu1689389990.github.io/qianframe/

开源协议：MIT（见 `LICENSE`），仓库公开，可自由使用、修改与再发布。

- `index.html`：全站自包含页面（内联 CSS/JS），v3「片场档案」编辑式重设计：宋体大标题、胶片格流水线、细线能力清单、案例优先；播放器支持暂停/播放、拖进度、静音、放大（剧场模式）、全屏与清晰度切换（360P / 540P / 720P）
- `data/cases.json`：8 条案例清单（标题、描述、标签、视频、封面、三档清晰度路径）；新增案例只需在此追加一条
- `media/cases/`：7 条新增案例视频与封面（三档清晰度 640×360 / 960×536 / 1280×720，保留原音轨，无水印）
- `favicon.ico` / `og-image.png`：品牌标识与分享图
- `media/bg/flow-loop.mp4` + `.jpg`：用户提供的《浪里条·大肥鱼》片段，已去除左上角 RunningHub AI 水印，保留原 AAC 音轨，960×536 / 15 秒；背景层轻微压暗，预览窗内原画播放
- `download/installer.json`：版本 / 大小 / SHA-256 数据接口
- 安装包与修复工具下载地址：`qianframe.com/download/`
- 联系方式：微信 li234liu，QQ 1689389990（点击可复制）
