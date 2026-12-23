- https://github.com/D4Vinci/Scrapling
- https://github.com/cutetailbud/ruyijs
- https://github.com/h4ckf0r0day/obscura
- https://github.com/VeNoMouS/cloudscraper.git
- https://github.com/MetaAgentX/OpenCaptchaWorld
- https://github.com/MetaAgentX/NextGen-CAPTCHAs
- https://github.com/SnailSploit/Captch-Solver


### 🧭 先看全景：从哪里找“全量清单”

如果希望自己持续发现新项目，以下几个 GitHub 上的 Awesome 列表是很好的起点，它们按工具类型或语言做了系统整理：

*   **edwardtay/awesome-scrapers**：100+ 工具，按“AI 提取、隐身浏览器、MCP 服务器、代理与验证码”等任务场景分类，非常直观。
*   **spinov001-art/awesome-web-scraping-2026**：130+ 工具，覆盖 Python、JS、Go、Rust，侧重反检测、代理和云平台，每周更新。
*   **BruceDone/awesome-crawler**：经典的多语言爬虫合集，虽然更新频率不高，但覆盖面广，包含许多经典项目。

---

### 🧰 核心项目分类整理

下面的分类结合了你提到的两个项目的特点，并补充了生态中其他值得关注的选择。

#### 1. 通用型 / 生产级框架
这类工具适合构建结构清晰、可维护的大规模爬虫系统。

*   **Scrapy (Python)**：生态最成熟的爬虫框架之一，内置并发、中间件、管道和导出功能，适合需要长期稳定运行的复杂抓取任务。
*   **Crawlee (Node.js / Python)**：Apify 出品的可靠爬虫库，统一封装了 HTTP 请求、Playwright/Puppeteer 浏览器、Cheerio/JSDOM 解析，并自带代理轮换和持久化队列。
*   **Colly (Go)**：Go 语言中非常流行的轻量级爬虫框架，以高性能和简洁的 API 著称，适合需要高并发、低资源占用的抓取场景。

#### 2. AI / LLM 友好型（输出干净 Markdown/结构化数据）
如果你的下游是 RAG 或智能体，这类工具可以直接把网页“洗”成干净的语料，省去自己写解析器的麻烦。

*   **Firecrawl (TypeScript)**：Star 数极高的项目，能将整站转换为 LLM-ready 的 Markdown 或结构化数据，提供 API 和自托管方案。注意其核心采用 AGPL-3.0 协议。
*   **Crawl4AI (Python)**：专为 LLM 设计的爬虫，支持按 CSS schema 提取结构化数据，内置爬取队列，部署选项灵活（库/CLI/Docker），Apache-2.0 协议相对友好。
*   **ScrapeGraphAI (Python)**：用自然语言描述来定义抓取流程，通过图管道 + LLM 提取数据，适合不想写复杂选择器的场景。
*   **trafilatura (Python)**：专注于**正文提取**的库，在文章类页面的“去噪”上表现非常出色，常被用于构建高质量的文本数据集。

#### 3. 反检测 / 隐身 & 自适应选择器
这一方向直接对应你提到的 **Scrapling** 和 **obscura** 的核心场景。

*   **Scrapling (Python)**：主打“不可检测”和“自适应”抓取。其 `Fetcher` 支持 TLS 指纹伪装，并能自适应页面改版，减少选择器失效带来的维护成本。
*   **undetected-chromedriver (Python)**：专门为 Selenium 提供反检测补丁的库，绕过 Cloudflare 等基础 bot 检测的常用手段。
*   **SeleniumBase (Python)**：集爬取、测试、报告于一体的框架，其 **UC Mode** 提供了开箱即用的隐身能力，在需要浏览器自动化时是一个稳健的选择。
*   **Harvest (Python)**：宣称可绕过 Cloudflare，并利用 LLM 进行自然语言提取，可本地运行、无需 API key，适合对隐私和部署有要求的场景。
*   **Dhole (Python)**：智能升级策略，HTTP 请求被拦截时自动切换到隐身浏览器（Patchright）并求解验证码，还支持 PDF OCR 输出 Markdown。

#### 4. 浏览器自动化（处理 JS 重型页面）
当目标页面严重依赖 JavaScript 渲染时，纯粹的 HTTP 抓取往往力不从心，需要这类工具介入。

*   **Playwright (多语言)**：微软出品的浏览器自动化工具，支持 Chromium、Firefox、WebKit，API 现代且稳定，是构建自定义爬虫时驱动浏览器的首选之一。
*   **Puppeteer (Node.js)**：Chrome 团队维护的 Node.js 库，通过 DevTools Protocol 控制 Chrome/Chromium，在前端生态中应用极广。
*   **browser-use (Python)**：Star 数很高的项目，让 AI 智能体直接**控制浏览器**来完成任务，适合需要“像人一样操作网页”的复杂交互场景。

#### 5. 高性能 / 多语言引擎（Rust / Go / C# 等）
如果你的团队技术栈不限于 Python，或者对性能有极致要求，可以关注这些项目。

*   **Kreuzcrawl / Crawlberg (Rust 核心，多语言绑定)**：高性能 Rust 爬取引擎，提供 Python、Node.js、Go、Java 等 10 余种语言的绑定，适合希望用同一套引擎覆盖多技术栈的团队。
*   **Crawlab (Go)**：分布式爬虫**管理平台**，本身不直接抓取，但可以统一调度和管理用任何语言、任何框架编写的爬虫，适合已经有一定规模爬虫资产的团队。
*   **Apache Nutch (Java)**：Apache 顶级的可扩展爬虫框架，历史悠久，适合需要深度定制和大规模分布式抓取的场景。
*   **Abot (C#)**：跨平台的 C# 爬虫框架，注重速度和灵活性，是 .NET 生态中较少见的专注抓取的选择。

#### 6. 轻量 / 专项工具
*   **WebSweep (Python)**：专为**研究者**设计的高吞吐抓取库，无需分布式编排，适合定期监控大量网站并提取少量结构化字段。
*   **SkyCrawler (Python)**：面向规模化抓取，强调跨 worker 的分区与断点续传，适合需要长时间运行的采集任务。
*   **MediaCrawler (Python)**：针对中文媒体平台（如小红书、抖音等）的爬虫，重点处理各平台的签名与反检测，有特定平台需求时参考价值较高。

### 💎 如何选择

抓取领域没有“唯一最佳”，选型通常取决于三个维度：**页面渲染方式（静态/JS）、反爬强度、以及下游对输出格式的要求**。

*   **需要干净的 LLM 语料** → 优先看 **Firecrawl、Crawl4AI、trafilatura**。
*   **面对强反爬/页面频繁改版** → 关注 **Scrapling、SeleniumBase (UC Mode)、Harvest**。
*   **需要像人一样操作浏览器** → **Playwright、Puppeteer、browser-use**。
*   **追求性能/多语言栈** → 了解 **Kreuzcrawl/Crawlberg、Colly**。
*   **构建大型生产系统** → **Scrapy、Crawlee** 生态最成熟。
