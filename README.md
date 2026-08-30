# 🔍 Web Audit Inquisition v2.0
## Claude Skill for Comprehensive Web Auditing

A comprehensive full-stack web auditing skill for Claude that evaluates websites across 7 key dimensions: Performance, Design, Code Quality, SEO, Competitive Analysis, PWA, and GDPR Compliance.

## ✨ What's Included

**7 Audit Areas:**
- 🚀 **Performance** — Lighthouse, Core Web Vitals, Bundle Size, TTFB
- 🎨 **Design** — UI/UX, Accessibility (WCAG), Responsive Design
- 💻 **Code Quality** — Security, Standards, Best Practices
- 📊 **SEO** — On-Page, Technical, Content, Core Web Vitals
- 📈 **Competitive Analysis** — Benchmark vs competitors, Market Position
- 📱 **PWA** — Installation, Offline, Service Worker, Advanced Features
- 🔐 **Compliance** — GDPR, Analytics Safety, Data Protection

## 📦 Installation & Setup

### Prerequisites
- Claude account (at claude.ai or Claude Code)
- Access to websites to audit (URLs)
- For competitive analysis: competitor website URLs
- For code audits: GitHub repository access (optional)

### Method 1: Direct Use (Recommended)

1. **Clone the repository:**
   ```bash
   git clone https://github.com/voffkaptz/web-audit-inquisition.git
   cd web-audit-inquisition
   ```

2. **Reference the documentation:**
   - Start with [INQUISITION-README-v2.md](INQUISITION-README-v2.md) for full guide
   - Use [inquisition-SKILL.md](inquisition-SKILL.md) for core functionality

3. **Start an audit:**
   - Open Claude Code or Claude.ai
   - Share the URL of your website or project
   - Ask for an audit using examples from the documentation

### Method 2: As a Claude Skill

1. Import the skill files into Claude Code
2. Reference the skill in your Claude sessions
3. Use the inquisition framework for automated audits

### Method 3: Standalone Documentation

Use this repository as a reference for auditing frameworks and methodology without code integration.

## 🚀 Quick Start

### How to Use in Claude

Simply ask Claude to run an audit using one of these prompts:

### Option 1: Fast Audit (5 minutes)
```
"Инквизиция: https://example.com"
```
Get an overall score and key metrics from Claude.

### Option 2: Full Audit (20 minutes)
```
"Полная инквизиция:
- URL: https://example.com
- Code: github.com/myteam/project
- Stack: React 18 + Node.js + PostgreSQL
"
```
Claude provides detailed scoring for all 7 areas + Top 10 recommendations.

### Option 3: Advanced with Custom Weights (30 minutes)
```
"Инквизиция перед лаунчем:
- URL + код
- Weight profile: e-commerce
- Competitors: [3 names]
"
```
Claude applies your custom weights and competitive analysis.

## 📚 Documentation

- **[INQUISITION-README-v2.md](INQUISITION-README-v2.md)** — Full feature guide and examples
- **[inquisition-SKILL.md](inquisition-SKILL.md)** — Core skill documentation
- **[inquisition-agents-performance-audit.md](inquisition-agents-performance-audit.md)** — Performance deep dive
- **[inquisition-agents-competitive-analysis.md](inquisition-agents-competitive-analysis.md)** — Competitive comparison
- **[inquisition-agents-pwa-checklist.md](inquisition-agents-pwa-checklist.md)** — PWA readiness
- **[inquisition-agents-analytics-gdpr.md](inquisition-agents-analytics-gdpr.md)** — GDPR compliance

## 🎯 Key Features

✅ **Customizable Scoring** — 5 preset profiles (E-commerce, SaaS, Media, Enterprise, Startup) + custom weights  
✅ **Detailed Reports** — Top 10 prioritized recommendations with effort estimates  
✅ **Competitive Benchmarking** — Compare your site against competitors  
✅ **Production-Ready** — Audit results guide launch decisions  
✅ **Compliance-First** — Deep GDPR and privacy compliance checks  

## 📊 Report Example

Each audit generates:
- Overall score (0-100)
- Breakdown by area (each scored 0-100)
- Critical/High/Medium/Low issues
- Time-to-fix estimates
- Competitive analysis (if applicable)
- PWA and GDPR compliance status

## 🎛️ Customization

**Use Preset Profiles:**
```
"Inquisition with e-commerce weights: [URL]"
```

**Define Custom Weights:**
```
"Inquisition: [URL]
Weights: Performance 35%, GDPR 30%, Code 20%, Design 10%, Security 5%"
```

## 📖 Version Info

- **Version:** 2.0 (Extended)
- **Status:** Ready for production
- **Release Date:** 2026-08-30
- **What's New:** Added Performance, Competitive Analysis, PWA, and GDPR compliance areas

## 🔗 Use Cases

- Pre-launch audits for e-commerce platforms
- Performance optimization deep dives
- Competitive positioning analysis
- GDPR compliance verification
- PWA readiness assessment
- Continuous quality monitoring

---

**Ready to audit your website?** See [INQUISITION-README-v2.md](INQUISITION-README-v2.md) for detailed usage examples.
