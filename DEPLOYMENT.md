# SecureBank Pro - Deployment Guide

## GitHub Upload Instructions

### Step 1: Create a GitHub Repository
1. Go to https://github.com/new
2. Create a new repository named `secure-bank-pro`
3. **Do NOT initialize with README, .gitignore, or license** (we already have these)
4. Click **Create repository**

### Step 2: Add Remote and Push
Copy the commands from GitHub after creating the repo and run them:

```bash
cd "/Users/chukwukagreatugbome/Secure Bank fullstack 1/secure2"

# Add GitHub remote (replace YOUR_USERNAME with your GitHub username)
git remote add origin https://github.com/YOUR_USERNAME/secure-bank-pro.git

# Rename branch to main (optional but recommended)
git branch -m master main

# Push to GitHub
git push -u origin main
```

### Step 3: Verify Upload
- Go to your GitHub repository URL
- You should see `index.html`, `package.json`, and `.gitignore`

---

## Firebase Hosting Deployment

### Step 1: Install Firebase CLI
```bash
npm install -g firebase-tools
```

### Step 2: Login to Firebase
```bash
firebase login
```
This will open a browser window - sign in with your Google account.

### Step 3: Initialize Firebase Hosting
```bash
cd "/Users/chukwukagreatugbome/Secure Bank fullstack 1/secure2"
firebase init hosting
```

When prompted:
- **Select project:** Choose `bank-916ab`
- **What do you want to use as your public directory?** Type: `./` (current directory)
- **Configure as single-page app?** Answer: `No`
- **Set up automatic builds and deploys?** Answer: `No`

### Step 4: Deploy to Firebase Hosting
```bash
firebase deploy --only hosting
```

After deployment, you'll get a URL like: `https://bank-916ab.web.app`

---

## Summary

✅ **GitHub:** Code backed up and version controlled  
✅ **Firebase Hosting:** App accessible via web URL  
✅ **Firebase Firestore:** Data stored in cloud database  
✅ **Offline Mode:** App works without internet (uses localStorage)

---

## Local Development

To test locally:
```bash
cd "/Users/chukwukagreatugbome/Secure Bank fullstack 1/secure2"

# Simple HTTP server (Python 3)
python3 -m http.server 8000

# Or with Node
npx http-server
```

Then visit: `http://localhost:8000`
