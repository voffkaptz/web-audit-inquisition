# Analytics & GDPR Compliance Agent (Инквизиция)

Агент для проверки соответствия GDPR, конфиденциальности и аналитики.

## Когда использовать

```
"GDPR audit: соответствую ли я?"
"Analytics compliance check"
"Privacy policy review"
"Куки consent management"
"Data processing audit"
```

## 🔒 GDPR Basics (для веб-приложений)

**GDPR применяется если:**
```
✅ Вы в ЕС
✅ Ваши пользователи в ЕС (даже если вы нет)
✅ Вы обрабатываете персональные данные (IP, cookies, email, etc)

Штрафы за нарушение:
- €20,000,000 или 4% годового оборота (серьезное нарушение)
- €10,000,000 или 2% годового оборота (нарушение)
```

---

## 📋 GDPR Compliance Checklist

### 1. Privacy Policy

**Must include:**
```
✅ What data you collect
  - Personal data (email, name, IP)
  - Behavioral data (clicks, page views)
  - Cookies & tracking

✅ Why you collect it
  - Service delivery
  - Analytics
  - Marketing
  - Legal obligation

✅ How long you keep it
  - User data: X days/months
  - Cookies: X days
  - Logs: X days

✅ Who you share it with
  - Third-party services (Google Analytics, Stripe)
  - Subprocessors

✅ User rights
  - Right to access (DSAR)
  - Right to delete
  - Right to rectification
  - Right to data portability
  - Right to withdraw consent

✅ Contact info
  - Data Protection Officer (DPO) email
  - How to request data/deletion
```

**Template location:**
```
/privacy or /privacy-policy
Make it easy to find (footer link)
```

### 2. Cookie Consent Banner

**Required for non-essential cookies:**

```html
<!-- Cookie Consent Banner -->
<div id="cookie-banner" class="cookie-banner">
  <p>We use cookies for analytics and to improve your experience.</p>
  <div class="cookie-actions">
    <button id="cookie-reject">Reject</button>
    <button id="cookie-accept">Accept</button>
    <a href="/privacy">More info</a>
  </div>
</div>

<script>
// Check if consent given
const hasConsent = localStorage.getItem('cookie-consent');
if (!hasConsent) {
  document.getElementById('cookie-banner').style.display = 'block';
}

// Accept all
document.getElementById('cookie-accept').addEventListener('click', () => {
  localStorage.setItem('cookie-consent', 'all');
  enableAllTracking();
  document.getElementById('cookie-banner').style.display = 'none';
});

// Reject non-essential
document.getElementById('cookie-reject').addEventListener('click', () => {
  localStorage.setItem('cookie-consent', 'essential-only');
  disableNonEssentialTracking();
  document.getElementById('cookie-banner').style.display = 'none';
});
</script>

<style>
.cookie-banner {
  position: fixed;
  bottom: 0;
  width: 100%;
  background: #333;
  color: white;
  padding: 20px;
  z-index: 9999;
}

.cookie-actions button {
  background: #2196F3;
  color: white;
  border: none;
  padding: 10px 20px;
  margin-left: 10px;
  cursor: pointer;
}

.cookie-actions button:first-child {
  background: #666;
}
</style>
```

### 3. Cookie Categories

**Essential (No consent needed):**
```
- Session cookies (PHP, ASP.NET)
- CSRF tokens
- Authentication cookies
- Load balancing
- Security/DDoS protection

These are necessary for the site to function.
```

**Analytics (Requires consent):**
```
- Google Analytics
- Mixpanel
- Amplitude
- Segment
- Custom tracking

These measure user behavior and performance.
```

**Marketing (Requires consent):**
```
- Facebook Pixel
- Google Ads tracking
- LinkedIn Insight
- Twitter Conversion
- Retargeting cookies

These enable targeted ads.
```

**Preference (Requires consent):**
```
- Language selection
- Dark mode preference
- Currency choice
- Layout preference

User customization.
```

---

## 📊 Analytics Implementation (GDPR-Safe)

### Google Analytics 4 (GA4)

**Setup:**

```html
<!-- Add script to <head> -->
<script>
// Only load if user consented
if (localStorage.getItem('cookie-consent') === 'all') {
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  // Anonymize IP
  gtag('config', 'G-XXXXXXXXXX', {
    'anonymize_ip': true,
    'allow_google_signals': false,
    'allow_ad_personalization_signals': false
  });
}
</script>
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
```

**GDPR-Safe Configuration:**

```js
gtag('config', 'G-XXXXXXXXXX', {
  // Anonymize IP addresses
  'anonymize_ip': true,
  
  // Disable Google signals (cross-site tracking)
  'allow_google_signals': false,
  
  // Disable personalized ads
  'allow_ad_personalization_signals': false,
  
  // User consent mode
  'allow_google_signals': false,
  'enable_display_cookie': false
});

// Track only necessary events
gtag('event', 'page_view');
gtag('event', 'purchase', {
  'transaction_id': '12345',
  'value': 99.99
});
```

**Data Retention:**

```
In Google Analytics:
1. Go to Admin → Data Settings
2. Set User data retention: 2 or 6 months (not indefinite)
3. Set Event retention: 2 or 6 months
4. Turn OFF: "Keep all data" option
```

### Plausible Analytics (Privacy-First Alternative)

```html
<!-- Privacy-friendly analytics (no tracking ID needed) -->
<script defer data-domain="example.com" src="https://plausible.io/js/script.js"></script>

<!-- Features: -->
<!-- ✅ No cookies by default -->
<!-- ✅ No tracking ID -->
<!-- ✅ GDPR compliant -->
<!-- ✅ Lightweight (1.3kb) -->
<!-- ✅ No personal data -->
```

### Fathom Analytics (European-Hosted)

```html
<!-- Hosts data in EU (better GDPR) -->
<script src="https://cdn.usefathom.com/script.js" 
        data-site="XXXXX" 
        defer></script>
```

---

## 🔐 Data Processing Agreement (DPA)

**Required for third-party services:**

### List of Processors

```
Service              | Processor      | Has DPA? | Location
─────────────────────┼────────────────┼──────────┼──────────
Google Analytics 4   | Google         | ✅ Yes   | EU + US*
Stripe               | Stripe         | ✅ Yes   | EU + US*
SendGrid             | Twilio         | ✅ Yes   | Global
Cloudflare           | Cloudflare     | ✅ Yes   | Global
AWS                  | Amazon         | ✅ Yes   | Global
Sentry               | Sentry         | ✅ Yes   | EU/US

* = Need Standard Contractual Clauses (SCCs)
```

### Creating DPA

```markdown
# Data Processing Agreement

## Definitions
- Controller: You (the company)
- Processor: Vendor (Google, Stripe, etc)
- Personal Data: User data
- Processing: Any operation on data (store, analyze, delete)

## Scope
1. What data is processed?
   - Customer email, name, payment info
   - Anonymous event data
   - IP addresses

2. Purpose of processing?
   - Delivery of service
   - Analytics
   - Billing

3. Duration?
   - During contract period
   - + 30 days for deletion

## Processor Obligations
- Process only as instructed
- Ensure confidentiality
- Implement security measures
- Assist with user rights requests
- Delete/return data after contract ends
- No subprocessing without approval

## Data Subject Rights
- Right to access (DSAR)
- Right to deletion
- Right to rectification
- Right to object

## Liability
- Processor liable for data breach
- Indemnification clause
- Insurance requirements
```

---

## 📝 User Rights Implementation

### Data Subject Access Request (DSAR)

```js
// Create DSAR form endpoint
app.post('/api/dsar', (req, res) => {
  const { email } = req.body;
  
  // Verify email belongs to registered user
  const user = db.users.findOne({ email });
  if (!user) return res.status(404).send('User not found');
  
  // Collect all data
  const userData = {
    profile: user,
    orders: db.orders.find({ userId: user.id }),
    pageViews: db.analytics.find({ userId: user.id }),
    cookies: db.sessionCookies.find({ userId: user.id }),
    communications: db.emails.find({ recipient: email })
  };
  
  // Create JSON export
  const json = JSON.stringify(userData, null, 2);
  
  // Send to user
  res.json({
    status: 'ready',
    download_url: generateTemporaryLink(json),
    expires_in: '7 days'
  });
});
```

### Right to Deletion (Forget Me)

```js
app.post('/api/delete-account', authenticate, async (req, res) => {
  const userId = req.user.id;
  const email = req.user.email;
  
  // Soft delete (30-day grace period)
  db.users.updateOne({ id: userId }, {
    deleted_at: new Date(),
    scheduled_deletion: new Date(Date.now() + 30*24*60*60*1000)
  });
  
  // Queue hard delete after 30 days
  scheduleHardDelete(userId, 30);
  
  // Delete immediately:
  // - Analytics events
  // - Cookies
  // - Sessions
  // - Tracking data
  db.analytics.deleteMany({ userId });
  db.cookies.deleteMany({ userId });
  db.sessions.deleteMany({ userId });
  
  // Keep for legal/tax reasons (encrypted):
  // - Orders (tax law: 6 years)
  // - Invoices (accounting: 6 years)
  // - Audit logs (security: 1 year)
  
  // Notify user
  sendEmail({
    to: email,
    subject: 'Account scheduled for deletion',
    body: 'Your account will be permanently deleted in 30 days. Reply to cancel.'
  });
  
  res.json({ status: 'Account scheduled for deletion' });
});

// Hard delete after grace period
function scheduleHardDelete(userId, delayDays) {
  setTimeout(() => {
    db.users.deleteOne({ id: userId });
    db.orders.deleteMany({ userId, deleted_at: { $lt: new Date(Date.now() - 30*24*60*60*1000) } });
    // Hard delete non-essential data
  }, delayDays * 24 * 60 * 60 * 1000);
}
```

### Right to Data Portability

```js
app.get('/api/data-export', authenticate, (req, res) => {
  const userId = req.user.id;
  
  // Export all user data in standard format
  const userData = {
    user: db.users.findOne({ id: userId }),
    orders: db.orders.find({ userId }),
    events: db.events.find({ userId }),
    preferences: db.preferences.findOne({ userId })
  };
  
  // Format as portable JSON
  const json = JSON.stringify(userData, null, 2);
  
  // Or CSV for spreadsheet import
  const csv = convertToCSV(userData);
  
  // Return as download
  res.setHeader('Content-Type', 'application/json');
  res.setHeader('Content-Disposition', 'attachment; filename="my-data.json"');
  res.send(json);
});
```

---

## 🛡️ Security & Encryption

### Data Encryption

```js
const crypto = require('crypto');

// Encrypt sensitive data at rest
function encryptData(plaintext, key) {
  const iv = crypto.randomBytes(16);
  const cipher = crypto.createCipheriv('aes-256-gcm', key, iv);
  let encrypted = cipher.update(plaintext);
  encrypted = Buffer.concat([encrypted, cipher.final()]);
  const authTag = cipher.getAuthTag();
  
  return iv.toString('hex') + ':' + authTag.toString('hex') + ':' + encrypted.toString('hex');
}

// Decrypt
function decryptData(encrypted, key) {
  const parts = encrypted.split(':');
  const iv = Buffer.from(parts[0], 'hex');
  const authTag = Buffer.from(parts[1], 'hex');
  const decipher = crypto.createDecipheriv('aes-256-gcm', key, iv);
  decipher.setAuthTag(authTag);
  let decrypted = decipher.update(Buffer.from(parts[2], 'hex'));
  decrypted = Buffer.concat([decrypted, decipher.final()]);
  
  return decrypted.toString();
}

// Usage
const secret = process.env.ENCRYPTION_KEY; // 32-byte key
const encrypted = encryptData(userEmail, secret);
// Store encrypted in DB
```

### HTTPS Everywhere

```
- All traffic must be HTTPS
- Use TLS 1.2+ (not 1.1)
- HSTS header (force HTTPS)

Header: Strict-Transport-Security: max-age=31536000; includeSubDomains
```

---

## 📋 Privacy Checklist

- [ ] Privacy Policy published and current
- [ ] Cookie Policy published
- [ ] Cookie consent banner implemented
- [ ] Essential vs non-essential cookies categorized
- [ ] Analytics configured for GDPR compliance
- [ ] DPA in place with all processors
- [ ] User can access their data (DSAR)
- [ ] User can delete their account
- [ ] User can export their data
- [ ] 30-day grace period for deletion (or immediate)
- [ ] Sensitive data encrypted at rest
- [ ] HTTPS everywhere
- [ ] HSTS header set
- [ ] Data retention policies documented
- [ ] Incident response plan
- [ ] Third-party processor list maintained
- [ ] No tracking by default (opt-in)
- [ ] No fingerprinting
- [ ] No cookie wall (can use site without accepting)

---

## 📊 Compliance Scoring

```
✅ Excellent (90-100):
   - Full GDPR compliance
   - Privacy-first by design
   - User rights implemented
   - Encryption enabled
   - Regular audits

🟢 Good (75-89):
   - Core requirements met
   - Privacy policy present
   - User rights available
   - Most third-party DPAs

🟡 Fair (60-74):
   - Basic GDPR features
   - Privacy policy present
   - Some user rights missing
   - Some DPAs missing

🟠 Poor (40-59):
   - Major gaps
   - Illegal tracking
   - No user rights
   - Missing DPAs

🔴 Critical (<40):
   - Not GDPR compliant
   - Legal liability
```

---

## 🔍 Audit Tools

```
Free:
- GDPR Compliance Checklist (https://gdprchecklist.io/)
- Cookie-Law.org (check requirements)
- Termly (privacy policy generator)

Paid:
- TrustArc (full GDPR audit)
- OneTrust (compliance management)
- BigCompli (audit & remediation)
```

---

## 🎯 Implementation Order

1. **Week 1: Foundation**
   - Write Privacy Policy
   - Set up Cookie Banner
   - Audit current tracking

2. **Week 2: Analytics**
   - GA4 GDPR configuration
   - Remove non-compliant trackers
   - Implement consent checks

3. **Week 3: Infrastructure**
   - Add user DSAR endpoint
   - Implement data export
   - Add account deletion

4. **Week 4: Hardening**
   - Encrypt sensitive data
   - Set HTTPS/HSTS
   - Update DPAs
   - Test with GDPR tool

