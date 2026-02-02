# Deploying to GitHub + Vercel

Complete step-by-step guide for deploying this form and enabling easy forking.

---

## Part 1: Push to GitHub

### Step 1: Create a GitHub Repository

1. Go to [github.com/new](https://github.com/new)
2. Fill in the repository details:
   - **Repository name:** `ma-tax-form-128` (or your preferred name)
   - **Description:** `Massachusetts State Tax Form 128 - Application for Abatement of Real Property Tax`
   - **Visibility:** Public (recommended for easy forking) or Private
   - **DO NOT** check "Add a README file" (we already have one)
   - **DO NOT** add .gitignore or license yet
3. Click **"Create repository"**

### Step 2: Prepare Your Local Files

Download the project files from Claude and place them in a folder on your computer. You should have:

```
ma-tax-form-128/
├── index.html
├── vercel.json
├── README.md
└── DEPLOYMENT.md (this file)
```

### Step 3: Initialize Git and Push

Open a terminal/command prompt, navigate to your project folder, and run these commands:

```bash
# Navigate to your project folder
cd path/to/ma-tax-form-128

# Initialize a new Git repository
git init

# Add all files to staging
git add .

# Create the first commit
git commit -m "Initial commit: MA Tax Form 128 web application"

# Rename the default branch to 'main' (GitHub's default)
git branch -M main

# Add your GitHub repository as the remote origin
# Replace YOUR-USERNAME with your GitHub username
git remote add origin https://github.com/YOUR-USERNAME/ma-tax-form-128.git

# Push to GitHub
git push -u origin main
```

### Step 4: Verify on GitHub

1. Go to your repository: `https://github.com/YOUR-USERNAME/ma-tax-form-128`
2. You should see all your files listed
3. The README.md should display automatically at the bottom of the page

---

## Part 2: Deploy to Vercel

### Step 1: Create a Vercel Account (if needed)

1. Go to [vercel.com](https://vercel.com)
2. Click **"Sign Up"**
3. Choose **"Continue with GitHub"** (recommended - makes deployment seamless)
4. Authorize Vercel to access your GitHub account

### Step 2: Import Your Repository

1. From the Vercel dashboard, click **"Add New..."** → **"Project"**
2. You'll see a list of your GitHub repositories
3. Find `ma-tax-form-128` and click **"Import"**

### Step 3: Configure the Project

On the configuration screen:

| Setting | Value |
|---------|-------|
| **Project Name** | `ma-tax-form-128` (or customize) |
| **Framework Preset** | `Other` (should auto-detect) |
| **Root Directory** | `./` (leave as default) |
| **Build Command** | Leave empty (no build needed) |
| **Output Directory** | Leave empty (uses root) |
| **Install Command** | Leave empty (no dependencies) |

4. Click **"Deploy"**

### Step 4: Wait for Deployment

- Vercel will deploy your site (usually takes 30-60 seconds)
- You'll see a success screen with a preview of your site
- Your site is now live!

### Step 5: Access Your Live Site

Your form is now available at:
- **Production URL:** `https://ma-tax-form-128.vercel.app` (or similar)
- **Custom domains** can be added in Project Settings → Domains

---

## Part 3: Automatic Deployments

Once connected, Vercel automatically deploys when you push changes:

```bash
# Make changes to your files, then:
git add .
git commit -m "Description of changes"
git push
```

Vercel will:
1. Detect the push
2. Build and deploy automatically
3. Show deployment status in the Vercel dashboard

---

## Part 4: Enabling Forks

### For Others to Fork and Deploy

Anyone can fork your repository and deploy their own version:

1. **Fork on GitHub:**
   - Visit your repo: `https://github.com/YOUR-USERNAME/ma-tax-form-128`
   - Click the **"Fork"** button (top right)
   - They now have their own copy

2. **Deploy Their Fork to Vercel:**
   - Go to [vercel.com/new](https://vercel.com/new)
   - Import their forked repository
   - Deploy (same steps as above)

### Add Fork Instructions to README

Consider adding this to your README.md:

```markdown
## Fork & Deploy Your Own

1. Click "Fork" at the top of this repository
2. Go to [vercel.com/new](https://vercel.com/new)
3. Import your forked repository
4. Click "Deploy"

Your own instance will be live in under a minute!
```

---

## Part 5: Optional Customizations

### Add a Custom Domain

1. Go to your Vercel project dashboard
2. Click **"Settings"** → **"Domains"**
3. Add your custom domain
4. Follow DNS configuration instructions

### Protect with Password (Vercel Pro)

If you need to restrict access:
1. Project Settings → **"Deployment Protection"**
2. Enable password protection

### Add Analytics

1. Project Settings → **"Analytics"**
2. Enable Vercel Analytics (free tier available)

---

## Troubleshooting

### "Permission denied" when pushing to GitHub

```bash
# Check your remote URL
git remote -v

# If using HTTPS, you may need a Personal Access Token
# Generate one at: GitHub → Settings → Developer settings → Personal access tokens

# Or switch to SSH:
git remote set-url origin git@github.com:YOUR-USERNAME/ma-tax-form-128.git
```

### Vercel deployment fails

1. Check the build logs in Vercel dashboard
2. Ensure `vercel.json` is in the root directory
3. Verify all files are committed and pushed to GitHub

### Changes not appearing after push

1. Check Vercel dashboard for deployment status
2. Hard refresh your browser (Ctrl+Shift+R or Cmd+Shift+R)
3. Clear browser cache if needed

---

## Quick Reference Commands

```bash
# Clone your repo to a new machine
git clone https://github.com/YOUR-USERNAME/ma-tax-form-128.git

# Check status
git status

# View commit history
git log --oneline

# Create a branch for new features
git checkout -b feature-name

# Merge branch back to main
git checkout main
git merge feature-name
git push
```

---

## Support

- **Vercel Docs:** [vercel.com/docs](https://vercel.com/docs)
- **GitHub Docs:** [docs.github.com](https://docs.github.com)
- **pdf-lib Docs:** [pdf-lib.js.org](https://pdf-lib.js.org)
