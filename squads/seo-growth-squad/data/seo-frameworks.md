# SEO Frameworks Reference

## 1. Pillar-Cluster Content Model

### Concept
A content architecture strategy where a comprehensive "pillar page" covers a broad topic, linked to multiple "cluster pages" that cover specific subtopics in depth. Internal links between pillar and clusters signal topical authority to search engines.

### Structure
```
Pillar Page (broad topic, 3000-5000 words)
  |-- Cluster Page 1 (specific subtopic, 1000-2000 words)
  |-- Cluster Page 2 (specific subtopic, 1000-2000 words)
  |-- Cluster Page 3 (specific subtopic, 1000-2000 words)
  |-- ...
```

### Implementation Rules
- Each pillar covers ONE broad topic comprehensively
- Each cluster targets ONE specific long-tail keyword
- Every cluster links back to the pillar (and vice versa)
- Clusters link to each other when contextually relevant
- One pillar per core topic (avoid overlap)

---

## 2. Topical Authority

### Concept
Search engines reward sites that demonstrate deep expertise in a topic area. Building topical authority means creating comprehensive content coverage across all facets of a topic.

### Building Topical Authority
1. Identify your core topics (3-5 maximum)
2. Map all subtopics for each core topic
3. Create content for every subtopic
4. Interlink all related content
5. Update content regularly to maintain freshness
6. Demonstrate E-E-A-T in every piece

---

## 3. E-E-A-T Framework

### Experience, Expertise, Authoritativeness, Trustworthiness

| Factor | What It Means | How to Demonstrate |
|--------|--------------|-------------------|
| **Experience** | First-hand experience with the topic | Personal anecdotes, case studies, original data |
| **Expertise** | Deep knowledge in the subject | Author bios, credentials, detailed analysis |
| **Authoritativeness** | Recognized as a go-to source | Backlinks, mentions, industry recognition |
| **Trustworthiness** | Accurate, honest, safe | HTTPS, clear sourcing, contact info, reviews |

### YMYL (Your Money or Your Life) Topics
Topics that could impact health, financial stability, or safety require the highest E-E-A-T standards:
- Medical / health information
- Financial advice
- Legal information
- News / current events
- Safety information

---

## 4. Search Intent Framework

### Four Types of Search Intent

| Intent | User Goal | Keywords Signals | Best Content Type |
|--------|----------|-----------------|-------------------|
| **Informational** | Learn something | "how to", "what is", "guide", "tutorial" | Blog posts, guides, videos |
| **Navigational** | Find a specific site/page | Brand names, product names, "login" | Homepage, product pages |
| **Commercial** | Research before purchase | "best", "vs", "review", "top 10" | Comparison, review pages |
| **Transactional** | Complete an action | "buy", "price", "discount", "order", "download" | Product pages, landing pages |

### Intent Mapping Rules
- ALWAYS match content type to search intent
- NEVER target transactional keywords with blog posts
- NEVER target informational keywords with product pages
- Mixed intent keywords should lean toward the dominant intent in SERP

---

## 5. Core Web Vitals Checklist

### LCP (Largest Contentful Paint) -- Target: < 2.5s
- [ ] Optimize server response time (TTFB < 800ms)
- [ ] Implement CDN for static assets
- [ ] Optimize and compress images (WebP/AVIF)
- [ ] Preload critical resources
- [ ] Remove render-blocking CSS/JS
- [ ] Implement lazy loading for below-fold images

### INP (Interaction to Next Paint) -- Target: < 200ms
- [ ] Break up long JavaScript tasks
- [ ] Use web workers for heavy computation
- [ ] Optimize event handlers
- [ ] Minimize main thread work
- [ ] Use requestIdleCallback for non-critical work

### CLS (Cumulative Layout Shift) -- Target: < 0.1
- [ ] Set explicit width/height on images and videos
- [ ] Reserve space for ads and embeds
- [ ] Avoid inserting content above existing content
- [ ] Use CSS containment for dynamic content
- [ ] Preload web fonts with font-display: swap
