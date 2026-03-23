# CherryPick India — Redesigned Website

A complete modern redesign of [cherrypickindia.in](https://www.cherrypickindia.in/) — built as a single, self-contained `index.html` file with no dependencies.

---

## 🚀 How to Run Locally

Just open `index.html` in any browser:

```bash
# Option 1 – Double-click the file in your file manager

# Option 2 – Serve with Python (recommended to avoid CORS on fonts)
python3 -m http.server 3000
# Then open http://localhost:3000
```

---

## ☁️ How to Deploy on Vercel

### Method A — Drag & Drop (Easiest)
1. Go to [vercel.com](https://vercel.com) and log in
2. Click **"Add New Project"**
3. Drag the entire `cherrypick/` folder into the upload zone
4. Click **Deploy**
5. Done! You'll get a live URL like `https://cherrypick-xyz.vercel.app`

### Method B — Vercel CLI
```bash
# Install Vercel CLI (one-time)
npm install -g vercel

# From inside the cherrypick/ folder:
cd cherrypick
vercel

# Follow the prompts:
# → Set up and deploy? YES
# → Which scope? (your account)
# → Link to existing project? NO
# → Project name: cherrypick-india (or anything)
# → In which directory is your code? ./
# → Want to override settings? NO
```

### Method C — GitHub + Vercel (Best for sharing)
1. Create a new GitHub repo and push this folder
2. In Vercel, click **"Import Git Repository"**
3. Connect your GitHub account and select the repo
4. Click **Deploy** — Vercel auto-deploys on every push!

---

## ✨ Features Built

| Feature | Status |
|---|---|
| Modern luxury redesign | ✅ |
| Mobile-first responsive | ✅ |
| Auto-playing hero slider (3 slides) | ✅ |
| Category grid (Amazon-style) | ✅ |
| 8 product cards with images | ✅ |
| My List / Wishlist panel | ✅ |
| Persistent list (localStorage) | ✅ |
| Enquire via WhatsApp (dynamic message) | ✅ |
| Add/remove from list with toast notifications | ✅ |
| Testimonials carousel (with swipe) | ✅ |
| Instagram-style photo grid | ✅ |
| Sticky header with scroll shrink | ✅ |
| Desktop dropdown navigation | ✅ |
| Mobile hamburger menu + submenus | ✅ |
| Search bar with keyboard support | ✅ |
| Scroll reveal animations | ✅ |
| Floating WhatsApp button | ✅ |
| Scroll-to-top button | ✅ |
| Full SEO-ready metadata | ✅ |
| All links to original site preserved | ✅ |

---

## 📱 WhatsApp Enquiry Format

When a user clicks **"Enquire via WhatsApp"**, the message sent is:

```
Hi, I want to enquire about
Item 1) Half Moon Dining Table
Item 2) Brooklyn Leather Sofa
Item 3) Casa Blue Easy Chair
```

The phone number used is: **+91 9108953820**

---

## 🎨 Design System

| Token | Value |
|---|---|
| Primary Red | `#C41E2A` |
| Warm Cream | `#F7F3EE` |
| Dark | `#1C1917` |
| Gold Accent | `#B8943F` |
| Heading Font | Cormorant Garamond (serif) |
| Body Font | Jost (sans-serif) |
