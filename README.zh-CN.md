# Mendroll · 核对 Snapchat 回忆导出包

[免费在线检查](https://mendroll.prettylace32.chatgpt.site/?from=github) · [查看样例清单](./expected.csv) · [English](./README.md)

两次下载的文件数量不同，有时是因为文字和贴纸单独保存成图层。核对照片和视频时，先看媒体编号，再看对应的原件和图层是否齐全。

## 先用模拟数据试一次

- **在线**　打开免费检查页，点「用样例试一试」。网页在浏览器里处理文件。
- **离线**　在仓库里点 Code → Download ZIP，解压下载的工具包，用电脑浏览器打开 `Mendroll-Check.html`。可以断网运行。
- **自己复核**　把两份模拟 ZIP 分别放进 A 和 B，打开逐个校验，开始核对。10 项中有 3 项可补，分别缺原件、图层和一整组文件。另有 1 项找不到、1 项有冲突、1 项仅在 B 中、4 项 A 已有。

![两份模拟 ZIP 的核对结果](./checker-report.png)

## 核对自己的文件

1. 在 [Snapchat 我的数据](https://help.snapchat.com/hc/en-us/articles/7012305371156-How-do-I-download-my-data-from-Snapchat) 申请导出回忆。若能选 JSON，请一并导出。
2. 把同一次导出的所有分卷选入 A。另一批同账号、日期重叠的 ZIP 选入 B。不用解压这些文件。只有一批也可先查缺项和损坏文件。
3. 查看警告和预览，保留两批原始下载。用免费的 CSV 按分卷和文件名复制到新文件夹。原件与图层仍分开保存。

缺几项可以手动复制。只有 B 中有匹配文件且需要批量打包时，才考虑[一次付费 5 美元的离线完整版](https://haozyan.gumroad.com/l/mendroll?utm_source=github&utm_medium=readme&utm_campaign=mendroll_launch&utm_content=zh)。两批都没有的文件，完整版也无法恢复。

自动匹配依赖稳定的媒体编号。不同导出格式可能有差异，大于 512 MiB 的单个文件会被标记。此版本已用模拟样例验证。反馈问题时请使用虚构示例，不要分享 ZIP、CSV、照片、视频、媒体编号或下载链接。

本工具独立开发，与 Snapchat 和 Snap Inc. 无隶属关系。内置的 [zip.js](./zip.js-LICENSE.txt) 保留原许可。
