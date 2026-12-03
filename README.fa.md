<div dir="rtl" align="right">

# موتور هوشمندی وب مولوی (MWIE)

<div align="center" dir="ltr">

**One Engine. Complete Web Intelligence.**  
**یک موتور. هوشمندی کامل وب.**

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.10%20%7C%203.11%20%7C%203.12%20%7C%203.13%20%7C%203.14-blue)](pyproject.toml)
[![Tests](https://img.shields.io/badge/Tests-23%20Passed-brightgreen)](tests/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.110%2B-009688.svg)](https://fastapi.tiangolo.com)
[![MCP](https://img.shields.io/badge/MCP-Native%20Server-purple.svg)](https://modelcontextprotocol.io)
[![Author](https://img.shields.io/badge/Author-Taqi%20Molavi-orange.svg)](https://molavi.pro)

**[English](README.md) | [فارسی](README.fa.md) | [Türkçe](README.tr.md) | [Azərbaycan](README.az.md) | [العربية](README.ar.md)**

<br/>

> 🚀 **ابزار آنلاین، زنده و ۱۰۰٪ رایگان (بدون نیاز به مدل):**  
> این ابزار را می‌توانید مستقیماً در مرورگر خود در هر ۵ زبان آزمایش کنید:  
> [🇮🇷 فارسی](https://molavi.pro/fa/tools/web-intelligence) • [🇬🇧 English](https://molavi.pro/en/tools/web-intelligence) • [🇹🇷 Türkçe](https://molavi.pro/tr/tools/web-intelligence) • [🇦🇿 Azərbaycanca](https://molavi.pro/az/tools/web-intelligence) • [🇸🇦 العربية](https://molavi.pro/ar/tools/web-intelligence)

<br/>

[![ویدیوی معماری و راهنمای موتور هوشمندی وب مولوی](docs/assets/poster.jpg)](https://molavi.pro/videos/web-intelligence/explainer.mp4)

*🎬 پویانمایی و معرفی بصری موتور — [تماشای ویدیو با کیفیت بالا](https://molavi.pro/videos/web-intelligence/explainer.mp4) یا در ریپازیتوری: [`docs/assets/mwie-explainer.mp4`](docs/assets/mwie-explainer.mp4)*

</div>

---

## ۱. معرفی پروژه

**موتور هوشمندی وب مولوی (Molavi Web Intelligence Engine - MWIE)** یک پلتفرم متن‌باز، خودمیزبان (Self-Hosted) و ماژولار است که به‌طور اختصاصی برای **سئوی تکنیکال (Technical SEO)**، **بهینه‌سازی برای موتورهای هوش مصنوعی (GEO - Generative Engine Optimization)**، **نمایه‌سازی جستجوی مبتنی بر هوش مصنوعی** و **عامل‌های هوشمند خودکار (AI Agents)** طراحی و پیاده‌سازی شده است.

دنیای جستجو از تطبیق کلمات کلیدی سنتی به‌سمت موتورهای پاسخ‌محور مبتنی بر مدل‌های بزرگ زبانی (مانند Perplexity، ChatGPT Search و Google Gemini Grounding) حرکت کرده است. ابزارهای استخراج سنتی تنها به دریافت کدهای خام HTML می‌پردازند و از درک ساختار موجودیت‌ها (Entities)، استنادات (Citations) و سلامت سئوی تکنیکال عاجزند.

سامانه MWIE با ترکیب خزش پرسرعت HTTP، رندرینگ جاوااسکریپت بدون سر (Headless Playwright)، پالایش ساختاریافته DOM، ارزیابی سئوی تکنیکال و سنجش آمادگی هوش مصنوعی، بستری جامع را از طریق **REST API** و پروتکل استاندارد **MCP (Model Context Protocol)** فراهم می‌سازد.

---

## ۲. ویژگی‌های کلیدی

- **موتور استخراج چندآداپتوره یکپارچه:**
  - *آداپتور پرسرعت Native HTTP:* استخراج با تاخیر زیر ۲۰ میلی‌ثانیه بدون مصرف حافظه مرورگر.
  - *آداپتور مرورگر Playwright:* رندرینگ کامل برنامه‌های تک‌صفحه‌ای جاوااسکریپت (SPAs).
  - *آداپتور مستقل Firecrawl:* اتصال decoupled به خوشه‌های خارجی یا محلی بدون وابستگی کپی‌لفت.
- **مسیریاب هوشمند و یادگیرنده (Intelligent Router):**
  - انتخاب خودکار بهترین آداپتور بر اساس پیچیدگی صفحه، نیاز به JS و تاریخچه پایداری.
  - سازوکار بازگشت خودکار (Fallback) در صورت بروز خطا.
- **تولید محتوای پالایش‌شده و Markdown استاندارد:**
  - حذف هوشمند کدهای مزاحم (هدر، فوتر، منوهای ناوبری و بنرهای کوکی).
  - تبدیل DOM تمیز به ساختار Markdown سلسله‌مراتبی بهینه‌شده برای LLM و RAG.
- **پشتیبانی بومی از سرور MCP (Model Context Protocol):**
  - ارائه ۱۲ ابزار بومی برای عامل‌های هوشمند (مانند هرمس، همزاد، Claude Desktop و Cursor).
- **بهینگی هزینه و استقلال کامل:**
  - ۱۰۰٪ متن‌باز و بدون نیاز به کلیدهای API تجاری یا پرداخت دلاری.

---

## ۳. قابلیت‌های سئوی بومی (Technical SEO)

- **ایندکس‌پذیری و کنترل خزش:** بررسی تگ‌های متای ربات‌ها (`noindex`, `nofollow`)، هدرهای `X-Robots-Tag` و کدهای وضعیت HTTP.
- **ممیزی متادیتا:** تحلیل طول و تناسب عناوین صفحه (`<title>`) و توضیحات متا (`meta description`).
- **اعتبارسنجی تگ Canonical:** تطابق آدرس کانونیکال با آدرس واقعی درخواست.
- **سلسله‌مراتب تیترها:** تحلیل ساختاری تگ‌های H1 تا H6 و الزام به وجود تنها یک H1 اصلی.
- **دسترس‌پذیری تصاویر:** شمارش تصاویر، بررسی متن جایگزین (Alt) و گزارش تصاویر فاقد Alt.
- **گراف پیوندها:** تفکیک و شمارش لینک‌های داخلی (Internal) و خارجی (External).
- **داده‌های ساختاریافته:** استخراج کامل داده‌های Schema.org از اسکریپت‌های JSON-LD.
- **کارت‌های اجتماعی:** اعتبارسنجی تگ‌های Open Graph و Twitter Cards.
- **سیگنال‌های چندزبانه:** پارس تگ‌های `hreflang` و کدهای زبان.
- **نسبت متن به کد HTML:** محاسبه نسبت محتوای تمیز به کل حجم کد به عنوان شاخص کیفیت.
- **کارنامه وزنی سئو:** تولید امتیاز شفاف بین ۰ تا ۱۰۰ همراه با توصیه‌های عملی رفع نقص.

---

## ۴. قابلیت‌های سئوی هوش مصنوعی (GEO Native)

- **شناسایی موجودیت‌های برند (Entity Recognition):** استخراج برند، سازمان، اشخاص و محصولات از متون و کدهای JSON-LD.
- **هوشمندی استناد و منابع (Citation Intelligence):** شناسایی ارجاعات بیرونی، تگ‌های نقل‌قول (`blockquote`) و انتساب نویسنده.
- **استخراج بلوک‌های دانش پرسش و پاسخ (Q&A Blocks):** کشف خودکار ساختارهای FAQPage و پرسش‌های متنی.
- **قطعه‌بندی معنایی (Semantic Chunking):** خرد کردن هوشمند متون بر اساس توکن‌ها و طول نویسه‌ها برای پایگاه‌های برداری RAG.
- **امتیاز آمادگی هوش مصنوعی (AI-Readiness Score):** سنجش میزان استنادپذیری و شفافیت ساختار متن برای موتورهای مولد (Perplexity، ChatGPT و غیره).

---

## ۵. معماری سامانه

```text
┌────────────────────────────────────────────────────────────────────────┐
│                        عامل‌های هوش مصنوعی و کلاینت‌ها                  │
│           (Hermes, Hamzad, Claude Desktop, Cursor, REST Clients)       │
└──────────────────┬─────────────────────────────────┬───────────────────┘
                   │ MCP (Stdio/SSE)                 │ REST API (HTTP)
┌──────────────────▼─────────────────────────────────▼───────────────────┐
│               هسته موتور هوشمندی وب مولوی (MWIE Core)                  │
├────────────────────────────────────────────────────────────────────────┤
│ ┌──────────────────────────┐    ┌────────────────────────────────────┐ │
│ │  مسیریاب هوشمند آداپتورها │    │  صف درخواست‌ها و مدیریت ربات‌ها    │ │
│ └────────────┬─────────────┘    └────────────────────────────────────┘ │
│              │                                                         │
│ ┌────────────▼───────────────────────────────────────────────────────┐ │
│ │                      آداپتورهای یکپارچه استخراج                    │ │
│ │  • Native HTTP Adapter    • Playwright Adapter   • Firecrawl API   │ │
│ └────────────┬───────────────────────────────────────────────────────┘ │
│              │ کدهای خام HTML                                          │
│ ┌────────────▼───────────────────────────────────────────────────────┐ │
│ │               خط لوله پالایش و تمیزکاری محتوا                        │ │
│ │  • حذف نویزها         • پارسر HTML       • تبدیل به Markdown       │ │
│ └────────────┬───────────────────────────────────────────────────────┘ │
│              │ متن و DOM تمیز شده                                      │
│ ┌────────────▼────────────────────────┬──────────────────────────────┐ │
│ │         تحلیل‌گر سئوی تکنیکال         │       تحلیل‌گر موجودیت و GEO  │ │
│ │  • کانونیکال و فراداده‌ها            │  • استخراج موجودیت‌های برند  │ │
│ │  • سلسله‌مراتب تیترها و تصاویر       │  • نقشه‌برداری منابع و مؤلف  │ │
│ │  • استخراج اسکیما JSON-LD            │  • بلوک‌های پرسش و پاسخ      │ │
│ │  • امتیازدهی وزنی ۰ تا ۱۰۰           │  • امتیاز آمادگی AI          │ │
│ └─────────────────────────────────────┴──────────────────────────────┘ │
│                                                                        │
│ ┌────────────────────────────────────────────────────────────────────┐ │
│ │   حافظه موقت TTL (Memory/Redis)  •  فایروال امنیتی ضد SSRF          │ │
│ └────────────────────────────────────────────────────────────────────┘ │
└────────────────────────────────────────────────────────────────────────┘
```

---

## ۶. نصب و راه‌اندازی سریع

### پیش‌نیازها
- پایتون نسخه 3.10 یا بالاتر
- لینوکس، مک یا ویندوز

### نصب پروژه
```bash
git clone https://github.com/tmolavi/molavi-web-intelligence.git
cd molavi-web-intelligence
python3 -m pip install -e .
```

برای توسعه و اجرای تست‌ها:
```bash
python3 -m pip install -e ".[dev]"
```

### نمونه کد پایتون
```python
import asyncio
from mwie.crawler.engine import crawl_engine
from mwie.core.models import ExtractionOptions


async def main():
    options = ExtractionOptions(render_js=False, extract_seo=True, extract_geo=True)
    result = await crawl_engine.extract_single("https://molavi.pro", options)

    print(f"عنوان صفحه: {result.seo.meta_title}")
    print(f"امتیاز سئو: {result.seo.seo_score}/100")
    print(f"امتیاز آمادگی هوش مصنوعی: {result.geo.ai_readiness_score}/100")
    print(f"موجودیت‌های شناسایی‌شده: {[e.name for e in result.geo.entities]}")


asyncio.run(main())
```

---

## ۷. استفاده از سرویس REST API

اجرای وب‌سرور:
```bash
uvicorn mwie.api.app:app --host 0.0.0.0 --port 8000
```
مستندات تعاملی Swagger در آدرس زیر در دسترس است: `http://localhost:8000/docs`

### فراخوانی نمونه: استخراج و تحلیل صفحه
```bash
curl -X POST http://localhost:8000/api/v1/extract \
  -H "Content-Type: application/json" \
  -d '{"url": "https://molavi.pro"}'
```

### فراخوانی نمونه: مقایسه صفحات رقبا
```bash
curl -X POST http://localhost:8000/api/v1/compare \
  -H "Content-Type: application/json" \
  -d '{"urls": ["https://molavi.pro", "https://example.com"]}'
```

---

## ۸. یکپارچه‌سازی با پروتکل هوش مصنوعی (MCP)

موتور MWIE دارای سرور بومی پروتکل Model Context Protocol با ۱۲ ابزار کاربردی است:

| نام ابزار | کارکرد |
| :--- | :--- |
| `crawl_url` | استخراج و ممیزی جامع سئو و GEO برای یک صفحه |
| `crawl_domain` | خزش بازگشتی و عمیق چندصفحه‌ای در دامنه |
| `extract_page_content` | استخراج پرسرعت متن پالایش‌شده و کد Markdown |
| `analyze_seo` | گزارش جامع سئوی تکنیکال و توصیه‌های رفع نقص |
| `analyze_geo` | تحلیل شاخص‌های بهینه‌سازی برای هوش مصنوعی (GEO) |
| `extract_entities` | استخراج موجودیت‌های برند، سازمان، اشخاص و کالا |
| `extract_structured_data` | استخراج اسکیماهای داده‌ای JSON-LD |
| `analyze_sitemap` | کشف و خواندن آدرس‌ها از نقشه سایت (sitemap.xml) |
| `compare_pages` | مقایسه همزمان و چندصفحه‌ای رقبا |
| `batch_process_urls` | پردازش دسته‌ای و همزمان فهرستی از صفحات |
| `get_job_status` | وضعیت سلامت موتور و حافظه کش |
| `get_extraction_metadata`| آمار تاخیر و پایداری زنده آداپتورهای استخراج |

---

## ۹. استقرار با داکر (Docker)

```bash
docker build -t molavi-web-intelligence .
docker run -p 8000:8000 molavi-web-intelligence
```

یا با استفاده از Docker Compose:
```bash
docker compose up -d
```

---

## ۱۰. امنیت و خزش مسئولانه

- **مسدودسازی SSRF:** تمام رنج‌های خصوصی IP (شامل `127.0.0.1`، `10.0.0.0/8`، `192.168.0.0/16` و شبکه‌های محلی) مسدود هستند.
- **رعایت قوانین Robots.txt:** احترام به محدودیت‌های مشخص‌شده توسط مدیران سایت‌ها.
- **فهرست مجاز و ممنوع دامنه‌ها:** قابلیت اعمال محدودیت خزش بر دامنه‌های مجاز سازمانی.

---

## ۱۱. بنچمارک‌های تجربی و تله‌متری جامعه کاربری

آزمایش‌های تجربی روی پردازنده لینوکس ARM64 با ۱۰۰ تکرار در هر بخش:
- **پارس و تمیزکاری HTML:** میانگین ۱۳.۱۰ میلی‌ثانیه (۷۶.۴ عملیات در ثانیه، ۴.۷ مگابایت رم)
- **تبدیل به Markdown:** میانگین ۲.۵۶ میلی‌ثانیه (۳۹۰.۷ عملیات در ثانیه، ۲.۶ مگابایت رم)
- **ارزیابی سئوی تکنیکال:** میانگین ۱۱.۲۵ میلی‌ثانیه (۸۸.۹ عملیات در ثانیه، ۲.۴ مگابایت رم)
- **تحلیل موجودیت‌ها و GEO:** میانگین ۸.۵۶ میلی‌ثانیه (۱۱۶.۸ عملیات در ثانیه، ۶.۴ مگابایت رم)

### تله‌متری و ارسال نتایج بنچمارک به ریپازیتوری
ابزار وب رایگان در سایت `molavi.pro` دارای قابلیت مشارکت داوطلبانه در بنچمارک است. با فعال بودن این گزینه، داده‌های سرعت (Latency) و امتیازات سئو/GEO در اندپوینت عمومی [`https://molavi.pro/data/benchmark-records.json`](https://molavi.pro/data/benchmark-records.json) ثبت می‌شوند (بدون ذخیره هیچ‌گونه محتوای حساس). شما می‌توانید در محیط محلی یا CI نتایج زنده را همگام‌سازی و اعتبارسنجی کنید:

```bash
python3 scripts/sync_benchmarks.py
```

گزارش و متدولوژی کامل در [docs/BENCHMARKS.md](docs/BENCHMARKS.md) در دسترس است.

---

## ۱۲. مجوز و کپی‌رایت

- منتشر شده تحت مجوز **Apache License 2.0**. جزئیات در فایل [LICENSE](LICENSE).
- معماری اختصاصی و مستقل توسعه‌یافته توسط **تقی مولوی (Taqi Molavi)**.
- استنادها و تقدیر از پروژه‌های مرجع در [CREDITS.md](CREDITS.md) و [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md).

---

## ۱۳. توسعه‌دهنده و اکوسیستم

**نویسنده و معمار:** تقی مولوی (Taqi Molavi)  
**وب‌سایت رسمی:** [https://molavi.pro](https://molavi.pro)  
**اتصالات اکوسیستم:** [عامل هوشمند هرمس](integrations/hermes/) | [دوقلوهای دیجیتال همزاد](integrations/hamzad/)

</div>

<!-- ECOSYSTEM_INTEGRATION_START -->
## معماری و یکپارچه‌سازی در اکوسیستم

- **Ecosystem Layer**: `Layer 4: GEO Intelligence`
- **Role**: سرویس هوش وب (FastAPI + Playwright) با محافظت SSRF، ماژول SchemaHealer و بنچمارک ناشناس‌سازی‌شده بدون نشت PII.
- **Core OS**: [`molavi-agentic-os`](https://github.com/tmolavi/molavi-agentic-os) | **Evolving Memory**: [`tm-second-brain`](https://github.com/tmolavi/tm-second-brain) | **MCP GEO Facade**: [`mcp-geo-server`](https://github.com/tmolavi/mcp-geo-server)
<!-- ECOSYSTEM_INTEGRATION_END -->
