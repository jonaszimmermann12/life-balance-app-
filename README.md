# Life Balance - App Store Pages

This folder contains the Privacy Policy and Support pages for Life Balance.

## Setup GitHub Pages

### Step 1: Create a GitHub Repository

1. Go to [github.com/new](https://github.com/new)
2. Name it `life-balance-app` (or any name you prefer)
3. Make it **Public**
4. Click **Create repository**

### Step 2: Upload These Files

```bash
cd "/Users/jonas.zimmermann/Documents/AI Projects/Habit Balance/Life Balance/AppStore/docs"

git init
git add .
git commit -m "Add privacy policy and support pages"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/life-balance-app.git
git push -u origin main
```

### Step 3: Enable GitHub Pages

1. Go to your repository on GitHub
2. Click **Settings** → **Pages** (in left sidebar)
3. Under "Source", select **Deploy from a branch**
4. Select **main** branch and **/ (root)** folder
5. Click **Save**

### Step 4: Get Your URLs

After a few minutes, your pages will be live at:

- **Privacy Policy:** `https://YOUR_USERNAME.github.io/life-balance-app/`
- **Support Page:** `https://YOUR_USERNAME.github.io/life-balance-app/support.html`

### Step 5: Update App Store Connect

Use these URLs in App Store Connect:
- **Privacy Policy URL:** `https://YOUR_USERNAME.github.io/life-balance-app/`
- **Support URL:** `https://YOUR_USERNAME.github.io/life-balance-app/support.html`

---

## Files Included

| File | Description |
|------|-------------|
| `index.html` | Privacy Policy page |
| `support.html` | Support & FAQ page |
| `README.md` | This setup guide |

## Customization

Before publishing, update these placeholders:
- `your-email@example.com` → Your actual email address

---

## Quick Command (Copy & Paste)

Replace `YOUR_USERNAME` with your GitHub username:

```bash
cd "/Users/jonas.zimmermann/Documents/AI Projects/Habit Balance/Life Balance/AppStore/docs" && \
git init && \
git add . && \
git commit -m "Add privacy policy and support pages" && \
git branch -M main && \
git remote add origin https://github.com/YOUR_USERNAME/life-balance-app.git && \
git push -u origin main
```

Then enable Pages in repository settings.
