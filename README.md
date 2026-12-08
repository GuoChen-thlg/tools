# 工具箱 · Toolbox

一个纯前端的在线工具箱，所有计算都在浏览器本地完成，输入的内容不上传服务器。

**站点地址：<https://tools.thlg.xyz>**

---

## 这是什么

这个仓库只存放站点构建产物，供 GitHub Pages 托管。源码在私有仓库中维护。

如果你是在搜索某个工具时找到了这个仓库，直接访问上面的站点地址即可，页面可以直接使用，不需要注册或安装任何东西。

## 提供哪些工具

目前有 19 个工具，分成两类。

### 开发工具

| 工具                                                       | 说明                                               |
| ---------------------------------------------------------- | -------------------------------------------------- |
| [JSON 格式化](https://tools.thlg.xyz/dev/json-beautify/)   | 格式化、压缩与校验 JSON，实时提示语法错误位置      |
| [JSON 校验](https://tools.thlg.xyz/dev/json-validate/)     | 校验语法并定位错误行列，给出节点数、深度与类型统计 |
| [JSON 对比](https://tools.thlg.xyz/dev/json-diff/)         | 递归比较两段 JSON，按路径列出新增、删除与修改      |
| [YAML / JSON 互转](https://tools.thlg.xyz/dev/yaml-json/)  | 双向转换，保留结构，出错时给出行号                 |
| [Base64 编解码](https://tools.thlg.xyz/dev/base64/)        | 支持中文与 emoji，可选 URL 安全字符集              |
| [Unicode 编解码](https://tools.thlg.xyz/dev/unicode/)      | 文本与 `\uXXXX`、U+ 码点、HTML 实体互转            |
| [URL 编解码](https://tools.thlg.xyz/dev/url-codec/)        | 组件编码与整条链接编码两种模式                     |
| [URL 解析](https://tools.thlg.xyz/dev/url-parse/)          | 拆解协议、主机、路径、查询参数与锚点               |
| [哈希生成](https://tools.thlg.xyz/dev/hash/)               | MD5、SHA-1、SHA-256、SHA-384、SHA-512              |
| [正则测试](https://tools.thlg.xyz/dev/regex/)              | 实时匹配高亮、捕获分组、替换预览                   |
| [密码强度检测](https://tools.thlg.xyz/dev/password-check/) | 给出熵值、命中的弱点与改进建议                     |
| [随机密码](https://tools.thlg.xyz/dev/password-gen/)       | 基于浏览器加密安全随机数生成                       |
| [颜色转换](https://tools.thlg.xyz/dev/color/)              | HEX、RGB、HSL 互转，带对比度参考                   |
| [User Agent 解析](https://tools.thlg.xyz/dev/ua-parse/)    | 识别浏览器、内核、操作系统与设备类型               |
| [UUID 生成](https://tools.thlg.xyz/dev/uuid/)              | 批量生成 UUID v4                                   |
| [时间戳转换](https://tools.thlg.xyz/dev/timestamp/)        | Unix 时间戳与日期互转，同时给出 UTC                |

### 图片工具

| 工具                                                        | 说明                                                   |
| ----------------------------------------------------------- | ------------------------------------------------------ |
| [图片压缩](https://tools.thlg.xyz/image/image-compress/)    | 批量压缩 JPG、PNG、WebP，逐张对比画质与体积            |
| [图片格式转换](https://tools.thlg.xyz/image/image-convert/) | PNG、JPEG、WebP、AVIF、BMP、TIFF、ICO、SVG 互转        |
| [图片编辑器](https://tools.thlg.xyz/image/image-editor/)    | 加文字、表情、箭头、形状与马赛克，支持裁剪、图层与撤销 |

## 为什么在浏览器里做

需要格式化的 JSON 里常常带着内部接口地址和密钥字段，需要压缩的截图可能是还没公开的设计稿。把它们传到陌生服务器上，是一笔没必要冒的风险。浏览器本身就有能力完成这些计算，所以不需要后端。

这也是本站不限使用次数、不限文件大小的原因——没有服务器成本，就不需要用限制来分摊开销。

## 反馈

发现问题或有功能建议，请通过 [Issues](https://github.com/GuoChen-thlg/tools/issues/new/choose) 提交，那里有分类模板。

## 说明

- 本仓库的内容由构建流程自动生成，**请勿直接提交修改**，下次部署会被覆盖
- 源码仓库不公开，因此这里看不到实现代码
- 站点自身的隐私政策见 <https://tools.thlg.xyz/privacy/>，服务条款见 <https://tools.thlg.xyz/terms/>
