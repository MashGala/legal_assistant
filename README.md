私人法律顾问 (Personal Legal Consultant)

这是一个基于 Google Gemini API 构建的单页面应用 (SPA)，用于提供实时、权威的中华人民共和国法律信息摘要和法规引用。

项目特点

单一文件部署 (SPA): 所有 HTML、CSS 和 JavaScript 代码都包含在一个 legal_assistant.html 文件中，方便部署。

实时信息: 利用 Google Search Grounding 功能，确保查询结果基于最新的网络信息，提供最新的法律法规和司法实践。

法规引用: 强制模型在结果中完整显示相关的法律条文（法规名称、条款编号和具体内容），保证信息的严谨性。

语音朗读 (TTS): 支持将查询结果进行朗读。

文件结构

本项目仅包含一个核心文件：

legal_assistant.html: 应用的全部代码。

部署上线指南

由于这是一个静态 HTML 文件，您可以选择任何支持静态网站托管的平台进行部署，例如 GitHub Pages、Netlify、Vercel 或传统的 Web 服务器 (FTP)。

步骤 1：获取 API Key

您需要一个有效的 Google Gemini API Key 才能使应用运行。

访问 Google AI Studio 获取您的 API Key。

重要配置: 打开 legal_assistant.html 文件，找到 <script type="module"> 区域的顶部，将 const apiKey = ""; 中的空字符串替换为您的实际 API Key。

// 替换这里的 ""
const apiKey = "YOUR_GEMINI_API_KEY_HERE"; 


步骤 2：选择部署方式 (以 Netlify 为例)

Netlify 和 Vercel 等平台提供了最简单的静态网站部署方式：

创建 GitHub/GitLab/Bitbucket 仓库: 将 legal_assistant.html 文件上传到一个新的 Git 仓库中。

连接到托管平台: 登录 Netlify 或 Vercel 账号。

新建站点: 选择 "Import from Git" 并连接您刚才创建的仓库。

配置部署:

基础目录 (Base Directory): 保持空白。

构建命令 (Build Command): 保持空白 (因为这是纯静态 HTML)。

发布目录 (Publish Directory): 保持空白或设置为 ./。

部署: 点击部署按钮，平台将自动上传您的 legal_assistant.html 文件并为您分配一个公共 URL。

步骤 3：直接上传 (适用于传统 Web 服务器)

如果您有自己的 Web 服务器 (如 Apache, Nginx)，您只需：

通过 FTP 或文件管理器，将配置好 API Key 的 legal_assistant.html 文件上传到服务器的公共目录 (例如 public_html 或 www)。

通过您的域名访问该文件，例如 https://yourdomain.com/legal_assistant.html。

注意事项

法律免责声明: 应用提供的任何信息都是基于网络搜索的参考摘要，不构成正式的法律建议。

API 安全: 建议在生产环境中，通过一个后端代理服务器来调用 Gemini API，而不是直接在前端暴露 apiKey。但由于本项目为单一文件应用，我们采用直接调用的方式。