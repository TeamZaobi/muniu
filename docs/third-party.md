# 第三方软件与源码位置

木牛为独立发行的研究工具，与 DeepSeek 及以下各项目的维护者无隶属关系。木牛自有内容的 MITNC-1.0 条款不替代第三方许可。DSH 插件复用用户安装的 DSH Web。以下打包说明针对独立 macOS 应用。

在 Finder 中选择木牛，使用「显示包内容」，进入 `Contents/Resources/research`。这里保留了第三方包、许可文本及版本清单。安装包内的 `THIRD-PARTY` 目录另附组件索引和许可证副本。

- [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) 的 npm 版本为 0.4.1-alpha.1。DSH 核心版权归 DeepSeek，按 MIT 许可发行。参见 `node_modules/@deepseek-ai/dsh/LICENSE` 及各组件目录。
- [Node.js](https://nodejs.org/dist/v24.22.3/) 的许可和依赖声明见 `NODE-LICENSE.txt`。[Python](https://www.python.org/downloads/source/) 的声明见 `lib/python3.12/LICENSE.txt`。
- [LibreOffice Kit](https://github.com/deepseek-ai/dsh-libreoffice-kit) 的引擎包位于 `node_modules/@deepseek-ai/libreoffice-kit-darwin-arm64`。参见 `licenses/`、`sources/` 和 `prebuilds.json`。随包包括补丁、构建脚本及相应源码说明。[LibreOffice 基线源码](https://github.com/LibreOffice/core/tree/bce0998afefdbc355585ca324285661a2170ba77)及包内 `sources/core-changes.patch` 对应随附版本。也可获取 [npm 引擎包与源码资料](https://registry.npmjs.org/@deepseek-ai/libreoffice-kit-darwin-arm64/-/libreoffice-kit-darwin-arm64-0.2.4.tgz)。相关文件按 MPL 2.0 等原许可提供。
- 图像处理包含 [sharp 0.35.5](https://github.com/lovell/sharp/tree/v0.35.5)、[libvips 8.18.7](https://github.com/libvips/libvips/tree/v8.18.7) 与依赖。相应的[完整版本表](https://github.com/lovell/sharp-libvips/blob/v1.3.4/versions.properties)、[构建工程和源码下载脚本](https://github.com/lovell/sharp-libvips/tree/v1.3.4)、[第三方声明](https://github.com/lovell/sharp-libvips/blob/v1.3.4/THIRD-PARTY-NOTICES.md)及包内 `node_modules/@img/*/versions.json` 可用于定位源文件。原生动态库在 `node_modules/@img/sharp-libvips-darwin-arm64/lib` 下。另含 `@img/sharp-wasm32`。参见各包的 README 和许可文件。相关库受 LGPL 3.0 或更高版本等许可保护。保留按许可获取、修改、替换、重新链接这些库和为调试这些修改而逆向工程的权利。

所有来源链接均指向上游。包中未引入对上述库源码的本项目修改。应用的本地签名不同于上游签名。完整的依赖解析版本、npm 压缩包地址和校验值见随附的 `package-lock.json`。如发现缺失的署名、源文件或许可信息，请在仓库提交不含敏感信息的问题。
