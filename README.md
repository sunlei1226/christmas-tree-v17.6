# Grand Luxury Tree v17.6.5 🎄

飞书文档《12.13号圣诞树代码🎄V17.6版本》里的单文件 Three.js 粒子圣诞树，已做**完全离线化改造**：不再依赖被墙的 cdn.jsdelivr.net，所有运行库、MediaPipe WASM 与手势模型都放在本仓库内。

- 原文来源：https://github.com/Hwescon/christmas-tree-v17.6
- 本仓库改造：依赖全部落到 `vendor/` 与 `assets/`，Google Fonts 已移除（改用系统字体兜底）

## 目录结构

```
index.html                    页面本体（UI + 粒子树 + 手势逻辑）
vendor/three/three.module.js  Three.js r160
vendor/three/addons/          postprocessing / shaders / environments
vendor/mediapipe/             tasks-vision 0.10.3（ESM bundle + WASM）
assets/hand_landmarker.task   MediaPipe 手势模型（float16）
```

## 使用方式

必须通过 http(s) 打开（摄像头与模块加载需要安全上下文，`file://` 不行）：

```bash
python3 -m http.server 8123
# 打开 http://127.0.0.1:8123/
```

在线版：GitHub Pages（见仓库 About 里的链接）。首次进入会加载约 27MB 资源，之后走缓存。

## 交互

| 操作 | 效果 |
| --- | --- |
| 空格 / Z | 聚合 / 散开 |
| X | 抓取照片（把上传的照片变成树上的装饰） |
| 方向键 | 旋转视角 |
| 鼠标拖拽 | 旋转；滚轮缩放 |
| 摄像手势 | 握拳切主题、比耶开雪景、点赞/比心触发特效 |

左侧面板可改祝福语、字体风格、字号颜色、背景音乐、粒子密度、雪花参数；可上传照片与 mp3。

## 说明

- 摄像头不可用（无权限/无设备）时自动回退到鼠标键盘模式，不影响页面渲染。
- 媒体查询与移动端底栏已保留，手机浏览器可直接玩。
