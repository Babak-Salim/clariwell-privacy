# 🚀 GitHub Setup Instructions

Everything is ready! Follow these steps to create your GitHub repository and enable Pages.

---

## ✅ What's Already Done:

- ✅ Privacy policy created (`index.html`)
- ✅ README.md added
- ✅ Git repository initialized
- ✅ First commit made
- ✅ Files ready to push

---

## 📋 Step-by-Step: Create GitHub Repository

### Step 1: Create Repository on GitHub

1. **Open your browser and go to:**
   ```
   https://github.com/new
   ```

2. **Fill in the form:**
   - **Repository name:** `clariwell-privacy`
   - **Description:** `Privacy Policy for ClariWell Health App`
   - **Visibility:** Select **Public** (required for free GitHub Pages)
   - **❌ DO NOT check** "Add a README file"
   - **❌ DO NOT add** .gitignore or license (we already have files)

3. **Click the green "Create repository" button**

---

### Step 2: Push Your Code to GitHub

After creating the repository, GitHub will show you commands. **IGNORE THOSE** and use these instead:

1. **Open Terminal** (if not already open)

2. **Navigate to the directory:**
   ```bash
   cd ~/Desktop/clariwell-privacy
   ```

3. **Add your GitHub repository as remote:**

   **Replace `YOUR_USERNAME` with your actual GitHub username** (probably `babaksalim` or similar):

   ```bash
   git remote add origin https://github.com/YOUR_USERNAME/clariwell-privacy.git
   ```

   Example:
   ```bash
   git remote add origin https://github.com/babaksalim/clariwell-privacy.git
   ```

4. **Rename branch to main (if needed):**
   ```bash
   git branch -M main
   ```

5. **Push to GitHub:**
   ```bash
   git push -u origin main
   ```

6. **If asked for credentials:**
   - **Username:** Your GitHub username
   - **Password:** Use a **Personal Access Token** (not your password)

   **Don't have a token?** Create one:
   - Go to: https://github.com/settings/tokens
   - Click "Generate new token (classic)"
   - Give it a name: "ClariWell Privacy"
   - Select scopes: ✅ **repo** (full control)
   - Click "Generate token"
   - **Copy the token immediately** (you won't see it again)
   - Use this as your password

---

### Step 3: Enable GitHub Pages

1. **Go to your repository:**
   ```
   https://github.com/YOUR_USERNAME/clariwell-privacy
   ```

2. **Click "Settings"** (top right, gear icon)

3. **In the left sidebar, scroll down and click "Pages"**

4. **Under "Source" section:**
   - **Branch:** Select `main` from dropdown
   - **Folder:** Select `/ (root)` from dropdown
   - **Click "Save"**

5. **Wait 2-3 minutes** for deployment

6. **Refresh the page** - you should see:
   ```
   Your site is live at https://YOUR_USERNAME.github.io/clariwell-privacy/
   ```

---

### Step 4: Verify Your Privacy Policy

1. **Click the link** or visit:
   ```
   https://YOUR_USERNAME.github.io/clariwell-privacy/
   ```

2. **Check that:**
   - ✅ Privacy policy loads correctly
   - ✅ All sections are visible
   - ✅ Design looks good on desktop
   - ✅ Test on mobile (responsive design)

---

### Step 5: Copy URL for App Store Connect

Your privacy policy URL is:
```
https://YOUR_USERNAME.github.io/clariwell-privacy/
```

**Example:**
```
https://babaksalim.github.io/clariwell-privacy/
```

**Copy this URL** - you'll paste it in App Store Connect!

---

## 🎯 Next Steps After GitHub Setup

1. ✅ **Privacy policy is live on GitHub Pages**
2. ➡️ **Go to App Store Connect:**
   - URL: https://appstoreconnect.apple.com
   - Create your ClariWell app (if not done)
   - App Information → Privacy Policy URL
   - Paste your GitHub Pages URL
   - Click Save

3. ➡️ **Continue with:** `APP_STORE_CONNECT_SETUP_GUIDE.md`

---

## 🆘 Troubleshooting

### "Permission denied" when pushing
**Solution:** You need a Personal Access Token:
1. Go to: https://github.com/settings/tokens
2. Generate new token with `repo` scope
3. Use token as password when pushing

### "Repository not found"
**Solution:**
- Make sure you created the repository on GitHub first
- Check the remote URL: `git remote -v`
- Update if needed: `git remote set-url origin https://github.com/YOUR_USERNAME/clariwell-privacy.git`

### "404 - Page Not Found" after enabling Pages
**Solution:**
- Wait 5-10 minutes for initial deployment
- Make sure file is named `index.html` (not `privacy-policy.html`)
- Check repository is Public (not Private)
- Hard refresh browser: Cmd+Shift+R

### GitHub Pages not showing in Settings
**Solution:**
- Make sure repository is Public
- Verify you have at least one commit
- Try different branch (main vs master)

---

## 📁 Your Repository Contents

```
clariwell-privacy/
├── index.html          (Privacy policy - the main file)
├── README.md           (Repository description)
└── SETUP_INSTRUCTIONS.md (This file)
```

---

## ✅ Quick Checklist

- [ ] Opened https://github.com/new
- [ ] Created `clariwell-privacy` repository (Public)
- [ ] Ran: `git remote add origin https://github.com/USERNAME/clariwell-privacy.git`
- [ ] Ran: `git push -u origin main`
- [ ] Entered GitHub username and token
- [ ] Went to Settings → Pages
- [ ] Enabled Pages (main branch, root folder)
- [ ] Waited 2-5 minutes
- [ ] Visited https://USERNAME.github.io/clariwell-privacy/
- [ ] Privacy policy loads successfully!
- [ ] Copied URL for App Store Connect

---

## 🎉 When You're Done

Your privacy policy will be live at:
```
https://YOUR_USERNAME.github.io/clariwell-privacy/
```

**This is the URL you'll use in App Store Connect!**

---

**Need help?** Contact: b.salim@me.com

**Estimated time:** 10 minutes

Good luck! 🚀
