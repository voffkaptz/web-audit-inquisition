---
name: web-audit-inquisition
description: Комплексный аудит веб-сайтов и приложений. Проводит синтезированную проверку дизайна (UI/UX, accessibility, responsive), качества кода (security, performance, best practices), SEO оптимизации и выдаёт итоговый отчёт. Используй эту инквизицию когда нужно: "аудит сайта", "review my website/code", "проверь дизайн и код", "инквизиция" (поиск проблем на странице), комплексная оценка проекта перед релизом.
compatibility: ui-ux-pro-max, web-design-guidelines, Pi Security MCP, Firecrawl MCP, web_search
---

# Web Audit Inquisition

**Инквизиция** — система комплексного аудита веб-проектов. За один запрос проверяет четыре направления: дизайн, код, SEO и безопасность, выдавая единый отчёт с приоритизированными рекомендациями.

## Когда использовать эту инквизицию

- **Перед релизом**: полный чек перед продакшеном
- **Код-ревью**: комплексная проверка веб-приложения (не только качество кода)
- **Редизайн**: валидация нового дизайна на все параметры
- **Онбординг клиента**: аудит его текущего сайта
- **Performance**: поиск узких мест в design/code/SEO/security
- **Migration**: проверка после миграции на новый стек

## Процесс Инквизиции

### 0️⃣ PERFORMANCE AUDIT (Lighthouse + Core Web Vitals)

Используй **Performance Agent** для проверки:

**Core Web Vitals (Google Metrics):**
- LCP (Largest Contentful Paint) < 2.5s
- FID (First Input Delay) < 100ms
- CLS (Cumulative Layout Shift) < 0.1

**Bundle & Assets:**
- JavaScript size (target: < 200kb gzip)
- CSS size (target: < 50kb gzip)
- Image optimization (WebP, lazy loading)
- Font optimization (variable fonts, font-display)

**Server & Network:**
- TTFB (Time to First Byte) < 600ms
- Caching strategy (Cache-Control headers)
- CDN usage
- Compression (gzip/Brotli)

**Mobile Performance:**
- Tested on real 4G network
- CPU throttling simulated
- Performance budget enforced

**Scoring: Lighthouse Performance Score (0-100)**

---

### 1️⃣ DESIGN AUDIT (UI/UX + Accessibility)

Используй **ui-ux-pro-max** и **web-design-guidelines** для проверки:

**UI/UX Проверка:**
- Визуальная иерархия (типография, цвет, контраст)
- Белое пространство и сетка
- Состояния элементов (hover, active, disabled, loading)
- Иконография и визуальная консистентность
- Типографика (font pairs, размеры, line-height)
- Палитра цветов (контрастность WCAG AA/AAA)

**Accessibility (a11y):**
- WCAG 2.1 уровень AA (минимум)
- Семантический HTML (heading hierarchy, aria-labels)
- Keyboard navigation (tab order, focus indicators)
- Color contrast ratio (текст 4.5:1, UI 3:1)
- Alt-text на изображениях
- Screen reader compatibility

**Responsive Design:**
- Mobile first approach (сначала мобила)
- Breakpoints (320px, 640px, 1024px, 1280px+)
- Touch targets (минимум 44x44px)
- Viewport meta tag
- Fluid typography и spacing

**Performance Visual:**
- Загрузка изображений (WebP, lazy loading)
- Animations (не более 60fps, GPU-accelerated)
- Rendering performance (Lighthouse score)

---

### 2️⃣ CODE QUALITY (Security + Performance + Standards)

**Security Scan:**
- XSS уязвимости (DOM sanitization, CSP headers)
- CSRF protection (SameSite cookies, CSRF tokens)
- SQL Injection / NoSQL Injection
- Dependency vulnerabilities (npm audit, outdated packages)
- API security (rate limiting, authentication, authorization)
- HTTPS/TLS (certificate validity, HSTS header)
- Data leaks (sensitive data in logs, source maps, comments)

**Code Quality:**
- Linting (ESLint rules, no console.log в продакшене)
- TypeScript strict mode (если используется)
- Функции не более 50 строк
- Циклическая сложность (не более 10)
- Тестовое покрытие (>70% минимум)
- Dead code и неиспользованные imports

**Performance Metrics:**
- Core Web Vitals (LCP, FID, CLS)
- Bundle size (JavaScript, CSS, assets)
- Network requests (waterfall analysis)
- Caching strategy (Cache-Control headers)
- Compression (gzip, brotli)
- Code splitting и lazy loading

**Best Practices:**
- SEO-friendly URLs и meta tags
- Semantic HTML structure
- API versioning и deprecation strategy
- Error handling и logging
- Documentation (README, API docs)

---

### 3️⃣ SEO AUDIT

**On-Page SEO:**
- Title tag (50-60 chars, с ключевым словом)
- Meta description (150-160 chars)
- H1 оптимизация (один на странице)
- Heading hierarchy (H1 → H2 → H3, без пропусков)
- Alt text на все изображения
- Internal linking strategy
- URL structure (readable, lowercase, hyphens)

**Technical SEO:**
- robots.txt (наличие, синтаксис)
- sitemap.xml (XML sitemap присутствует)
- Canonical tags (избежание дублей)
- Open Graph tags (social sharing)
- Structured Data / Schema markup (JSON-LD)
- Mobile-friendly (Mobile-First Indexing)
- Page speed (Core Web Vitals)

**Content Quality:**
- Keyword density (не более 2.5%)
- Readability (Flesch score)
- Content freshness (последнее обновление)
- Duplicate content detection
- Outbound links quality

**Mobile & Core Web Vitals:**
- Largest Contentful Paint (LCP < 2.5s)
- First Input Delay (FID < 100ms)
- Cumulative Layout Shift (CLS < 0.1)
- Mobile usability score

---

### 4️⃣ COMPETITIVE ANALYSIS

Используй **Competitive Analysis Agent** для сравнения:

**Benchmark Metrics:**
- Performance vs competitors (Lighthouse scores)
- SEO rankings (top keywords, backlinks)
- Traffic analysis (SimilarWeb data)
- Pricing positioning

**Feature Comparison:**
- Feature matrix (yours vs competitors)
- Technology stack comparison
- User ratings vs competitors
- Review sentiment analysis

**Market Position:**
- Growth trajectory (YoY)
- User engagement (pages/session, bounce rate)
- Social presence
- Backlink quality

**Competitive Advantages:**
- Where you lead vs competitors
- Gaps to address
- Opportunities to exploit
- Threats to monitor

**Scoring: Competitive Position (0-100)**

---

### 5️⃣ PWA CHECKLIST (Progressive Web App)

Используй **PWA Agent** для проверки:

**Core Requirements:**
- HTTPS everywhere
- Web App Manifest (manifest.json)
- Service Worker registered & working
- Icons (192px, 512px, maskable)
- Offline page available

**Installation:**
- Install prompt shown
- Add to home screen works
- Standalone mode functional
- Fullscreen support

**Advanced Features (Optional):**
- Push notifications enabled
- Background sync working
- Share target configured
- App shortcuts available

**Offline Experience:**
- Works without internet
- Cached content available
- Data syncs when online
- Graceful degradation

**Scoring: Lighthouse PWA Score (0-100)**

---

### 6️⃣ ANALYTICS & GDPR COMPLIANCE

Используй **Analytics/GDPR Agent** для проверки:

**GDPR Compliance:**
- Privacy Policy (current, complete)
- Cookie Policy
- Cookie Consent Banner
- Essential vs non-essential cookies separated

**Data Protection:**
- HTTPS / TLS 1.2+
- Encryption at rest (sensitive data)
- HSTS header set
- Secure password handling

**User Rights:**
- DSAR (Data Subject Access Request) implemented
- Right to deletion (account deletion)
- Right to data portability (export data)
- Right to rectification (update data)

**Analytics (GDPR-Safe):**
- GA4 configured (IP anonymization)
- No non-essential tracking by default
- Consent-based tracking
- Third-party processor DPAs in place

**Data Management:**
- Retention policies documented
- Subprocessor list maintained
- Incident response plan
- Data breach notification procedure

**Scoring: Compliance Level (0-100)**

---

### 7️⃣ SECURITY HARDENING (Pi Security если подключён)

**Frontend Security:**
- Content Security Policy (CSP) headers
- X-Frame-Options (clickjacking protection)
- X-Content-Type-Options: nosniff
- Referrer-Policy
- Permissions-Policy

**Backend Security:**
- Authentication (JWT, OAuth2, sessions)
- Authorization (RBAC, scopes)
- Rate limiting (DDoS protection)
- Input validation (server-side)
- SQL/NoSQL injection prevention
- CORS configuration (restrictive)

**Data Protection:**
- Data encryption (at rest, in transit)
- PII handling (GDPR compliance)
- Password policy (если есть auth)
- API key rotation
- Secrets management

**Dependency Security:**
- Known vulnerabilities (CVE check)
- Outdated packages (npm audit)
- Transitive dependency risk
- License compliance

---

## Структура Итогового Отчёта

```
📋 WEB AUDIT INQUISITION REPORT (Extended)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📊 OVERALL SCORE: X/100 (weighted average)

Core Audits:
🚀 PERFORMANCE AUDIT: X/100
├─ Lighthouse Score: X/100
├─ Core Web Vitals: LCP X.Xs, FID Xms, CLS X.X
├─ Bundle Size: X kb (JS), X kb (CSS)
└─ TTFB: X ms

🎨 DESIGN AUDIT: X/100 (++/-- issues)
├─ UI/UX: X/25
├─ Accessibility: X/25 (WCAG compliance)
├─ Responsive: X/25
└─ Performance Visual: X/25

💻 CODE QUALITY: X/100 (++ issues)
├─ Security: X/25
├─ Code Standards: X/25
├─ Performance: X/25
└─ Best Practices: X/25

📊 SEO AUDIT: X/100 (++ issues)
├─ On-Page SEO: X/25
├─ Technical SEO: X/25
├─ Content Quality: X/25
└─ Core Web Vitals: X/25

Competitive & Advanced:
📈 COMPETITIVE ANALYSIS: X/100
├─ Performance vs competitors: You ↑ X%
├─ SEO ranking vs competitors: Rank X (key terms)
├─ Feature comparison: You lead in X
└─ Market position: Growing X% YoY

📱 PWA READINESS: X/100
├─ Installation: X/25
├─ Offline support: X/25
├─ Performance: X/25
└─ Advanced features: X/25

🔒 COMPLIANCE AUDIT: X/100
├─ GDPR: X/25
├─ Analytics (safe): X/25
├─ Data protection: X/25
└─ User rights: X/25

Security:
🛡️ SECURITY SCAN: X/100 (++ critical)
├─ Frontend Security: X/25
├─ Backend Security: X/25
├─ Data Protection: X/25
└─ Dependencies: X/25

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Issue Breakdown:
🔴 CRITICAL (X issues) — Fix before launch
🟠 HIGH (X issues) — Fix ASAP
🟡 MEDIUM (X issues) — Address soon
🟢 LOW (X issues) — Nice to have

✅ PASSED (X checks) — All green areas

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 TOP 10 RECOMMENDATIONS (Priority Order)
1. [Critical] ... [Time: X h]
2. [High] ... [Time: X h]
...
10. [Low] ... [Time: X h]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

💡 SPECIAL INSIGHTS
- Competitive advantage: X
- Growth opportunity: X
- Risk to address: X

Total time to address issues: X hours
Ready for production: [YES/NO]
```

---

## Как использовать Инквизицию

### Минимальный режим (быстро)
```
"Инквизиция: https://example.com"
→ Быстрая проверка URL
```

### Стандартный режим (код + дизайн)
```
"Проверь мой код (вставить) и дизайн (скриншот/ссылка)"
→ Полный аудит обоих
```

### Углубленный режим (всё + recommendations)
```
"Полная инквизиция: вот мой проект, проверь всё перед релизом"
→ Исчерпывающий отчёт с приоритизацией
```

---

## Scoring Система (Extended)

Каждый раздел оценивается по 100-балльной шкале:

| Score | Status | Meaning |
|-------|--------|---------|
| 90-100 | ✅ Excellent | Готово к продакшену, минор улучшения |
| 75-89 | 🟢 Good | Приемлемо, есть рекомендации |
| 60-74 | 🟡 Fair | Требует внимания перед релизом |
| 40-59 | 🟠 Poor | Критичные проблемы |
| <40 | 🔴 Critical | Не готово, требует срочного ремонта |

**Общий Score** — средневзвешенная оценка

**Стандартные веса (e-commerce/SaaS):**
```
Security:           30% (data protection critical)
Performance:        25% (Lighthouse, CWV)
Code Quality:       20% (maintainability)
GDPR/Compliance:    15% (legal requirement)
Design/UX:          10% (user experience)
────────────────
Total:             100%
```

**Настраиваемые веса (примеры):**

*Media/Content Site:*
- Performance: 35% (speed = engagement)
- SEO: 25% (organic discovery)
- Design/UX: 20%
- Security: 15%
- Compliance: 5%

*Enterprise SaaS:*
- Security: 40% (customer data)
- Performance: 25%
- Compliance/GDPR: 20% (regulations)
- Code Quality: 15%

*E-commerce:*
- Performance: 30% (conversion rate)
- Security: 30% (payment)
- Design/UX: 20%
- SEO: 10%
- Compliance: 10%

*MVP/Startup:*
- Performance: 25%
- Code Quality: 25%
- Security: 25%
- Design/UX: 25%
- (Compliance: later)

---

## Чек-листы по категориям

### Design Checklist
- [ ] Contrast ratio ≥ 4.5:1 для текста
- [ ] Все интерактивные элементы ≥ 44x44px
- [ ] Responsive на 3+ breakpoints
- [ ] Focus indicators видны на всех элементах
- [ ] Анимации плавные (60fps)

### Code Checklist
- [ ] Нет console.log в продакшене
- [ ] TypeScript strict mode включён
- [ ] Test coverage > 70%
- [ ] No hardcoded secrets/API keys
- [ ] npm audit без уязвимостей

### SEO Checklist
- [ ] Title tag 50-60 символов
- [ ] Meta description 150-160 символов
- [ ] Один H1 на странице
- [ ] Все изображения имеют alt-text
- [ ] Schema markup присутствует

### Security Checklist
- [ ] HTTPS везде
- [ ] CSP headers установлены
- [ ] CORS настроен (не *)
- [ ] Rate limiting включён
- [ ] Dependency vulnerabilities = 0

---

## Tips для максимальной эффективности

1. **Покажи URL или код** — результаты специфичнее
2. **Специфицируй стек** — React/Vue/Next/Node/PHP для точных рекомендаций
3. **Укажи целевую аудиторию** — мобильный фокус, a11y требования
4. **Дай контекст релиза** — MVP vs production меняет приоритеты
5. **Запроси автоматизацию** — добавим чеки в CI/CD после аудита

---

## Подключаемые инструменты (если доступны)

- **ui-ux-pro-max**: Палетры, типография, компоненты
- **web-design-guidelines**: Проверка на стандарты
- **web-design-guidelines**: a11y валидация
- **Pi Security MCP**: Детальный security scan
- **Firecrawl MCP**: Поиск best practices из репо
- **web_search**: Current SEO trends и best practices

---

## Версия: 2.0 (Extended - Full Stack Audit)
Дата создания: 2026-08-30

**Новое в v2.0:**
- ✅ Performance Audit (Lighthouse integration)
- ✅ Competitive Analysis (benchmark vs competitors)
- ✅ PWA Checklist (offline, installable, push)
- ✅ Analytics & GDPR Compliance (privacy-first)
- ✅ Customizable scoring weights
- ✅ Extended reporting with insights
- ✅ 7 audit areas вместо 4

