# HTML 网页小工具集

一组纯前端、零依赖的单文件 HTML 小工具。每个工具都是一个独立的 `.html`，无需安装、无需构建打包，浏览器直接打开即可使用；处理过程在本地完成，数据不上传。

## 特性

- **单文件交付**：样式、脚本、资源全部内联，复制单个 HTML 即可使用。
- **零外部依赖**：除 `vtracer.html` 内嵌的 WASM 矢量转换引擎外，不加载任何 CDN、字体或第三方库，可离线运行。
- **本地隐私**：图片、音频、文本等均在浏览器内处理，不发送到服务器。
- **互不影响**：各工具相互独立，可单独使用、单独修改。

## 工具清单

| 文件 | 名称 | 功能说明 |
| --- | --- | --- |
| `vtracer.html` | 位图转矢量（SVG） | 基于内嵌 VTracer WASM，把图片转成 SVG 矢量图。提供高保真 / 标准 / 极致还原 / 海报插画 / 照片卡通 / 均衡优化 / 黑白线条等预设，支持颜色聚类与分水岭、轮廓曲线平滑、去碎边、颜色精度与分层差调节，转换前后对比预览，可下载 SVG。 |
| `audio-trimmer.html` | 多轨音频剪辑 | 添加多条音轨，共享时间线与选区；支持按播放头分割、保留 / 删除选区、倍速、各轨音量与静音独立控制、撤销重做，多轨混合并防削波后导出 WAV。支持 MP3 / WAV / M4A / OGG / FLAC / AAC 等可解码格式。 |
| `color-picker.html` | 在线拾色器 | HSV 面板选色，RGB / HEX / HSL 互转与复制，预设色板、历史颜色记录；Chrome / Edge 可直接拾取屏幕颜色。颜色数据仅保存在本地。 |
| `json-tool.html` | JSON 工具集 | 解析校验、格式化、压缩成一行、压缩转义、JSON 着色视图、Unicode 中文互转、JSON / XML 互转、实体编码 / 解码、两段 JSON 对比。 |
| `markdown-editor.html` | Markdown 编辑器 | 左侧编辑、右侧实时预览，工具栏支持标题、加粗、斜体、删除线、代码、列表、编号、任务清单、引用等；可导入 / 导出 `.md`，复制 Markdown 或 HTML，内置示例文档。 |
| `mind-map.html` | 思维导图编辑器 | 节点的子节点 / 同级添加、折叠、编辑、删除；支持导入 / 导出 JSON、导出 / 复制 Markdown、导出 PNG，可新建空白或清空内容。 |
| `password-generator.html` | 密码生成器 | 按字符集与长度生成密码，可自定义排除字符（如易混淆的 `0 o O`），批量生成并保留本次生成记录。 |
| `slice.html` | 图片四角拼接 · 裁角合并 | 上传图片后调整切割线，将四角 / 分块靠拢合并，预览拼接结果并下载合并后的 PNG。 |
| `sprite-player.html` | 序列图播放器 · 雪碧图分帧预览 | 拖入一张雪碧图，设置行列数后按帧循环播放；支持帧率调节、正反放、单步跳转、进度拖拽、带编号的分帧网格核对，可导出当前帧 PNG。 |
| `svg-to-png.html` | SVG 转 PNG · 高清导出 | 粘贴 SVG 源码，可选 1×–5× 倍率或自定义尺寸（留空则按倍数），渲染为高清 PNG 并下载。 |

## 使用方式

### 方式一：直接打开（推荐）

直接双击对应的 `.html` 文件，或将其拖入 Chrome / Edge 浏览器即可。

### 方式二：本地静态服务器（可选）

如果希望通过 `http://` 方式访问，在本目录启动一个静态服务器：

```powershell
cd J:\AIWorkSpace\Tool
python -m http.server 8080
```

然后在浏览器打开 <http://localhost:8080/>，点击对应工具页面即可。

## 目录结构

```
Tool/
├── vtracer.html          # 位图转矢量 SVG（内嵌 WASM）
├── audio-trimmer.html    # 多轨音频剪辑，导出 WAV
├── color-picker.html     # 在线拾色器
├── json-tool.html        # JSON 在线工具集
├── markdown-editor.html  # Markdown 编辑器
├── mind-map.html         # 思维导图编辑器
├── password-generator.html # 密码生成器
├── slice.html            # 图片四角拼接 / 裁角合并
├── sprite-player.html    # 雪碧图序列帧播放器
├── svg-to-png.html       # SVG 转 PNG 高清导出
└── README.md             # 项目说明
```

## 浏览器兼容

- 推荐使用最新版 **Chrome / Edge**（Chromium 内核）。
- 「屏幕取色」功能依赖 Chromium 内核，其他浏览器仍可使用面板选色。
- 音频解码、WAV 导出依赖浏览器 Web Audio 与 Canvas 能力。

## 备注

- `vtracer.html` 的矢量转换在本地 WASM 引擎中完成，不会把图片上传到远端。
- 修改任一工具时，无需重新构建；保存 HTML 后刷新浏览器即可生效。
