# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a template repository for implementing comprehensive SEO optimization on static websites. The repository contains a detailed SEO implementation guide (`SEO_OPTIMIZATION_TEMPLATE.md`) that should be referenced when optimizing any website project.

## SEO Implementation Strategy

When working in this or any derived repository, AI agents should:

### 1. Core SEO Files (Priority: Critical)

**Always create/verify these files exist**:
- `sitemap.xml` - List all pages with priority and change frequency
- `robots.txt` - Configure crawler directives and sitemap location
- `site.webmanifest` - PWA configuration with icons and theme colors

**Reference**: SEO_OPTIMIZATION_TEMPLATE.md sections 1.1-1.3

### 2. Meta Tags Enhancement (Priority: Critical)

**For every HTML page, ensure**:
- Unique `<title>` tag (50-60 characters)
- Meta description (150-160 characters)
- Canonical URL using HTTPS
- Open Graph tags (og:title, og:description, og:image)
- Twitter Card tags
- Favicon links (multiple formats: ICO, SVG, PNG)

**Reference**: SEO_OPTIMIZATION_TEMPLATE.md section 2

### 3. Structured Data (Priority: High)

**Implement JSON-LD schemas**:
- Person schema for personal websites
- Organization/Website schema for business sites
- BreadcrumbList for navigation hierarchy
- LocalBusiness schema if applicable

**Reference**: SEO_OPTIMIZATION_TEMPLATE.md section 3

### 4. Image Optimization (Priority: High)

**For all images**:
- Add descriptive `alt` attributes
- Include explicit `width` and `height` attributes
- Use `loading="lazy"` for below-fold images
- Convert to WebP format with fallback
- Implement responsive `<picture>` elements

**Reference**: SEO_OPTIMIZATION_TEMPLATE.md section 4

### 5. Performance Optimization (Priority: High)

**Implement**:
- Async/defer loading for CSS and JavaScript
- Gzip/Brotli compression
- Cache headers for static assets
- Minimize render-blocking resources
- Target Core Web Vitals: LCP <2.5s, FID <100ms, CLS <0.1

**Reference**: SEO_OPTIMIZATION_TEMPLATE.md section 7

### 6. HTTPS Configuration (Priority: Critical)

**Ensure**:
- All URLs use HTTPS in canonical tags
- HTTP to HTTPS redirects are configured
- HSTS headers are enabled
- sitemap.xml uses HTTPS URLs

**Reference**: SEO_OPTIMIZATION_TEMPLATE.md section 6

## AI-Assisted SEO Implementation Workflow

**When asked to optimize SEO, follow this 4-hour timeline**:

**Hour 1**: Core SEO Files & Meta Tags
1. Scan codebase to identify all HTML pages
2. Generate sitemap.xml with all discovered pages
3. Create robots.txt and site.webmanifest
4. Add/update meta tags in all HTML pages
5. Implement canonical URLs with HTTPS

**Hour 2**: Structured Data & Images
1. Analyze page types and add appropriate JSON-LD schemas
2. Generate favicon suite (ICO, SVG, PNG at multiple sizes)
3. Audit all images for alt text and dimensions
4. Convert images to WebP where beneficial
5. Implement responsive picture elements

**Hour 3**: Performance & Optimization
1. Identify render-blocking resources
2. Implement async CSS loading
3. Add defer/async to JavaScript
4. Configure cache headers
5. Minify CSS/JavaScript if not already done

**Hour 4**: Testing & Validation
1. Validate HTML, sitemap XML, robots.txt syntax
2. Run Lighthouse audit (target: SEO score >90)
3. Test Open Graph tags with Facebook Debugger
4. Verify mobile-friendliness
5. Generate deployment checklist

**Reference**: SEO_OPTIMIZATION_TEMPLATE.md section 15

## Post-Implementation Manual Tasks

**Inform the user they need to**:
1. Set up Google Search Console account
2. Verify domain ownership (DNS TXT record or HTML file)
3. Submit sitemap to Search Console
4. Request indexing for homepage and key pages (rate limit: 10-12/day)
5. Monitor indexing status over 1-2 weeks

**Reference**: SEO_OPTIMIZATION_TEMPLATE.md sections 5 and 9

## Testing & Validation

**Before considering SEO optimization complete, verify**:

```bash
# Check core files are accessible
curl https://yourdomain.com/sitemap.xml
curl https://yourdomain.com/robots.txt
curl https://yourdomain.com/site.webmanifest

# Validate no HTTP canonical URLs exist
grep -r 'rel="canonical"' . | grep 'http://'  # Should return empty
```

**Use these validation tools**:
- Google Rich Results Test: https://search.google.com/test/rich-results
- Facebook Sharing Debugger: https://developers.facebook.com/tools/debug/
- Twitter Card Validator: https://cards-dev.twitter.com/validator
- Mobile-Friendly Test: https://search.google.com/test/mobile-friendly
- Lighthouse: `lighthouse https://yourdomain.com --only-categories=seo`

**Reference**: SEO_OPTIMIZATION_TEMPLATE.md section 8

## Common Pitfalls to Avoid

1. **Duplicate Titles/Descriptions**: Each page must have unique meta tags
2. **Missing Alt Text**: Every `<img>` needs descriptive alt attribute
3. **HTTP Canonical URLs**: All canonical links must use HTTPS
4. **Invalid Sitemap XML**: Validate XML syntax before deployment
5. **Blocking Crawlers**: Check robots.txt doesn't block important pages
6. **Missing OG Images**: Create 1200x630px images for social sharing
7. **Render-Blocking Resources**: Defer non-critical CSS/JS

## Expected Results Timeline

**Implementation**: 2-4 hours (with AI assistance)
**Week 1-2**: First pages indexed by Google
**Month 1**: Core pages indexed, initial organic traffic
**Month 2-3**: Full indexing, 10-50% traffic increase
**Month 6+**: Established rankings, 50-200% traffic growth

**Note**: Technical SEO can be implemented in hours, but search engine ranking improvements take 3-6 months.

## Reference Documentation

Complete SEO implementation details are in `SEO_OPTIMIZATION_TEMPLATE.md` including:
- Step-by-step instructions for each optimization
- Code templates for meta tags, structured data, and configuration files
- Troubleshooting guide for common issues
- Testing tools and validation procedures
- Post-deployment monitoring strategies

When implementing SEO optimizations, always reference the template for specific syntax, best practices, and detailed examples.
