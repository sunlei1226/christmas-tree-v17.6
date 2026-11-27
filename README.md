# christmas-tree-v17.6

网页版 3D 旋转圣诞树 · 单文件 Canvas 实现。

在线预览：开启 GitHub Pages 后访问 `https://<你的用户名>.github.io/christmas-tree-v17.6/`

## 说明

原作为 [ZekangLi-Zico/Christmas-Tree](https://github.com/ZekangLi-Zico/Christmas-Tree)（Python + Pygame），本版本把粒子生成与俯视投影逻辑移植为纯前端 Canvas 渲染：

- 5 万树粒子（70% 螺旋灯带 + 30% 填充）、地面光环、空中星点、树顶 3D 爱心、前景 2D 大雪花
- 旋转速度 0.27 rad/s，粉色系配色，与原版一致
- 自适应窗口分辨率，带像素上限与低帧自动降级
- 可调参数集中在 `index.html` 的 `CFG`，祝福文字改 `SUBTITLE`
