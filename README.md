# Grand Luxury Tree v17.6.5

单文件 Three.js 圣诞树，带 MediaPipe 手势控制。源自 [Hwescon/christmas-tree-v17.6](https://github.com/Hwescon/christmas-tree-v17.6)。

## 在线地址

https://zxiansen.github.io/christmas-tree-v17.6/

## 文件说明

| 文件 | 说明 |
| --- | --- |
| `index.html` | 页面本体：three.js 与业务代码已内联，MediaPipe 打成全局 `__MPVISION` |
| `vision_wasm_*.wasm` / `vision_wasm_*.js` | MediaPipe Tasks Vision 的 wasm 运行时（SIMD / 非 SIMD 两套） |
| `hand_landmarker.task` | 手部关键点模型 |

> 与原版的区别：three.js、MediaPipe 全部改为本地/同目录资源，不再依赖 `cdn.jsdelivr.net`、`storage.googleapis.com`、`raw.githubusercontent.com`（这几处在国内网络下不可达）。

## 操作

- 桌面：空格聚合、Z 散开、X 抓图；左侧面板可调祝福语、字体、粒子与雪花密度。
- 手机：底部工具条（聚合 / 散开 / 抓图 / 镜头 / 设置），拖拽旋转、双指缩放。
- 手势：需要摄像头授权，页面必须走 HTTPS（Pages 满足）。
