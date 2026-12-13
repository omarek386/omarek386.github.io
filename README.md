<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:21384A,50:396685,100:79ADAD&height=210&section=header&text=omarek386.github.io&fontSize=42&fontColor=FFFFFF&fontAlignY=38&desc=GitHub%20Pages%20Root%20%E2%80%A2%20omarkhalifa.me&descSize=18&descAlignY=60&descColor=D8EAEA" alt="omarek386.github.io — GitHub Pages Root for omarkhalifa.me" width="100%" />

<p>
  <a href="https://omarkhalifa.me">
    <img src="https://img.shields.io/badge/Live%20Domain-omarkhalifa.me-396685?style=for-the-badge&logo=githubpages&logoColor=79ADAD&labelColor=21384A" alt="Live Domain: omarkhalifa.me" />
  </a>
  <a href="https://github.com/omarek386/omarek386.github.io/actions">
    <img src="https://img.shields.io/github/deployments/omarek386/omarek386.github.io/github-pages?style=for-the-badge&label=GitHub%20Pages&logo=githubactions&logoColor=79ADAD&labelColor=21384A&color=396685" alt="GitHub Pages Deployment Status" />
  </a>
  <img src="https://img.shields.io/badge/Source-main%20%2F%20root-396685?style=for-the-badge&logo=git&logoColor=79ADAD&labelColor=21384A" alt="Source: main branch root" />
  <img src="https://img.shields.io/badge/Build-Pages%20Legacy-396685?style=for-the-badge&logo=github&logoColor=79ADAD&labelColor=21384A" alt="Build: GitHub Pages Legacy" />
</p>

<p>
  <a href="#overview">Overview</a> &nbsp;·&nbsp;
  <a href="#live-site">Live Site</a> &nbsp;·&nbsp;
  <a href="#features--pages">Features &amp; Pages</a> &nbsp;·&nbsp;
  <a href="#tech-stack">Tech Stack</a> &nbsp;·&nbsp;
  <a href="#project-structure">Project Structure</a> &nbsp;·&nbsp;
  <a href="#local-development--setup">Local Development</a> &nbsp;·&nbsp;
  <a href="#deployment">Deployment</a>
</p>

</div>

---

## Overview

**`omarek386/omarek386.github.io`** is the GitHub Pages user-site root repository for **Omar Khalifa**, bound to the custom apex domain **`omarkhalifa.me`**.

This repository serves as the domain-root configuration layer for `omarkhalifa.me`:

- Binds the GitHub Pages user site to the custom domain **`omarkhalifa.me`** via [`CNAME`](./CNAME).
- Publishes domain-wide search engine crawler rules and the portfolio sitemap reference at the domain root via [`robots.txt`](./robots.txt).

> [!NOTE]
> **Repository Scope:** This repository currently holds root domain and SEO configuration files (`CNAME`, `robots.txt`, and `README.md`). No standalone HTML, CSS, JavaScript, or frontend framework source files are stored here; the portfolio sitemap referenced in [`robots.txt`](./robots.txt) is served under the `/portfolio/` path on `omarkhalifa.me`.

---

## Live Site

The following endpoints are documented directly in this repository's configuration files ([`CNAME`](./CNAME) and [`robots.txt`](./robots.txt)) and GitHub Pages settings:

| Resource | URL | Documented In |
| :--- | :--- | :--- |
| **Custom Domain Root** | [`https://omarkhalifa.me`](https://omarkhalifa.me) | [`CNAME`](./CNAME) & GitHub Pages config |
| **Root Crawler Policy** | [`https://omarkhalifa.me/robots.txt`](https://omarkhalifa.me/robots.txt) | [`robots.txt`](./robots.txt) |
| **Portfolio XML Sitemap** | [`https://omarkhalifa.me/portfolio/sitemap.xml`](https://omarkhalifa.me/portfolio/sitemap.xml) | [`robots.txt`](./robots.txt) |

---

## Features & Pages

### Implemented Root Configuration

| Capability | File | Behavior Implemented |
| :--- | :--- | :--- |
| **Custom Apex Domain** | [`CNAME`](./CNAME) | Maps GitHub Pages hosting for `omarek386.github.io` to `omarkhalifa.me`. |
| **Universal Crawler Rule** | [`robots.txt`](./robots.txt) | Applies directives to all user agents (`User-agent: *`). |
| **Utility Path Exclusion** | [`robots.txt`](./robots.txt) | Disallows `/cdn-cgi/` to prevent indexing of CDN/proxy utility endpoints. |
| **Form Path Exclusion** | [`robots.txt`](./robots.txt) | Disallows `/portfolio/forms/` to keep form paths out of search indexes. |
| **Sitemap Discovery** | [`robots.txt`](./robots.txt) | Declares `Sitemap: https://omarkhalifa.me/portfolio/sitemap.xml` for crawlers. |

Current [`robots.txt`](./robots.txt) directives:

```txt
User-agent: *
Disallow: /cdn-cgi/
Disallow: /portfolio/forms/

Sitemap: https://omarkhalifa.me/portfolio/sitemap.xml
```

### Pages Status

- **No custom web pages** (`index.html`, `404.html`, stylesheets, scripts, or templates) are implemented in this repository.
- GitHub Pages custom 404 is disabled (`custom_404: false`), and GitHub Pages operates in `legacy` mode from `/` on `main`, serving static root files (`robots.txt`) directly alongside the default repository index behavior.

---

## Tech Stack

<p>
  <img src="https://img.shields.io/badge/GitHub%20Pages-Hosting-396685?style=flat-square&logo=githubpages&logoColor=79ADAD&labelColor=21384A" alt="GitHub Pages Hosting" />
  <img src="https://img.shields.io/badge/CNAME-omarkhalifa.me-396685?style=flat-square&logo=github&logoColor=79ADAD&labelColor=21384A" alt="CNAME: omarkhalifa.me" />
  <img src="https://img.shields.io/badge/robots.txt-Crawler%20Directives-396685?style=flat-square&logo=googlesearchconsole&logoColor=79ADAD&labelColor=21384A" alt="robots.txt Crawler Directives" />
  <img src="https://img.shields.io/badge/Markdown-Documentation-396685?style=flat-square&logo=markdown&logoColor=79ADAD&labelColor=21384A" alt="Markdown Documentation" />
</p>

| Layer | Technology / Configuration | Details |
| :--- | :--- | :--- |
| **Hosting** | GitHub Pages | Static user-site root hosted from `main` (`/`) |
| **Deployment Pipeline** | `pages-build-deployment` | GitHub-managed `legacy` build & deploy workflow |
| **Domain Binding** | `CNAME` | Plain-text apex domain mapping (`omarkhalifa.me`) |
| **SEO / Crawlers** | Robots Exclusion Protocol | Root `robots.txt` disallow rules and sitemap declaration |
| **Documentation** | GitHub Flavored Markdown | `README.md` |
| **Build Tools & Dependencies** | None | Zero packages, bundlers, or SSG configs (`package.json` / `_config.yml` not used) |

---

## Project Structure

```text
omarek386.github.io/
├── CNAME          # Custom domain record (omarkhalifa.me)
├── robots.txt     # Domain-root crawler exclusions and portfolio sitemap URL
└── README.md      # Repository documentation
```

| File | Role | Notes |
| :--- | :--- | :--- |
| [`CNAME`](./CNAME) | Custom domain binding | Single-line domain name: `omarkhalifa.me` |
| [`robots.txt`](./robots.txt) | Root crawler directives | Disallows `/cdn-cgi/` and `/portfolio/forms/`; references `https://omarkhalifa.me/portfolio/sitemap.xml` |
| [`README.md`](./README.md) | Documentation | Overview, configuration reference, local workflow, and deployment details |

---

## Local Development & Setup

Because this repository contains static configuration and documentation files with **no runtime dependencies or build step**, local setup requires only Git.

### Prerequisites

- **Git** for cloning and branching
- **Python 3** *(optional)* to preview static root files over local HTTP

### Workflow

1. **Clone the repository**

   ```bash
   git clone https://github.com/omarek386/omarek386.github.io.git
   cd omarek386.github.io
   ```

2. **Create a branch for your changes**

   ```bash
   git checkout -b chore/update-root-config
   ```

3. **Edit root files carefully**
   - **`CNAME`**: Keep a single line containing only `omarkhalifa.me` (no `http://` / `https://` scheme or trailing slash).
   - **`robots.txt`**: Follow Robots Exclusion Protocol syntax (`User-agent`, `Disallow`, `Sitemap`).

4. **Verify files locally**

   Inspect the exact file contents before committing:

   ```bash
   cat CNAME
   cat robots.txt
   ```

   Optionally serve the repository root locally to verify static file serving:

   ```bash
   python3 -m http.server 8000
   # Verify at http://localhost:8000/robots.txt
   ```

---

## Deployment

Deployment is handled automatically by **GitHub Pages** as configured on this repository:

| Setting | Configured Value |
| :--- | :--- |
| **Platform** | GitHub Pages |
| **Source Branch** | `main` |
| **Source Directory** | `/` (repository root) |
| **Build Type** | `legacy` |
| **Workflow** | GitHub-managed `pages-build-deployment` (no custom `.github/workflows/` files) |
| **Custom Domain** | `omarkhalifa.me` (from [`CNAME`](./CNAME)) |

### Deployment Flow

```mermaid
flowchart LR
    A["Push / Merge to main"] --> B["GitHub Pages (pages-build-deployment)"]
    B --> C["Publish Root Files (CNAME, robots.txt)"]
    C --> D["Served at omarkhalifa.me"]

    style A fill:#21384A,stroke:#79ADAD,stroke-width:1.5px,color:#FFFFFF
    style B fill:#396685,stroke:#79ADAD,stroke-width:1.5px,color:#FFFFFF
    style C fill:#21384A,stroke:#79ADAD,stroke-width:1.5px,color:#FFFFFF
    style D fill:#396685,stroke:#79ADAD,stroke-width:2px,color:#FFFFFF
```

### Deployment Notes

- Every push or merged pull request to **`main`** automatically triggers the managed **`pages-build-deployment`** workflow.
- Preserving [`CNAME`](./CNAME) on `main` is required to maintain the `omarkhalifa.me` custom domain binding on GitHub Pages.

---

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:21384A,50:396685,100:79ADAD&height=100&section=footer" alt="Footer wave" width="100%" />
</div>