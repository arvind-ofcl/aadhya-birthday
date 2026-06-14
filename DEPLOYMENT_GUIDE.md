# 🚀 GitHub Pages Deployment Guide

## Step-by-Step Deployment Instructions

### Step 1: Prepare Your GitHub Repository
1. Go to [github.com](https://github.com) and log in with your account
2. Click the **+** icon in top right → **New repository**
3. Name it: `aadhyasri-birthday` (or any name you prefer)
4. Add description: "Aadhyasri's 1st Birthday Website"
5. Choose **Public** (required for free GitHub Pages)
6. Click **Create repository**

---

### Step 2: Upload Your Files
You have two options:

#### **Option A: Using GitHub Web Interface (Easiest)**
1. In your new repository, click **Add file** → **Upload files**
2. Drag & drop these items from `e:\Aadhya - Bday`:
   - `index.html` (rename from aadhyasri-birthday.html)
   - `Photos/` folder (with all 12 photos)
   - `README.md`
   - `.gitignore`
3. Add commit message: "Initial commit: Birthday website"
4. Click **Commit changes**

#### **Option B: Using Git Command Line (More Control)**
```bash
# Install Git from git-scm.com if you haven't

# Clone your repository
git clone https://github.com/YOUR-USERNAME/aadhyasri-birthday.git
cd aadhyasri-birthday

# Copy files from e:\Aadhya - Bday to this folder
# (Copy index.html, Photos/, README.md, .gitignore)

# Upload to GitHub
git add .
git commit -m "Initial commit: Birthday website with photos and details"
git push origin main
```

---

### Step 3: Enable GitHub Pages
1. In your repository, go to **Settings** (⚙️ icon)
2. Scroll down to **Pages** (left sidebar)
3. Under "Source", select **Deploy from a branch**
4. Select branch: **main** and folder: **/ (root)**
5. Click **Save**
6. GitHub will show your live URL: `https://YOUR-USERNAME.github.io/aadhyasri-birthday`

---

### Step 4: Access Your Live Website
- Your site is now live at: `https://YOUR-USERNAME.github.io/aadhyasri-birthday`
- Share this URL with family and friends!
- It can take 1-2 minutes for the site to go live after initial setup

---

## Important Notes

### File Names
- Main file **must be** named `index.html` (not aadhyasri-birthday.html)
- Photo folder must be named `Photos/` (case-sensitive on some servers)
- Keep all files in the root directory

### Photo Paths
The photos are loaded via relative paths:
- `Photos/1st_Month.jpeg` through `Photos/12th_Month.jpeg`
- Ensure all 12 photo files are in the Photos folder
- Supported formats: JPEG, PNG, JPG

### Domain (Optional)
To use a custom domain instead of github.io:
1. In **Settings** → **Pages**
2. Add your custom domain under "Custom domain"
3. Update your domain's DNS settings (GitHub will show instructions)

---

## Troubleshooting

**Photos not showing?**
- Verify `Photos/` folder is uploaded
- Check file names match exactly: `1st_Month.jpeg`, `2nd_Month.jpeg`, etc.
- Clear browser cache (Ctrl+Shift+Delete)

**Site not appearing after 5 minutes?**
- Go to Settings → Pages and verify source is set correctly
- Check repository name in the URL

**Want to update content?**
- Edit files in the repository
- Commit changes
- GitHub Pages auto-deploys (usually within 1-2 minutes)

---

## Updating the Website

To update content:
1. Edit `index.html` directly in GitHub
2. Make your changes
3. Commit with a message
4. Wait 1-2 minutes for deployment

---

## Security & Privacy

- Your repository is **Public** (required for free GitHub Pages)
- The website content is visible to anyone with the URL
- GitHub doesn't charge for static site hosting
- Your website never expires as long as your account is active

---

## Support

**Need help?**
- GitHub Pages Help: https://docs.github.com/en/pages
- GitHub Community: https://github.community

Enjoy sharing Aadhyasri's birthday celebration! 🎀💕
