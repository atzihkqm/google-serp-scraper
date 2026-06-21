# Google SERP API + Node.js 完整实战指南：怎么抓取搜索结果？哪个 API 最好用？如何处理反爬限制？（含 ScraperAPI 代码示例与套餐对比）

有时候你只是想知道——某个关键词在 Google 上排第几，竞争对手的页面标题是什么，有哪些 People Also Ask 问题值得写文章。

然后你打开浏览器，手动看了半天，复制粘贴，感觉自己在做 20 年前的事。

用 Node.js 写个爬虫自己抓？好主意。但 Google 有反爬机制，IP 被封是分分钟的事，还要自己维护 proxy 池、破解 CAPTCHA、解析 HTML……这一套下来，光是"基础设施"就能把你整崩。

所以现在大多数开发者的选择是：用 **Google SERP API**，直接拿结构化 JSON 数据，省去一切麻烦。

这篇文章就来聊聊怎么在 Node.js 里接入 Google SERP API，以及为什么 **ScraperAPI** 是里面性价比比较突出的一个选择。

---

## 什么是 Google SERP API，为什么要用它？

SERP 是 Search Engine Results Page 的缩写，就是你搜索关键词后看到的那一页——有机结果、广告、知识卡片、People Also Ask、视频等等。

手动抓这些数据的问题：

1. Google 会检测异常请求，轻则返回空结果，重则封 IP
2. HTML 结构随时可能变，你的 CSS selector 随时可能失效
3. JavaScript 渲染的内容用普通 HTTP 请求根本拿不到
4. 大规模抓取需要 proxy 轮换，成本不低

**Google SERP API** 的做法是：API 服务商帮你搞定上面所有的事，你只需要发一个 HTTP 请求，收到一个干净的 JSON 就好了。

对 Node.js 开发者来说，接入方式极其简单，下面直接上代码。

---

## 用 ScraperAPI 的 Google SERP API 抓搜索结果

ScraperAPI 提供了专门的 Google 搜索结构化数据端点，支持返回 JSON 或 CSV，包含有机搜索结果、相关问题、知识图谱、分页信息等字段。

👉 [免费试用 ScraperAPI，首次注册获得 5,000 个 API 积分](https://www.scraperapi.com/?fp_ref=coupons)

### 基础调用（ES Module）

javascript
import fetch from 'node-fetch';

const API_KEY = 'YOUR_API_KEY';
const query = 'nodejs web scraping';
const country_code = 'us';

fetch(`https://api.scraperapi.com/structured/google/search?api_key=${API_KEY}&query=${encodeURIComponent(query)}&country_code=${country_code}`)
  .then(response => response.json())
  .then(data => {
    console.log('有机搜索结果：', data.organic_results);
    console.log('相关问题：', data.related_questions);
  })
  .catch(error => {
    console.error('请求出错：', error);
  });


就这些。没有 proxy 配置，没有 CAPTCHA 破解，没有 HTML 解析。

### 用 async/await 写得更顺手一些

javascript
import fetch from 'node-fetch';

async function searchGoogle(query, options = {}) {
  const params = new URLSearchParams({
    api_key: process.env.SCRAPERAPI_KEY,
    query,
    country_code: options.country || 'us',
    tld: options.tld || 'com',
    ...options.extra
  });

  const res = await fetch(`https://api.scraperapi.com/structured/google/search?${params}`);
  
  if (!res.ok) {
    throw new Error(`API 返回错误状态码: ${res.status}`);
  }
  
  return res.json();
}

// 使用示例
const result = await searchGoogle('best nodejs frameworks', { country: 'us' });

result.organic_results.forEach(item => {
  console.log(`[${item.position}] ${item.title}`);
  console.log(`    链接: ${item.link}`);
  console.log(`    摘要: ${item.snippet}\n`);
});


### 支持的请求参数

| 参数 | 是否必填 | 说明 |
|------|---------|------|
| `api_key` | ✅ 必填 | 你的 ScraperAPI 密钥 |
| `query` | ✅ 必填 | 搜索关键词，如 `nodejs tutorial` |
| `country_code` | 可选 | 两位国家代码，如 `us`、`uk`、`de` |
| `tld` | 可选 | Google 域名后缀，如 `com`、`co.uk`、`de` |
| `hl` | 可选 | 界面语言，如 `en`、`zh-CN` |
| `gl` | 可选 | 地理位置权重，如 `us`、`cn` |
| `start` | 可选 | 结果起始偏移，`start=10` 表示从第 11 条开始（翻页用） |
| `output_format` | 可选 | 返回格式，`json`（默认）或 `csv` |

---

## 返回数据结构长什么样？

一次成功的调用，返回的 JSON 大致包含以下字段：

json
{
  "search_information": {
    "query_displayed": "nodejs web scraping"
  },
  "organic_results": [
    {
      "position": 1,
      "title": "Web Scraping with Node.js - Complete Guide",
      "snippet": "Learn how to scrape websites using...",
      "link": "https://example.com/nodejs-scraping",
      "displayed_link": "https://example.com"
    }
  ],
  "related_questions": [
    { "question": "Is web scraping legal with Node.js?", "position": 2 },
    { "question": "What is the best scraping library for Node.js?", "position": 3 }
  ],
  "knowledge_graph": { ... },
  "videos": [ ... ],
  "pagination": {
    "current_page": 1,
    "next_page_url": "..."
  }
}


有机结果里每条包含位置、标题、摘要、链接、显示链接，这些字段在 SEO 监控、竞品分析、关键词研究中都直接可用。

---

## 实战场景：批量抓取多个关键词的 SERP 排名

比如你需要监控 50 个关键词的排名变化，可以这样写：

javascript
import fetch from 'node-fetch';

const API_KEY = process.env.SCRAPERAPI_KEY;
const keywords = [
  'nodejs web scraping',
  'javascript automation tutorial',
  'best scraping api nodejs',
  // ... 更多关键词
];

async function getSerpRanking(keyword) {
  const url = `https://api.scraperapi.com/structured/google/search?api_key=${API_KEY}&query=${encodeURIComponent(keyword)}&country_code=us`;
  const res = await fetch(url);
  const data = await res.json();
  
  return {
    keyword,
    results: data.organic_results?.slice(0, 10) ?? []
  };
}

// 限速：每次处理 3 个，避免超出并发限制
async function batchSearch(keywords, concurrency = 3) {
  const results = [];
  
  for (let i = 0; i < keywords.length; i += concurrency) {
    const batch = keywords.slice(i, i + concurrency);
    const batchResults = await Promise.all(batch.map(getSerpRanking));
    results.push(...batchResults);
    
    // 礼貌性延迟
    if (i + concurrency < keywords.length) {
      await new Promise(r => setTimeout(r, 1000));
    }
  }
  
  return results;
}

const allResults = await batchSearch(keywords);
console.log(JSON.stringify(allResults, null, 2));


这段代码可以直接跑，不需要任何 proxy 或 CAPTCHA 相关的配置。

---

## 翻页抓取：获取 Google 第 2、3 页结果

有时候你想看更深的排名数据，可以利用 `start` 参数翻页：

javascript
async function getAllPages(query, pages = 3) {
  const allResults = [];
  
  for (let page = 0; page < pages; page++) {
    const start = page * 10;
    const url = `https://api.scraperapi.com/structured/google/search?api_key=${API_KEY}&query=${encodeURIComponent(query)}&start=${start}`;
    
    const res = await fetch(url);
    const data = await res.json();
    
    if (data.organic_results) {
      allResults.push(...data.organic_results);
    }
    
    // 翻页间加延迟
    await new Promise(r => setTimeout(r, 500));
  }
  
  return allResults;
}

const deepResults = await getAllPages('nodejs scraping tutorial', 3);
console.log(`共获取 ${deepResults.length} 条结果`);


---

## 为什么选 ScraperAPI 做 Google SERP 抓取？

市面上做 SERP API 的服务不少，ScraperAPI 在开发者圈里口碑比较稳。几个原因：

**文档友好**：官方文档有 cURL、Python、Node.js、PHP、Ruby、Java 六种语言的代码示例，粘贴就能跑，不用自己摸索参数格式。

**结构化输出**：不是给你原始 HTML 让你自己解析，而是直接返回结构化 JSON，字段含义清晰，直接用。

**地理定位覆盖广**：支持 50+ 个国家的 proxy 节点，可以模拟从不同地区发起 Google 搜索，拿到本地化的 SERP 数据。

**Google 特定处理**：针对 Google 有专门优化，处理了 CAPTCHA、JavaScript 渲染、IP 封锁等问题，成功率有保障。

**免费试用**：注册即有 5,000 个 API 积分，可以先跑通你的场景再决定是否付费。

👉 [点击注册 ScraperAPI，免费获得 5,000 积分开始测试](https://www.scraperapi.com/?fp_ref=coupons)

---

## ScraperAPI 全套餐价格对比

以下是 ScraperAPI 目前在售的所有套餐，按月计费和按年计费均有：

| 套餐 | 月付价格 | 年付价格（省10%） | API 积分/月 | 并发线程 | 地理定位 | 特色功能 |
|------|---------|-----------------|------------|---------|---------|---------|
| **Hobby** | $49/月 | $44.10/月 | 100,000 | 20 | 美国+欧盟 | 基础功能全包 |
| **Startup** | $149/月 | $134.10/月 | 1,000,000 | 50 | 美国+欧盟 | 基础功能全包 |
| **Business** | $299/月 | $269.10/月 | 3,000,000 | 100 | 全球 | 无限历史分析 |
| **Scaling** | $475/月 | $427.50/月 | 5,000,000 | 200 | 全球 | 无限历史分析 + PAYG |
| **Professional** | $975/月 | $877.50/月 | 10,500,000 | 300 | 全球 | 优先支持 + PAYG |
| **Advanced** | $1,975/月 | $1,777.50/月 | 21,500,000 | 500 | 全球 | 优先路由 + PAYG |
| **Enterprise** | 定制 | 定制 | 2,200万+ | 500+ | 全球 | 专属支持团队 + Slack |

> 所有套餐均包含：JS 渲染、Premium 代理、JSON 自动解析、代理轮换、自定义 Header、CAPTCHA 处理、自定义 Session、自动重试、无限带宽、99.9% 正常运行时间保障。

- 👉 [查看 Hobby 套餐（$49/月）](https://www.scraperapi.com/pricing/?fp_ref=coupons#hobby)
- 👉 [查看 Startup 套餐（$149/月）](https://www.scraperapi.com/pricing/?fp_ref=coupons#startup)
- 👉 [查看 Business 套餐（$299/月）](https://www.scraperapi.com/pricing/?fp_ref=coupons#business)
- 👉 [查看 Scaling 套餐（$475/月，最受欢迎）](https://www.scraperapi.com/pricing/?fp_ref=coupons#scaling)
- 👉 [查看 Professional 套餐（$975/月）](https://www.scraperapi.com/pricing/?fp_ref=coupons#professional)
- 👉 [查看 Advanced 套餐（$1,975/月）](https://www.scraperapi.com/pricing/?fp_ref=coupons#advanced)
- 👉 [企业定制方案咨询](https://www.scraperapi.com/contact-sales/?fp_ref=coupons)

**关于积分消耗**：普通页面抓取消耗 1 积分，Google/Bing 搜索结果页面消耗 25 积分（因为 Google 是最难抓的），Amazon 产品页消耗 5 积分。规划用量时要考虑这个换算。

**关于 PAYG（按用量付费）**：Scaling 及以上套餐支持超出额度后继续使用，按固定单价计费，不会因为超额被强制断服，适合流量波动比较大的业务。

---

## 怎么选套餐？

**个人项目或测试**：从免费的 5,000 积分试用开始，够用了再看 Hobby 套餐。100,000 积分按 Google SERP 25 积分/次算，大约能跑 4,000 次搜索查询，对小规模 SEO 监控够用。

**中小型 SaaS 或 SEO 工具**：Startup 套餐的 100 万积分大约支持 4 万次 Google 查询/月，或者混合抓取普通页面和 SERP。价格在同类产品里偏低。

**有稳定大量 SERP 需求**：Business 或 Scaling 套餐，有全球地理定位，还有无限历史分析记录，适合做多市场 SEO 数据监控的团队。

**数据管道或企业级**：Advanced/Enterprise，500 个并发线程，配合 DataPipeline 功能可以搭建完全自动化的数据收集管线，不用写调度代码。

---

## 常见问题

**Q：抓 Google SERP 合法吗？**

抓取的是 Google 公开展示的搜索结果页面，属于公开信息。ScraperAPI 的基础设施合规 CCPA 和 GDPR，用于合法的研究、SEO 分析、价格监控等场景是没问题的。具体用途还是要结合自己的法律顾问判断。

**Q：积分用完了怎么办？**

Hobby/Startup/Business 套餐用完积分后，可以升级到更高套餐；Scaling 及以上套餐用完后可以继续使用 PAYG 模式，不会直接断掉服务。

**Q：可以退款吗？**

可以。ScraperAPI 提供 7 天无理由退款，不满意直接联系客服处理，不废话。

**Q：有没有更便宜的替代品？**

有，比如 SerpApi、Scrapingdog 等。但各家在响应速度、数据结构、支持的字段、并发上限上有差异。ScraperAPI 的优势是文档清晰、Node.js 支持成熟，且定价在同类里相对实惠，尤其 Startup 套餐的性价比。

---

## 小结

如果你在 Node.js 里需要抓 Google SERP 数据，用 API 是最省心的方式——不用维护代理池，不用破 CAPTCHA，不用跟 HTML 解析死磕。

ScraperAPI 的 Google SERP 端点接入很简单，一个 `fetch` 调用就能拿到结构化 JSON，支持地理定位、多语言、翻页，适合做 SEO 监控、关键词研究、竞品分析、内容选题等场景。

免费试用有 5,000 积分，先跑通你的用例再决定要不要付费，不用承担什么风险。

👉 [免费注册 ScraperAPI，立即开始抓取 Google SERP 数据](https://www.scraperapi.com/?fp_ref=coupons)
