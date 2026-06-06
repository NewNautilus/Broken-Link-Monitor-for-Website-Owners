[Broken Link Monitor For Website Owners](https://apify.com/shahabuddin38/Broken-Link-Monitor-for-Website-Owners?fpr=data)

🚀 Broken Link Monitor for Website Owners

Find broken links, redirects, and website errors instantly.
Scan any website and detect SEO issues that hurt rankings, user experience, and conversions.

🔍 What is this tool?

Broken Link Monitor for Website Owners is a powerful website crawler & SEO audit tool that scans your website and detects:

❌ Broken links (4xx / 5xx errors)
🔁 Redirects (301 / 302 / 307 / 308)
⚠️ Page errors and crawl issues
🔗 Internal and external links
📊 Website link health overview

Perfect for website owners, SEO experts, agencies, developers, and bloggers.

💡 Why use this tool?

Broken links and redirects can:

Hurt your Google rankings (SEO)
Reduce user trust and experience
Cause lost traffic and revenue
Affect site crawlability and indexing

👉 This tool helps you fix those issues fast.

⚡ Key Features
🌐 Multi-page website crawler
🔍 Internal + external link checker
⚙️ Technical SEO audit ready
🔐 Smart SSL handling (auto retry)
⚡ Fast scanning with safe defaults
📁 Export results (JSON / CSV)
🧠 Intelligent crawl stopping logic
🛠️ Works even on sites with SSL issues
🎯 Best For
Website owners fixing broken links
SEO professionals doing technical audits
Agencies managing client websites
Developers maintaining site health
Bloggers & ecommerce store owners
🧾 Input

Provide the following:

{
"startUrl": "[https://example.com/](https://example.com/)",
"maxPages": 25,
"checkExternalLinks": false,
"ignoreSslErrors": false
}
Input Options
Field	Description
startUrl	Website URL to scan
maxPages	Max pages to crawl (recommended: 10–50)
checkExternalLinks	Check external links or not
ignoreSslErrors	Ignore SSL errors if site has issues
📊 Output

Each result includes:

sourcePage → Page where link was found
linkUrl → Detected link
finalUrl → Final URL after redirects
statusCode → HTTP status
isInternal → Internal or external
result → broken / redirect / error
Summary Example
{
"startUrl": "[https://example.com/](https://example.com/)",
"crawledPages": 12,
"foundLinks": 145,
"brokenLinks": 5,
"redirects": 9,
"externalLinks": 60,
"internalLinks": 85
}
⚙️ How it works
Starts from your homepage
Crawls internal links (same domain)
Extracts all valid URLs
Checks status of each link
Reports broken links, redirects, and errors
Stops based on maxPages or crawl limits
🧠 Smart Crawling System
Only crawls internal pages
Avoids duplicate URLs
Handles relative & absolute links
Ignores invalid links (mailto, tel, javascript)
Continues even if some pages fail
Automatically retries SSL errors when needed
🚨 Important Notes
If a site has JavaScript-only navigation, some links may not be detected
Increase maxPages for deeper scans
Use ignoreSslErrors = true only if SSL issues occur
💰 Why this tool is different

Unlike basic link checkers, this tool:

✔️ Performs a real multi-page crawl
✔️ Detects technical SEO issues
✔️ Handles SSL failures automatically
✔️ Designed for real-world websites
✔️ Built for speed + accuracy
🧪 Example Use Cases
SEO audit before website launch
Fix broken links after migration
Monitor site health regularly
Improve Google indexing
Find hidden crawl errors
🔥 SEO Keywords (Optimized)

Broken link checker, website audit tool, SEO audit tool, website crawler, link checker tool, technical SEO tool, find broken links, website health checker, crawl website, SEO scanner

---

## Apify Integration

This actor is designed to run on the [Apify platform](https://apify.com/). It uses Apify's input schema and dataset features for configuration and result storage.

### How to use on Apify

1. **Deploy the actor**

- Push this repository to your Apify account or create a new actor and upload the code.
2. **Configure input**

- The actor uses the following input schema (see `input_schema.json`):

- `startUrl` (string, required): The first page to crawl (e.g., [https://example.com/](https://example.com/))
- `maxPages` (integer, default: 25): Maximum number of internal pages to crawl
- `checkExternalLinks` (boolean, default: false): Whether to check external links
- `ignoreSslErrors` (boolean, default: false): Ignore SSL certificate errors
3. **Run the actor**

- The actor will crawl the website, check links, and store results in the Apify dataset.
4. **View results**

- Results are available in the Apify run dataset as JSON or CSV. Each record contains:

- `sourcePage`, `linkUrl`, `finalUrl`, `statusCode`, `isInternal`, `result`

### Example input (Apify UI or API)

```
{
  "startUrl": "https://example.com/",
  "maxPages": 25,
  "checkExternalLinks": false,
  "ignoreSslErrors": false
}
```

### Example output (dataset record)

```
{
  "sourcePage": "https://example.com/",
  "linkUrl": "https://www.example.com/",
  "finalUrl": "https://www.example.com/",
  "statusCode": 200,
  "isInternal": false,
  "result": "ok"
}
```

---