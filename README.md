# 幕成 MUCHENG — 漫剧与商业广告工作台官网

[GitHub 官网](https://liu1689389990.github.io/qianframe/) · [下载 1.0.40](https://github.com/liu1689389990/qianframe/releases/tag/v1.0.40)

本版新增商业广告和封面工坊。三套专用 Skill 负责行业策划、广告分镜和系列封面。支持 11 个预置行业及自定义业务、8 套视觉风格、6 种封面画幅，保留原有漫剧制作与 AI 剪辑。

站点代码采用 [MIT 许可](LICENSE)。桌面应用的使用与授权说明见应用内的会员中心。

- `index.html`：全站自包含页面（内联 CSS/JS），v3「片场档案」编辑式重设计：宋体大标题、胶片格流水线、细线能力清单、案例优先；播放器支持暂停/播放、拖进度、静音、放大（剧场模式）、全屏与清晰度切换（360P / 540P / 720P）
- `data/cases.json`：8 条案例清单（标题、描述、标签、视频、封面、三档清晰度路径）；新增案例只需在此追加一条
- `media/cases/`：7 条新增案例视频与封面（三档清晰度 640×360 / 960×536 / 1280×720，保留原音轨，无水印）
- `favicon.ico` / `og-image.png`：品牌标识与分享图
- `media/bg/flow-loop.mp4` + `.jpg`：用户提供的《浪里条·大肥鱼》片段，已去除左上角 RunningHub AI 水印，保留原 AAC 音轨，960×536 / 15 秒；背景层轻微压暗，预览窗内原画播放
- 下载信息保存在 `download/installer.json`，包含两种安装方式的版本、大小、下载地址与 SHA-256。
- [GitHub Releases](https://github.com/liu1689389990/qianframe/releases/latest) 提供 Windows 安装版、免安装版和校验清单。
- 国内用户也可前往[官网直连下载](https://live.xinyuchatai.com/#download)。客服联系方式以下载页为准。
