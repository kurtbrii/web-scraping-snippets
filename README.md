# Web Scraping & Ingestion Projects

A PDF compilation of web scraping code snippets showcasing various data extraction and automation techniques.

## Projects

### 🔐 Palos – CAPTCHA Detection and Bypass System

**Tech Stack:** FastAPI, Redis, Playwright, CapMonster, Camoufox, PyMongo, SAGA Pattern, Pub-Sub Architecture

Developed a modular API system to detect and bypass CAPTCHA types (e.g., reCAPTCHA v2/v3, DataDome) via a Python SDK.

- Designed a microservices-based backend using FastAPI, pub-sub messaging (Redis), and SAGA pattern for retry/failure handling
- Integrated third-party bypass tools (CapMonster, Camoufox) for scalable automation in data pipelines

### 📱 Social Media Scrapers (Facebook & Twitter)

**Tech Stack:** Playwright, DrissionPage, Redis, PyMongo, Apache Airflow

Built specialized scrapers to extract public engagement and comment data from Facebook and Twitter.

- **Facebook Scraper** – Data extraction from Facebook pages and profiles
- **X (Twitter) Scraper** – Automated scraping of X/Twitter content
- Deployed in a distributed pipeline using Redis-based publisher-subscriber model and Apache Airflow for scheduling and orchestration

### 📰 Online Newspaper Scraper

**Tech Stack:** Redis, DrissionPage, Camoufox, Playwright

Web scraping solution for extracting articles and content from online news publications.

- Supports multiple search engines: Google, DuckDuckGo, Brave, and Yahoo
- Utilizes various scraping frameworks for robust data extraction

---

> **Note:** Code snippets only due to NDA restrictions from previous company.
