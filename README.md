# 📑 发票查验 API/MCP (Invoice Verification API/MCP)


一个简单、稳定、快速的 **全国增值税发票/财政票据/电子发票/通用定额发票查验 API**，帮助开发者和企业高效对接发票查验服务。  

## 🚀 功能特色
- ✅ 新增发票查验MCP服务，助您的AI变得更强  
- ✅ 支持全国增值税发票、财政电子票据、定额发票、区块链发票等查验  
- ✅ 实时查验，返回官方查验结果  
- ✅ 多语言 SDK：Java、Python、Go、Node.js、C++、C#、PHP  
- ✅ 支持小程序、Web、服务器端接入  
- ✅ 免费试用 + 商业套餐  

## 📦 快速开始

### 1️⃣ 获取 API Key
👉 [点击开通服务](https://fpzwcx.com/apiv1/register.html) 即可获得免费试用额度。

### 2️⃣ API 调用示例

#### Curl
```bash
curl -X POST https://fpzwcx.com/v1/check_zzs/info \
-H "Content-Type: application/json" \
-H "Authorization: Bearer <your_AppCode>" \
-d '{
  "fpdm": "10987654321",
  "fphm": "87654321",
  "kprq": "2025-01-01",
  "bhsje": "100.00",
  "jym": "654321"
}'
```


> 其他语言 SDK（Java、Python、Go、Node.js、C++、C#、PHP）请参考 [SDK 目录](./SDK)  

## 📚 文档
完整 API 说明文档 👉 [点击查看](https://fpzwcx.com)  

### 发票查验 MCP 服务

通过 Model Context Protocol (MCP)，您可以直接将发票查验能力无缝集成到 智能体 或企业内部的 AI Agent 中。这使 AI 从“对话工具”升级为“可执行财务任务的智能助手”，显著提升自动化水平和运营效率。👉 [点击查看](https://fpzwcx.com/apiv1/mcpGuide.html)


## 🛠️ SDK 目录
- [Java SDK](./SDK.md#java)  
- [Python SDK](./SDK.md#python)  
- [Go SDK](./SDK.md#go)  
- [Node.js SDK](./SDK.md#nodejs)  
- [C++ SDK](./SDK.md#c)  
- [C# SDK](./SDK.md#c-1)  
- [PHP SDK](./SDK.md#php)  

## 🧑‍💻 使用场景
- 企业财务系统自动验真  
- 票据报销系统自动查验  
- 审计、税务、风控场景  
- 发票录入 & OCR 校验  


## 📬 联系我们
- 官网：[https://fpzwcx.com](https://fpzwcx.com)  
```