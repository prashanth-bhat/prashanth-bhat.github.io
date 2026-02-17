# Deploy to GitHub Pages (prashanth-bhat.github.io)

Follow these steps to deploy your portfolio website to GitHub Pages at `https://prashanth-bhat.github.io`

## Prerequisites
- A GitHub account (create one at https://github.com if you don't have one)
- Git installed on your computer

## Step-by-Step Deployment Guide

### Step 1: Initialize Git Repository

Open Terminal in your project folder and run:

```bash
git init
git add .
git commit -m "Initial commit: Portfolio website"
```

### Step 2: Create GitHub Repository

1. Go to https://github.com
2. Click the **"+"** icon in the top right corner
3. Select **"New repository"**
4. **IMPORTANT**: Name your repository exactly: `prashanth-bhat.github.io`
   - This special naming convention tells GitHub to host it as your main GitHub Pages site
5. **Do NOT** initialize with README, .gitignore, or license (we already have these)
6. Click **"Create repository"**

### Step 3: Connect Local Repository to GitHub

After creating the repository, GitHub will show you commands. Run these in your terminal:

```bash
git remote add origin https://github.com/prashanth-bhat/prashanth-bhat.github.io.git
git branch -M main
git push -u origin main
```

**Alternative if you prefer SSH:**
```bash
git remote add origin git@github.com:prashanth-bhat/prashanth-bhat.github.io.git
git branch -M main
git push -u origin main
```

### Step 4: Enable GitHub Pages (Usually Automatic)

1. Go to your repository on GitHub: `https://github.com/prashanth-bhat/prashanth-bhat.github.io`
2. Click on **"Settings"** tab
3. Scroll down to **"Pages"** in the left sidebar
4. Under **"Source"**, ensure it's set to:
   - Branch: `main`
   - Folder: `/ (root)`
5. Click **"Save"** if needed

### Step 5: Wait for Deployment

- GitHub will automatically build and deploy your site
- This usually takes 1-3 minutes
- You'll see a green checkmark when it's ready
- Your site will be live at: **https://prashanth-bhat.github.io**

## Updating Your Website

Whenever you make changes to your website:

```bash
# Make your changes to the files
# Then commit and push:

git add .
git commit -m "Update portfolio content"
git push origin main
```

GitHub will automatically redeploy your site within a few minutes.

## Quick Commands Reference

```bash
# Check status of your files
git status

# Add all changes
git add .

# Commit changes with a message
git commit -m "Your message here"

# Push to GitHub
git push origin main

# Pull latest changes (if editing from multiple places)
git pull origin main

# View remote repository URL
git remote -v
```

## Troubleshooting

### Issue: "Repository already exists"
- The repository name `prashanth-bhat.github.io` might already be taken
- Check if you already have a repository with this name
- Delete the old one if you want to replace it

### Issue: "Permission denied"
- You may need to set up SSH keys or use a personal access token
- For HTTPS, use: `https://github.com/prashanth-bhat/prashanth-bhat.github.io.git`
- For SSH, set up SSH keys first: https://docs.github.com/en/authentication/connecting-to-github-with-ssh

### Issue: "Site not loading after deployment"
- Wait 5-10 minutes for initial deployment
- Check GitHub Actions tab for build status
- Ensure your repository is named exactly `prashanth-bhat.github.io`
- Make sure `index.html` is in the root directory

### Issue: "404 Page Not Found"
- Verify the repository name is correct
- Check that GitHub Pages is enabled in Settings
- Ensure the main branch is selected as the source

## Custom Domain (Optional)

If you want to use a custom domain like `www.yourname.com`:

1. Buy a domain from a registrar (GoDaddy, Namecheap, etc.)
2. In your repository, create a file named `CNAME` with your domain:
   ```
   www.yourname.com
   ```
3. Configure DNS settings at your domain registrar:
   - Add a CNAME record pointing to `prashanth-bhat.github.io`
4. In GitHub repository Settings → Pages, add your custom domain

## Verification

After deployment, verify your site:
- ✅ Visit https://prashanth-bhat.github.io
- ✅ Check all sections load correctly
- ✅ Test navigation links
- ✅ Test on mobile devices
- ✅ Verify social media links work
- ✅ Check images load properly

## Additional Resources

- [GitHub Pages Documentation](https://docs.github.com/en/pages)
- [Git Basics](https://git-scm.com/book/en/v2/Getting-Started-Git-Basics)
- [GitHub Desktop](https://desktop.github.com/) - GUI alternative to command line

---

**Need Help?**
- GitHub Pages Support: https://docs.github.com/en/pages
- Git Documentation: https://git-scm.com/doc
- Stack Overflow: https://stackoverflow.com/questions/tagged/github-pages

**Your site will be live at: https://prashanth-bhat.github.io** 🎉