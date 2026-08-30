# Inquisition Scoring Profiles

Предустановки scoring weights для разных типов проектов.

---

## 1. E-COMMERCE

**Приоритеты:** Конверсия → Платежная безопасность → Скорость → SEO

```yaml
Profile: e-commerce
Target: Online store, marketplace, digital products

Weights:
  Performance: 30%      # Speed = conversion rate
  Security: 30%         # Payment security critical
  Design/UX: 20%        # User experience drives sales
  SEO: 10%              # Organic discovery
  Compliance: 10%       # PCI DSS, GDPR

Focus areas:
  - Lighthouse score > 85
  - LCP < 2.5s, CLS < 0.1
  - Payment flow security
  - Mobile UX (60% traffic)
  - Product schema markup
  - Checkout optimization

Compliance:
  - PCI DSS Level 1
  - GDPR (if EU customers)
  - Accessibility AA minimum
  - Cookie consent
```

---

## 2. SAAS (B2B)

**Приоритеты:** Безопасность → Производительность → Надежность → Фичи

```yaml
Profile: saas-b2b
Target: SaaS applications, management tools, APIs

Weights:
  Security: 40%         # Enterprise expects it
  Performance: 25%      # App responsiveness
  Code Quality: 20%     # Maintainability & stability
  Compliance: 10%       # SOC 2, HIPAA, etc
  Design/UX: 5%         # Professional interface OK

Focus areas:
  - Zero critical vulnerabilities
  - Uptime > 99.9%
  - Response time < 200ms
  - Audit logs & compliance
  - Role-based access (RBAC)
  - API security (rate limiting, JWT)
  - Encrypted at rest & transit

Compliance:
  - SOC 2 Type II (if enterprise)
  - GDPR + CCPA
  - ISO 27001 (if regulated)
  - Data residency options
```

---

## 3. MEDIA / CONTENT

**Приоритеты:** SEO → Скорость → Контент → Дизайн

```yaml
Profile: media-content
Target: Blog, news, magazine, educational content

Weights:
  SEO: 30%              # Organic discovery everything
  Performance: 25%      # Speed = rankings
  Design/UX: 20%        # Content presentation
  Compliance: 15%       # Data protection (comments, analytics)
  Security: 10%         # Basic security OK

Focus areas:
  - Keyword ranking (competitive)
  - Backlink profile
  - Schema markup (articles, breadcrumbs)
  - Content readability
  - Mobile-friendly
  - Core Web Vitals
  - Social sharing optimization
  - Engagement metrics

SEO Targets:
  - LCP < 2.5s (ranking factor)
  - CLS < 0.1
  - Mobile friendly 100%
  - Semantic HTML
  - Internal linking strategy
```

---

## 4. ENTERPRISE / CORPORATE

**Приоритеты:** Безопасность → Соответствие → Надежность → Производительность

```yaml
Profile: enterprise
Target: Large corporations, regulated industries, internal tools

Weights:
  Security: 35%         # Highest priority
  Compliance: 30%       # Regulations (HIPAA, SOX, etc)
  Performance: 20%      # Stability matters
  Code Quality: 15%     # Maintainability for large teams
  Design/UX: 0%         # Function > form

Focus areas:
  - Advanced security (WAF, DLP)
  - Compliance audits (regular)
  - Disaster recovery & backup
  - SSO & MFA
  - Encryption (AES-256)
  - Audit trails (detailed logging)
  - Access controls (RBAC, ABAC)
  - Vulnerability scanning (continuous)

Compliance:
  - SOC 2 Type II
  - HIPAA (if healthcare)
  - PCI DSS (if payments)
  - ISO 27001
  - GDPR + local regulations
```

---

## 5. STARTUP / MVP

**Приоритеты:** Скорость → Функциональность → Базовая безопасность → Дизайн

```yaml
Profile: startup-mvp
Target: Early stage, MVP, rapid development

Weights:
  Performance: 25%      # User experience
  Code Quality: 25%     # Foundation for scaling
  Security: 25%         # Basic (no enterprise needs yet)
  Design/UX: 25%        # Competitive feature parity
  Compliance: 0%        # Add later when needed

Focus areas:
  - Fast page loads (< 3s)
  - Mobile responsive
  - Core functionality solid
  - Test coverage > 50%
  - HTTPS enabled
  - Error logging (Sentry)
  - Analytics (Plausible)
  - Basic SEO

Defer to Later:
  - Advanced compliance (until revenue)
  - Enterprise features (until needed)
  - Detailed auditing (mvp focus)
  - PWA (nice to have)
```

---

## 6. NONPROFIT / PUBLIC SERVICE

**Приоритеты:** Доступность → Производительность → Соответствие → Безопасность

```yaml
Profile: nonprofit
Target: NGOs, charities, public institutions, government

Weights:
  Accessibility: 30%    # Social responsibility
  Performance: 25%      # Users on slow connections
  Compliance: 25%       # Data protection (sensitive)
  Security: 15%         # Donor data protection
  Design/UX: 5%         # Functional interface

Focus areas:
  - WCAG AAA compliance (accessibility)
  - Works on slow networks (3G, etc)
  - Mobile-first (users on phones)
  - Screen reader compatible
  - Clear language (not jargon)
  - Donation security (PCI DSS)
  - Volunteer data protection
  - GDPR/CCPA compliance

Design:
  - Clear navigation
  - High contrast
  - Keyboard navigation
  - Alt text for all images
  - Donation process simple
```

---

## 7. GOVERNMENT / REGULATED

**Приоритеты:** Соответствие → Безопасность → Доступность → Производительность

```yaml
Profile: government
Target: Government agencies, regulated services, citizen-facing

Weights:
  Compliance: 35%       # Regulations first
  Security: 30%         # Citizen data protection
  Accessibility: 20%    # Legal requirement (ADA, WCAG AAA)
  Performance: 10%      # Secondary
  Design/UX: 5%         # Functional OK

Focus areas:
  - WCAG AAA compliance (legal)
  - Section 508 compliant
  - PII encryption (citizen data)
  - Audit logs (detailed)
  - FISMA compliance (if US federal)
  - Zero-trust architecture
  - Multi-factor authentication
  - Accessibility testing

Compliance:
  - ADA Title III (if public-facing)
  - GDPR + local regs
  - Right to be forgotten
  - Data residency requirements
  - Accessibility requirements
```

---

## 8. FINANCIAL SERVICES

**Приоритеты:** Безопасность → Соответствие → Надежность → Производительность

```yaml
Profile: fintech
Target: Banking, insurance, investments, crypto, payments

Weights:
  Security: 40%         # Highest priority
  Compliance: 30%       # Regulations (PCI DSS, MAS, FCA)
  Performance: 15%      # Stability matters
  Code Quality: 10%     # Maintainability
  Design/UX: 5%         # Secondary

Focus areas:
  - PCI DSS Level 1 (if processing cards)
  - Encryption everywhere (TLS 1.3+)
  - Multi-factor authentication
  - Fraud detection
  - Audit trails (complete)
  - Penetration testing (regular)
  - Compliance monitoring
  - Disaster recovery (RTO < 1 hour)

Security:
  - API rate limiting
  - IP whitelisting
  - Anomaly detection
  - Zero-knowledge architecture
  - Bug bounty program
  - Compliance audits (annual)

Compliance:
  - PCI DSS
  - SOC 2 Type II
  - GDPR
  - Local finance regulations
```

---

## 9. GAMING / ENTERTAINMENT

**Приоритеты:** Производительность → Дизайн → Платежи → Безопасность

```yaml
Profile: gaming-entertainment
Target: Games, streaming, entertainment platforms

Weights:
  Performance: 35%      # Framerate = user retention
  Design/UX: 25%        # Player experience
  Security: 20%         # Account security, cheat prevention
  Compliance: 15%       # COPPA (if under 13), GDPR
  Code Quality: 5%      # Gaming-specific optimization

Focus areas:
  - 60 FPS minimum (120+ for competitive)
  - Sub-100ms latency (multiplayer)
  - Mobile optimization (battery, heat)
  - CDN for content delivery
  - Cheat detection & prevention
  - Secure account system
  - Transaction security
  - Parental controls (if needed)

Performance:
  - LCP < 1.5s (critical)
  - Network optimized (WebSocket for realtime)
  - Graphics optimization
  - Battery-efficient code
  - Offline capabilities

Compliance:
  - COPPA (children's privacy)
  - GDPR (if EU players)
  - Age verification (if needed)
  - Refund policy (clear)
```

---

## 10. HEALTH / MEDICAL

**Приоритеты:** Безопасность → Соответствие → Надежность → Производительность

```yaml
Profile: healthcare
Target: Telehealth, medical records, health tracking, diagnosis

Weights:
  Security: 40%         # Patient data critical
  Compliance: 35%       # HIPAA, regulations
  Reliability: 15%      # Uptime critical (patient care)
  Performance: 10%      # Secondary

Focus areas:
  - HIPAA compliance (US) or equivalent
  - End-to-end encryption (patient data)
  - Secure communication (HIPAA-compliant messaging)
  - PHI protection (stringent)
  - Access controls (minimal privileges)
  - Audit logging (detailed, immutable)
  - Breach notification (required)
  - Regular penetration testing

Data Protection:
  - AES-256 encryption at rest
  - TLS 1.3+ in transit
  - Field-level encryption for PHI
  - Separate encryption keys
  - Zero-knowledge architecture

Compliance:
  - HIPAA (US) / GDPR (EU)
  - GDPR Special Categories (health data)
  - Right to be forgotten (limited)
  - Consent management
```

---

## How to Use These Profiles

### With Built-in Presets

```
"Инквизиция:
[URL + код]
Profile: e-commerce
"

→ Automatically applies E-Commerce weights
```

### Custom Combination

```
"Инквизиция:
[URL + код]

Weights:
  Performance: 35%
  GDPR: 30%
  Code: 20%
  Design: 10%
  Security: 5%
"

→ Uses your exact weights
```

### Multiple Projects

```
"Compare these projects:

Project A (SaaS):
[URL + code]
Profile: saas-b2b

Project B (Content):
[URL]
Profile: media-content
"

→ Each scored with appropriate weights
```

---

## Profile Decision Tree

```
What type of project?

├─ Online selling?
│  └─ E-COMMERCE
│
├─ Software as a Service?
│  └─ SAAS-B2B
│
├─ Blog, News, Media?
│  └─ MEDIA-CONTENT
│
├─ Large company, regulated?
│  └─ ENTERPRISE
│
├─ New startup, MVP?
│  └─ STARTUP-MVP
│
├─ Nonprofit or public service?
│  └─ NONPROFIT
│
├─ Government or public-facing?
│  └─ GOVERNMENT
│
├─ Finance, payments, crypto?
│  └─ FINTECH
│
├─ Games, entertainment?
│  └─ GAMING-ENTERTAINMENT
│
└─ Health, medical, telehealth?
   └─ HEALTHCARE
```

---

## Creating Custom Profiles

**Template:**

```yaml
Profile: my-custom-profile
Target: [Describe your project type]

Weights:
  Performance: X%
  Security: X%
  Code Quality: X%
  Design/UX: X%
  Compliance: X%
  [Others]: X%
  Total: 100%

Focus areas:
  - [Priority 1]
  - [Priority 2]
  - [Priority 3]

Compliance:
  - [Requirement 1]
  - [Requirement 2]

Targets:
  - Lighthouse > X
  - LCP < X seconds
  - [Custom metric]
```

---

**Using Inquisition Profiles v2.0:**

Choose preset or create custom → Get tailored scoring → Prioritized recommendations 🎯

