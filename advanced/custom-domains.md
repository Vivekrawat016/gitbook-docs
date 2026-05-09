# Custom Domains

> **Note:** Custom domains are available on GitBook's **Pro** and **Business** plans. If you are on the free plan, your documentation will be hosted at the default `gitbook.io` URL. This page is provided for reference.

## What Is a Custom Domain?

A custom domain lets you host your GitBook documentation under your own domain name instead of the default `gitbook.io` URL.

| Default URL | Custom Domain |
|---|---|
| `https://your-org.gitbook.io/docs/` | `https://docs.yoursite.com` |

## When to Use a Custom Domain

Use a custom domain when you want to:
- Present documentation as part of your brand (e.g., `docs.company.com`)
- Avoid showing the `gitbook.io` domain to users
- Improve SEO by associating docs with your main domain

## Setting Up a Custom Domain

### Step 1: Upgrade Your Plan

Custom domains require a paid GitBook plan. Visit [gitbook.com/pricing](https://gitbook.com/pricing) to upgrade.

### Step 2: Add a CNAME Record

In your domain registrar's DNS settings, add a CNAME record:

```
Type:  CNAME
Name:  docs          (or whatever subdomain you want)
Value: hosting.gitbook.com
TTL:   3600
```

This routes `docs.yoursite.com` → GitBook's servers.

### Step 3: Configure in GitBook

1. Go to your GitBook space → **Settings**
2. Navigate to **Custom domain**
3. Enter your domain (e.g., `docs.yoursite.com`)
4. Click **Save**
5. Wait for DNS propagation (can take up to 48 hours)

### Step 4: Verify SSL

GitBook automatically provisions an SSL certificate for your custom domain via Let's Encrypt. Once DNS propagates, your documentation will be available at `https://docs.yoursite.com` with a valid certificate.

## Free Alternative: Default GitBook URL

If you are on the free plan, your documentation is still publicly accessible at:

```
https://YOUR-ORG.gitbook.io/SPACE-NAME/
```

This URL is permanent, shareable, and indexed by search engines — perfectly suitable for most use cases.

---

Back to [Publishing →](publishing.md)
