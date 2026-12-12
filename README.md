# YOUAI Chat

[中文使用指南](./README.zh-CN.md) · [English guide](./README.en.md) · [配置 Workers 代理](./cf-worker/README.md)

在同一个界面里切换 Gemini、Claude 和兼容 OpenAI 接口的模型。你可以上传图片，在历史会话里搜索关键词，把对话导出为 Markdown 或 JSON。

| 想做什么 | 从哪里开始 |
| --- | --- |
| 发起第一轮对话 | 在设置中配置供应商，选择模型后输入问题 |
| 对照网页资料回答 | 配置 Tavily 或 Serper，开启网络搜索并选择引用格式 |
| 保存对话 | 打开目标会话，选择 Markdown 便于阅读，或选择 JSON 便于处理 |

## 本地运行

使用 Node.js 20 或更高版本，在终端运行以下命令。

```sh
git clone https://github.com/YOUYCG/YOUAI.git
cd YOUAI
npm install
npm run dev
```

打开终端中显示的本地地址。要预览生产构建，运行 `npm run build`，再运行 `npm run preview`。

## 部署

静态托管的构建命令为 `npm install && npm run build`，输出目录为 `dist`。本仓库没有提交 npm 锁文件，首次安装请用 `npm install`。

请勿将共享 API 密钥写入前端构建变量。浏览器可以读取打包后的变量值。公开部署时，请在服务端配置密钥，并为代理设置访问控制和用量限制。
