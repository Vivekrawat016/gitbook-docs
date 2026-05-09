# Publishing Your Documentation

Once your documentation is ready, publishing it publicly with GitBook takes just a few clicks. GitBook provides a free default URL that you can share immediately — no custom domain required.

## Publishing Options

GitBook offers two ways to share your documentation:

| Option | URL Format | Cost |
|---|---|---|
| **Default GitBook URL** | `https://your-org.gitbook.io/space-name/` | Free |
| **Custom Domain** | `https://docs.yoursite.com` | Paid plan |

This guide focuses on the **free default URL** option.

## Step-by-Step: Publish Your Space

### Step 1: Open Your Space

Log into [gitbook.com](https://gitbook.com) and open the space you want to publish.

### Step 2: Access Share Settings

Click the **Share** button in the top-right corner of your space.

### Step 3: Publish to the Web

In the Share panel:

1. Find the **Publish to web** toggle
2. Switch it to **ON**
3. GitBook will confirm that your space is now public

### Step 4: Copy Your Public URL

After publishing, GitBook displays your public URL in the format:

```
https://YOUR-ORG.gitbook.io/SPACE-NAME/
```

Copy this URL — this is what you'll share with others.

### Step 5: Verify Public Access

Open an **incognito/private browser window** and paste the URL. You should see your documentation without needing to log in.

## Visibility Settings

GitBook offers three visibility options for a space:

| Visibility | Who Can View | Best For |
|---|---|---|
| **Public** | Anyone with the link | Open source docs, public documentation |
| **Unlisted** | Anyone with the link (but not indexed by search engines) | Internal drafts, shared-but-private docs |
| **Private** | Only team members | Internal wikis, confidential docs |

For this assessment, set your space to **Public**.

## After Publishing

### Sharing Your Documentation

Once published, you can share your GitBook URL:
- Include it in your GitHub repository's `README.md`
- Add it to your project's website
- Share it directly with colleagues or reviewers

### Updating Published Content

Your published documentation automatically updates whenever:
- You make changes in **GitBook's editor** (auto-published)
- You push changes to **GitHub** (synced via Git Sync)

No manual re-publishing is needed after initial setup.

## Checking Your Space URL

To find your space URL at any time:

1. Go to your space in GitBook
2. Click **Share** in the top-right
3. Your public URL is displayed in the **Public link** section

---

Next: [Custom Domains →](custom-domains.md)
