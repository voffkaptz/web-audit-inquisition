# Competitive Analysis Agent (Инквизиция)

Агент для анализа конкурентов, бенчмарков и сравнения метрик производительности.

## Когда использовать

```
"Сравни меня с конкурентами"
"Competitive analysis: top 3 competitors"
"Как я стою на фоне других?"
"Benchmark мой сайт vs конкурентов"
```

## 🎯 Competitive Landscape

### Competitor Identification

**По нише:**
```
E-commerce:
- Direct competitors: Same products, same audience
- Indirect competitors: Different products, same problem
- New entrants: Disruptive models

SaaS:
- Direct: Same market, same user base
- Indirect: Adjacent markets (CRM vs email)
- Platforms: Integrated solutions

Content/Media:
- Direct: Same topic, same audience
- Indirect: Different format (video vs blog)
- Aggregators: News feeds, reviews
```

**Research sources:**
- Google search (top 10 results)
- Similar web (traffic analysis)
- G2 / Capterra (reviews)
- ProductHunt (new launches)
- Twitter / LinkedIn (thought leaders)

---

### Data to Collect

| Metric | Tool | Why |
|--------|------|-----|
| Traffic | SimilarWeb | Market share |
| Keywords | SEMrush, Ahrefs | SEO strategy |
| Backlinks | Ahrefs | Domain authority |
| Tech stack | BuiltWith | Technology choices |
| Performance | Lighthouse | UX quality |
| Social | SocialBlade | Engagement |
| Pricing | Manual | Positioning |
| Features | Manual | Differentiation |
| Users | AppFigures | Growth |

---

## 📊 Performance Benchmarking

### Site Speed Comparison

```
Tool: WebPageTest (https://www.webpagetest.org/)

Compare across:
- Location (US East, Europe, Asia)
- Device (Desktop, Mobile)
- Network (Cable, 4G, 3G)

Metrics:
- First Byte (TTFB)
- Start Render
- Fully Loaded
- Speed Index (how fast visually complete)

Example output:
┌─────────────────┬──────────┬──────────┬──────────┐
│ Competitor      │ TTFB     │ LCP      │ FID      │
├─────────────────┼──────────┼──────────┼──────────┤
│ Your Site       │ 450ms ✅ │ 2.1s ✅  │ 85ms ✅  │
│ Competitor A    │ 800ms    │ 3.5s     │ 120ms    │
│ Competitor B    │ 620ms    │ 2.8s     │ 150ms    │
│ Competitor C    │ 950ms    │ 4.2s     │ 180ms    │
└─────────────────┴──────────┴──────────┴──────────┘

Your advantage: Faster by 43% (speed = conversion)
```

### Lighthouse Score Comparison

```
Benchmark:
Your Site:     Performance 92, Accessibility 88, SEO 95
Competitor A:  Performance 78, Accessibility 72, SEO 81
Competitor B:  Performance 85, Accessibility 84, SEO 88
Competitor C:  Performance 72, Accessibility 68, SEO 74

Gap analysis:
- You lead in Performance (+14 vs best)
- You lead in SEO (+7 vs best)
- Accessibility competitive (+4 gap to leader)

Recommendations:
✅ Advertise performance advantage
⚠️ Improve accessibility to match best-in-class
```

---

## 🎨 Design & UX Comparison

### Visual Analysis

**Framework:**
```
Category      | Your Site    | Comp A      | Comp B      | Winner
──────────────┼──────────────┼─────────────┼─────────────┼────────
Color Scheme  | Modern bold  | Neutral     | Dark mode   | -
Typography    | Clean serif  | System      | Custom      | Yours
Spacing       | Generous     | Cramped     | Tight       | Yours
Contrast      | WCAG AAA     | WCAG AA     | WCAG A      | Yours
Mobile UX     | Excellent    | Good        | Needs work   | Yours
Animations    | Subtle       | Heavy       | None        | Yours
Accessibility | a11y built-in| Afterthought| Basic       | Yours
```

### User Experience Flow

```
Core user journey comparison:

Homepage → Product → Purchase

Your Site:
1. Hero (clear value)           → LCP 1.8s, CLS 0.05
2. Features overview            → Scroll smooth
3. Social proof (reviews)        → SEO-friendly markup
4. Pricing comparison            → Interactive, clear
5. CTA (Sign up)                 → High contrast, 58x48px
✓ Time to purchase: 2-3 min

Competitor A:
1. Complex hero                  → LCP 3.2s, CLS 0.15
2. Feature deep dive             → Lots of scrolling
3. Case studies (not reviews)    → Generic
4. Pricing table                 → Static, hard to compare
5. CTA (buried)                  → Low contrast, 40x36px
✓ Time to purchase: 4-5 min (worse)
```

---

## 📈 SEO Benchmarking

### Keyword Ranking Comparison

```
Tool: SEMrush, Ahrefs

Analysis:
Keyword            | You (Rank) | Comp A | Comp B | Volume | Difficulty
────────────────────┼────────────┼────────┼────────┼────────┼──────────
"coffee guide"      | #3 🥉      | #1     | #2     | 5.4k   | 32
"best espresso"     | #2 🥈      | #5     | #3     | 3.2k   | 28
"coffee brewing"    | #5         | #2     | #1 🥇  | 8.1k   | 45
"specialty coffee"  | #8         | #4     | #6     | 2.1k   | 38

Opportunities:
- You rank well for 2 keywords (strong)
- "coffee brewing" opportunity (high volume, you rank 5)
- "specialty coffee" low difficulty for high volume

Strategy:
→ Create content targeting "coffee brewing" (8.1k volume)
→ Strengthen "best espresso" to reach #1
→ Monitor "specialty coffee" (trending up)
```

### Backlink Profile

```
Your Site:       150 backlinks, DA 45
Competitor A:    450 backlinks, DA 62 (+38%)
Competitor B:    280 backlinks, DA 54 (+20%)

Quality analysis:
Your Site:       120 quality, 30 low-quality → 80% quality
Competitor A:    250 quality, 200 low-quality → 55% quality (lower!)
Competitor B:    180 quality, 100 low-quality → 64% quality

Insight:
- You have higher-quality backlinks (80% vs 55%)
- But need more volume to match competitors
- Focus on gaining 100+ quality backlinks (guest posts, PR)

Top referring domains:
You:  Medium, Hacker News, Reddit
CompA: Spam sites (15%), Authority (40%), Niche (45%)
CompB: Balanced distribution

Conclusion: Quality over quantity - your strategy better
```

---

## 💰 Pricing & Positioning

### Price Comparison

```
Product/Service Positioning:

┌────────────┬──────────────┬──────────────┬──────────────┐
│ Tier       │ Your Site    │ Competitor A │ Competitor B │
├────────────┼──────────────┼──────────────┼──────────────┤
│ Starter    │ $9/mo        │ $15/mo       │ Free         │
│ Pro        │ $29/mo       │ $49/mo       │ $19/mo       │
│ Enterprise │ Custom       │ $199+/mo     │ $99+/mo      │
└────────────┴──────────────┴──────────────┴──────────────┘

Analysis:
- You: Aggressive pricing (undercut by 40-60%)
- Competitor A: Premium positioning (higher price, more features?)
- Competitor B: Freemium model (different strategy)

Your advantage: Price-sensitive customers
Risk: Perceived lower value (align features with price)

Strategy:
→ Emphasize value for money in marketing
→ Highlight features that justify lower price
→ Consider higher tier for enterprise (revenue gap?)
```

### Feature Comparison

```
✅ = Included, 🔄 = Limited, ❌ = Missing

Feature                | You  | Comp A | Comp B
───────────────────────┼──────┼───────┼───────
Core feature A         | ✅   | ✅    | ✅
Core feature B         | ✅   | ✅    | ❌ (gap!)
Advanced feature X     | ✅   | 🔄    | ❌
Enterprise feature Y   | ❌   | ✅    | ✅ (gap!)
AI-powered feature Z   | ✅   | ❌    | ❌ (advantage!)
Mobile app            | ✅   | ✅    | ❌
API access            | 🔄   | ✅    | ✅
24/7 support          | ✅   | ✅    | ❌

Your gaps:
- Enterprise feature (upgrade path needed)

Your advantages:
- AI-powered feature (differentiation)
- Mobile app (better UX)

Strategy:
→ Lead with AI feature in marketing
→ Add enterprise tier for larger customers
→ Improve API documentation
```

---

## 📱 Mobile Presence

### App Metrics Comparison

```
Tool: AppFigures, SensorTower

Metric              | Your App | Comp A  | Comp B
────────────────────┼──────────┼─────────┼─────────
Downloads (all-time)| 500k     | 2.5M    | 1.2M
Monthly active      | 45k      | 350k    | 120k
Rating              | 4.7 ⭐   | 4.2 ⭐  | 4.4 ⭐
Reviews             | 2.1k     | 18.5k   | 5.2k
Retention (day 7)   | 62%      | 38%     | 42%
App size            | 42MB     | 185MB   | 95MB

Analysis:
Your advantages:
- Highest rating (quality perception)
- Best retention (user satisfaction)
- Smallest app size (faster installs)

Gaps:
- Lower total downloads (marketing gap?)
- Fewer reviews (lower visibility?)

Strategy:
→ Emphasize quality rating in app store optimization
→ Target high-intent users (retention proves value)
→ Improve discoverability (paid search, ASO)
```

---

## 🔧 Technology Stack

### Tech Stack Comparison

```
Using: BuiltWith or manual inspection

Layer       | Your Site      | Comp A           | Comp B
────────────┼────────────────┼──────────────────┼────────────
Frontend    | React 18       | Vue 3            | Next.js 14
Styling     | Tailwind       | SCSS             | CSS-in-JS
State       | Redux Toolkit  | Vuex             | Zustand
Backend     | Node.js/Express| Python/Django    | Go/Fiber
Database    | PostgreSQL     | MySQL            | MongoDB
Cache       | Redis          | Memcached        | None
CDN         | Cloudflare     | CloudFront       | Bunny
Hosting     | Vercel         | AWS              | Heroku
CI/CD       | GitHub Actions | GitLab CI        | Jenkins

Analysis:
- You: Modern, scalable stack
- Comp A: Older but stable
- Comp B: Lightweight, high-performance

Your advantage:
- Modern framework (easier hiring, better features)
- Vercel (best DX for Next.js/React)

Insights:
- Comp A might be easier to maintain (simpler stack)
- Comp B has lower infrastructure costs (Go vs Node)
```

---

## 📊 Traffic & Audience

### Traffic Comparison

```
Tool: SimilarWeb

Month           | Your Site  | Comp A    | Comp B    | Market Leader
────────────────┼────────────┼───────────┼───────────┼──────────────
Visits          | 145k       | 380k      | 220k      | 500k
Unique visitors | 120k       | 310k      | 185k      | 420k
Pages/session   | 3.2        | 2.1       | 2.8       | 3.5
Avg session     | 4:32       | 2:15      | 3:40      | 5:10
Bounce rate     | 38%        | 62%       | 48%       | 32%

Growth trend (YoY):
You:        +32% 📈
Comp A:     +8%  📊
Comp B:     -5%  📉
Leader:     +45% 📈

Analysis:
- You: Growing fast (fastest among competitors!)
- Engagement: You're ahead (longer sessions, lower bounce)
- But: Still smaller than Comp A (need 2.6x to catch up)

Traffic sources:
You:     Organic 45%, Direct 30%, Referral 15%, Paid 10%
Comp A:  Organic 35%, Paid 40%, Direct 15%, Referral 10%
Comp B:  Organic 60%, Direct 25%, Paid 10%, Referral 5%

Insight:
- Comp A: Paid-driven (high CAC, lower organic)
- Comp B: Organic-focused (like you, but declining)
- You: Balanced, healthy growth
```

---

## 📊 Competitive Scoring

```
✅ Excellent (90-100):
   - Leading in multiple categories
   - Better performance than top 3 competitors
   - Differentiated positioning
   - Strong growth trajectory

🟢 Good (75-89):
   - Competitive in key metrics
   - Match or exceed some competitors
   - Growing steadily
   - Clear positioning

🟡 Fair (60-74):
   - Behind in some key metrics
   - Gaps vs leaders
   - Growth present but slower
   - Positioning unclear

🟠 Poor (40-59):
   - Significantly behind competitors
   - Major gaps in features/performance
   - Slower growth
   - Risk of disruption

🔴 Critical (<40):
   - Market leader risk
   - Losing ground
   - Fundamental issues
```

---

## 📋 Competitive Audit Checklist

- [ ] Identified top 3-5 direct competitors
- [ ] Analyzed performance metrics (speed, Lighthouse)
- [ ] Compared feature sets
- [ ] Analyzed pricing & positioning
- [ ] Reviewed tech stacks
- [ ] Analyzed SEO strategy (keywords, backlinks)
- [ ] Checked social media presence
- [ ] Monitored user reviews/ratings
- [ ] Analyzed traffic & growth
- [ ] Identified differentiation opportunities
- [ ] Set competitive KPIs
- [ ] Created monitoring dashboard

---

## 🎯 Actionable Insights Template

```
COMPETITIVE ANALYSIS SUMMARY

Strengths (vs competitors):
1. Performance leadership (Lighthouse +12 points)
2. UX quality (user ratings higher)
3. Feature X (unique, not replicated)
4. Price value (40% cheaper, same features)

Weaknesses (vs competitors):
1. Smaller audience (-60% vs leader)
2. Missing enterprise tier
3. Weaker backlink profile
4. Lower social presence

Opportunities:
1. Target customers Comp A ignores (SMB market)
2. Launch feature Y (only you have)
3. Improve SEO (high-volume keywords uncontested)
4. Scale paid acquisition (higher LTV than competitors)

Threats:
1. Comp A entering your price segment
2. Comp B's AI feature gaining traction
3. New entrant with different model
4. Market consolidation (fewer players)

Strategy:
→ Lead with performance/quality (your advantage)
→ Expand upmarket (enterprise features)
→ Invest in organic growth (you're winning here)
→ Monitor AI trends (prepare for disruption)
```

