# rf88z8cdkf-rgb.github.io

Christmas tree v17.6 — 单文件 Canvas 2D 粒子圣诞树，带摄像头手势交互。

- 线上地址：https://rf88z8cdkf-rgb.github.io/
- 源码：本仓库 `index.html`（单文件，无构建步骤）
- 归档说明仓库：https://github.com/rf88z8cdkf-rgb/christmas-tree-v17.6

## 页面功能

- 2200+ 粒子构成的分层树冠，随屏幕尺寸自适应密度
- 螺旋灯带追逐灯效、彩灯闪烁、顶端五角星星芒与呼吸光晕、飘雪与星空背景
- 鼠标 / 手指拖动旋转整棵树；空格键切换聚合 / 散开
- 背景音乐开关：优先播放外部音频，加载失败时回退浏览器内置合成旋律
- 六张照片相框环绕圣诞树
- 手势控制：点右上角「手势」按钮后开启摄像头

## 手势映射

| 手势 | 效果 |
| --- | --- |
| 张手 | 粒子散开 |
| 握拳 | 聚回 |
| 手左右移动 | 树左右转动 |
| 手前后（远近） | 缩放 |
| 拇食指捏合 | 光爆脉冲 |

## 隐私说明

- 仅在浏览器本地做手部关键点识别，不采集人脸、指纹
- 代码中没有把摄像头画面上传到服务器的逻辑（无 fetch / XHR / WebSocket 外传画面）
- 摄像头默认关闭，需手动点「手势」按钮才开启

## 怎么改

### 换环绕照片

在 `index.html` 找到 `var PHOTOS = [`，把里面的图片地址换成自己的（仓库内相对路径或外部 URL 均可）；数组留空则不显示相框。

### 换背景音乐

找到 `<audio id="bgm" src="...">`，替换 `src`；外链失效时页面会自动回退内置合成曲子。

### 调粒子数量 / 树尺寸

见 `buildTree()` 中的粒子数量 `count`，以及常量 `APEX`、`BASE`、`MAXR`。

## 外部依赖（外链失效时需替换）

- 手势模型：`@mediapipe/hands@0.4.1675469240`（jsDelivr / unpkg / fastly 三个 CDN 备选，见 `HANDS_BASES`）
- 字体：`miaoda.feishu.cn` 字体 CDN
- 照片：`PHOTOS` 数组内六个 `aka.doubaocdn.com` 链接
- 背景音乐：`bgm` 音频链接

## 部署

本仓库是 GitHub Pages 用户主页仓库，`main` 分支根目录即线上站点；推送 `index.html` 后 Pages 自动更新，无需额外配置。
