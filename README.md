# 发票打印排版处理工具

把多张电子发票（PDF / 图片）合排到一张纸上，生成排好版的 PDF 拿去打印。
全部处理都在本机浏览器里完成，文件不会上传到任何服务器，断网也能用。
当前版本 v1.9.0。

> **只想用、不想折腾**：到 [Releases 页面](https://github.com/xianer235/invoice-print-tool/releases/latest)
> 下载 `invoice-print-tool-offline-v1.9.0.html`，保存到本地用浏览器打开即用——无需安装、无需联网，也可以随意拷贝分享。

## 功能

- 支持 PDF、JPG、PNG；自动识别手机照片的 EXIF 方向并转正
- 三种排版模式：
  - **标准留白**：按「列数 × 行数」网格排布，页边距、发票间距可调
  - **贴边无白边**：发票紧贴纸边、互相紧贴，每排独立算高度铺满纸宽，只在交界处留裁剪虚线
  - **按比例**：直接指定发票缩放百分比（100% = 原始大小），程序按纸张和比例自动决定每页放几张
- **兼容打印（可选）**：把发票按 300dpi 转成图片嵌入排版 PDF，输出文件里不含字体，
  换任何电脑、任何打印机都不会丢字或变方框。代价是文字不可选中、文件变大，默认关闭
- 常用排布一键切换（2 / 4 / 6 / 9 张），纸张支持 A4 竖版、A4 横版、A5 竖版
- 自动旋转占满格子（横向发票自动转 90°）
- 实时预览：改任何设置自动重排；整页 / 适宽 / 100% 或直接输入百分比，鼠标按住可拖动平移
- 排版设置记忆在浏览器本地，下次打开自动恢复
- 拖拽调整发票顺序、按文件名排序

## 使用方法

### 普通用户：下载即用

到 [Releases 页面](https://github.com/xianer235/invoice-print-tool/releases/latest) 下载
`invoice-print-tool-offline-v1.9.0.html`（约 3.9 MB），保存到本地，用浏览器打开即可。
单文件应用：排版引擎、中文字符映射表、标准字体全部内嵌在文件里，**无需安装、无需联网**。
下载后可随意重命名，不影响使用。需要较新版本的 Chrome / Edge / Safari / Firefox。

### 开发者

```bash
git clone https://github.com/xianer235/invoice-print-tool.git
cd invoice-print-tool
node build-offline.mjs        # 生成单文件离线版，双击即用
```

改代码时用开发版 `发票打印排版处理工具-仙儿.html`：它需要和 `lib/` 文件夹放在一起，
并通过本地 HTTP 服务打开——不要直接双击 file:// 打开，浏览器会拦截 file:// 下的 worker 脚本：

```bash
# 在项目目录下任选一个：
python3 -m http.server 8000
# 或
npx serve .
```

然后访问 `http://localhost:8000/发票打印排版处理工具-仙儿.html`。
改完源码后重新跑一次 `node build-offline.mjs`，离线版才会更新。

## 构建说明

`build-offline.mjs` 做三件事：

1. 把 `lib/` 里的 pdf.js 和 pdf-lib 内联进页面，替换掉外链脚本
2. 把 pdf.worker.min.js 以 Blob 方式注入——worker 不能当普通脚本内联，file:// 下也不允许加载本地 worker 路径
3. 把 168 个 CMap 字符映射表和标准字体转成 base64 内嵌——这是中文发票文字能正常显示的关键，缺了就会只剩表格线和印章

构建只依赖 Node.js 内置模块，不需要 `npm install`。

## 目录结构

```
├── 发票打印排版处理工具-仙儿.html    # 开发版源码：单文件应用，界面和排版逻辑都在里面
├── build-offline.mjs                # 离线版构建脚本
├── lib/                             # 第三方库与资源，随上游发行版分发、未修改
│   ├── pdf.min.js                   # pdf.js 3.11.174（Apache-2.0）
│   ├── pdf.worker.min.js            # pdf.js worker
│   ├── pdf-lib.min.js               # pdf-lib 1.17.1（MIT）
│   ├── cmaps/                       # 168 个 CMap 字符映射表（BSD-3-Clause）
│   └── standard_fonts/              # Foxit / Liberation 标准字体
├── LICENSE                          # 本项目源码许可（MIT）
├── THIRD-PARTY-NOTICES.md           # 第三方组件许可证清单
└── README.md
```

构建产物 `发票打印排版处理工具-仙儿-离线版.html` 已被 `.gitignore` 排除，不随仓库分发；
已构建好的版本在 [Releases 页面](https://github.com/xianer235/invoice-print-tool/releases/latest) 直接下载。

## 已知限制

- 不支持 OFD 格式（铁路电子发票可在 12306「已开票」里重新下载为 PDF）
- 加密的 PDF 可以尝试排版，但内容可能是空白
- 预览最多显示前 12 页，生成的 PDF 不受此限
- 贴边模式无法去掉发票 PDF 页面本身自带的白边
- 打印时请选「实际大小 / 100%」，不要选「适应页面」，尺寸才准
- **打印丢字/变方框**：部分电子发票 PDF 没有把中文字体嵌进文件，靠本机字体顶替，
  换台电脑就会丢字。生成前勾上「兼容打印」把发票转成 300dpi 图片即可彻底避免，
  代价是 PDF 里的文字不能选中/搜索，文件也会变大

## 隐私

所有处理都在浏览器本地完成：文件读取、渲染、生成 PDF 全部在页面内，没有任何网络请求、上传或统计。

## 许可证

本项目源码以 [MIT](LICENSE) 许可发布。
`lib/` 目录下的第三方组件保留其原有许可证，详见 [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)。
