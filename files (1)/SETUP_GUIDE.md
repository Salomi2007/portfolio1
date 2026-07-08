# 🚀 Salomi J Portfolio — Setup & Deployment Guide

## 📋 What You Have

Your complete, professional, dark neural-themed portfolio with:
- ✅ Modern, responsive design (mobile-first)
- ✅ Dark neural theme (black + violet + teal accents)
- ✅ All resume data integrated
- ✅ 4 certifications displayed
- ✅ 2 projects showcased
- ✅ Student mentor role highlighted
- ✅ Smooth animations & interactions
- ✅ SEO-friendly meta tags
- ✅ Contact form ready for backend
- ✅ Social links to LinkedIn, GitHub, Email

---

## 🛠️ Quick Setup (Local Testing)

### Option 1: Open Directly in Browser
1. **Save the file**: Download `index.html` to your computer
2. **Open it**: Double-click `index.html` → opens in your default browser
3. **Test**: All features work immediately (no server needed)

### Option 2: Use a Local Server (Better for Testing)
**If you have Python installed:**
```bash
cd /path/to/portfolio/folder
python -m http.server 8000
```
Then visit: `http://localhost:8000`

**If you have Node.js installed:**
```bash
npx http-server
```
Then visit the URL shown (usually `http://localhost:8080`)

---

## 🎨 Customization Guide

### Update Personal Links
Find and replace these in `index.html`:

```html
<!-- Email -->
salomi.j2024aids@sece.ac.in → your-email@domain.com

<!-- Phone -->
+919500876403 → your-phone-number

<!-- LinkedIn -->
https://linkedin.com/in/salomi-j → your-linkedin-url

<!-- GitHub -->
https://github.com/salomi-j → your-github-url

<!-- Navigation CTA Button -->
href="#contact" → keep as is (scrolls to contact)
```

### Add GitHub & Demo Links to Projects
In the "PROJECTS" section, replace `#` with actual links:

```html
<a href="https://github.com/your-repo" target="_blank" class="project-link" title="GitHub">
  <i class="fab fa-github"></i>
</a>
<a href="https://your-project-demo.com" target="_blank" class="project-link" title="Live Demo">
  <i class="fas fa-external-link-alt"></i>
</a>
```

### Add Your Resume PDF
Replace the resume button action:

```html
<a href="path/to/your/resume.pdf" class="btn-secondary" download>
  <i class="fas fa-download"></i> Resume
</a>
```
Or upload to Google Drive and use the shareable link:
```html
<a href="https://drive.google.com/uc?export=download&id=YOUR_FILE_ID" class="btn-secondary" download>
  <i class="fas fa-download"></i> Resume
</a>
```

### Add More Projects
Duplicate this block in the PROJECTS section:

```html
<div class="project-card">
  <div class="project-header">
    <div class="project-icon"><i class="fas fa-[icon]"></i></div>
    <div class="project-links">
      <a href="#" class="project-link" title="GitHub"><i class="fab fa-github"></i></a>
      <a href="#" class="project-link" title="Live Demo"><i class="fas fa-external-link-alt"></i></a>
    </div>
  </div>
  <div class="project-date">MMM YYYY</div>
  <div class="project-title">Your Project Title</div>
  <div class="project-desc">
    Your project description here...
  </div>
  <div class="project-techs">
    <span class="project-tech">Tech1</span>
    <span class="project-tech">Tech2</span>
  </div>
</div>
```

### Update Skills Percentages
In the SKILLS section, modify the `data-width` attribute:

```html
<div class="skill-bar-fill" data-width="85"></div>  <!-- Change 85 to your %-->
```

---

## 📧 Enable Contact Form

Currently the contact form shows an alert. To make it functional, choose one:

### Option A: Formspree (Free & Easy)
1. Go to **formspree.io** → Sign up free
2. Create a new form → Get your form endpoint
3. Replace the form in the HTML:

```html
<form action="https://formspree.io/f/YOUR_FORM_ID" method="POST" class="contact-form">
  <div class="form-group">
    <label class="form-label">Your name</label>
    <input type="text" name="name" class="form-input" placeholder="e.g. Priya Sharma" required>
  </div>
  <div class="form-group">
    <label class="form-label">Email address</label>
    <input type="email" name="email" class="form-input" placeholder="you@example.com" required>
  </div>
  <div class="form-group">
    <label class="form-label">Message</label>
    <textarea name="message" class="form-input" placeholder="Tell me about the opportunity..." required></textarea>
  </div>
  <button type="submit" class="btn-primary" style="width:100%;justify-content:center;">
    <i class="fas fa-paper-plane"></i> Send Message
  </button>
</form>
```

### Option B: EmailJS (JavaScript-based)
1. Go to **emailjs.com** → Sign up free
2. Add these before closing `</head>` tag:

```html
<script type="text/javascript" src="https://cdn.jsdelivr.net/npm/@emailjs/browser@3/dist/index.min.js"></script>
<script type="text/javascript">
  emailjs.init('YOUR_PUBLIC_KEY');
</script>
```

3. Replace the form `onclick` with:
```html
<button class="btn-primary" style="width:100%;justify-content:center;" onclick="sendEmail()">
  <i class="fas fa-paper-plane"></i> Send Message
</button>
```

Then add this JavaScript:
```javascript
function sendEmail() {
  const name = document.querySelector('input[placeholder="e.g. Priya Sharma"]').value;
  const email = document.querySelector('input[placeholder="you@example.com"]').value;
  const message = document.querySelector('textarea').value;
  
  emailjs.send('YOUR_SERVICE_ID', 'YOUR_TEMPLATE_ID', {
    from_name: name,
    from_email: email,
    message: message
  }).then(() => alert('Message sent! I\'ll get back to you soon.'));
}
```

---

## 🌐 Deployment Options

### ⭐ Option 1: Vercel (Recommended - Free, Fast, Easy)

1. **Create a GitHub repo:**
   ```bash
   git init
   git add .
   git commit -m "Initial portfolio"
   git remote add origin https://github.com/YOUR_USERNAME/salomi-portfolio.git
   git push -u origin main
   ```

2. **Deploy to Vercel:**
   - Go to **vercel.com** → Sign in with GitHub
   - Click "Add New" → "Project"
   - Select your repository
   - Click "Deploy"
   - Your site goes live at `salomi-portfolio.vercel.app`

3. **Custom Domain (Optional):**
   - Buy domain from Namecheap/GoDaddy (~$2-10/year)
   - In Vercel settings → "Domains"
   - Add your custom domain
   - Update DNS records (Vercel shows instructions)

**Pros:** Free tier, super fast, auto-deploys on GitHub push, CDN included
**Time:** 5 minutes

---

### Option 2: Netlify (Free, Very Easy)

1. **Drag & Drop Deploy:**
   - Go to **netlify.com** → Sign up free
   - Drag your `index.html` into the drop zone
   - Gets a free `.netlify.app` domain instantly

2. **Or connect GitHub:**
   - Push to GitHub
   - In Netlify, connect your repo
   - Auto-deploys on every push

**Pros:** Extremely beginner-friendly, free form submissions with Formspree integration
**Time:** 2 minutes

---

### Option 3: GitHub Pages (Free)

1. **Create a repo:**
   ```bash
   git init
   git add index.html
   git commit -m "Initial portfolio"
   git remote add origin https://github.com/YOUR_USERNAME/YOUR_USERNAME.github.io.git
   git push -u origin main
   ```

2. **Enable GitHub Pages:**
   - Go to repo → Settings → Pages
   - Select "main" branch → Save
   - Your site is live at `https://YOUR_USERNAME.github.io`

**Pros:** Completely free, no external service needed
**Cons:** Slower than Vercel/Netlify

---

### Option 4: Traditional Web Hosting (~$3-5/month)

If you want a custom `.com` domain:

1. **Buy hosting + domain:**
   - **Bluehost** / **Hostinger** / **SiteGround**
   - Usually bundles domain + hosting for $2-5/month
   - They'll give you cPanel access

2. **Upload your file:**
   - Use FTP client (FileZilla) or cPanel file manager
   - Upload `index.html` to the root folder
   - Visit your domain

**Pros:** You own the domain, full control
**Cons:** Needs more setup, slight cost

---

## 📱 Testing Checklist

Before deploying, test:

- ✅ All links work (try clicking everything)
- ✅ Mobile view looks good (resize browser to 375px width)
- ✅ Navigation scroll works smoothly
- ✅ Dark theme contrast is readable
- ✅ Contact form doesn't error (after Formspree setup)
- ✅ Social links open in new tabs
- ✅ Page loads fast (should be < 1 second)
- ✅ No console errors (F12 → Console tab)

---

## 🎯 Next Steps

### Immediate (Today)
1. Customize all email/phone/social links
2. Add resume PDF
3. Update project links to real GitHub repos
4. Test everything locally

### Soon (This Week)
1. Deploy to Vercel or Netlify (takes 5 min)
2. Connect contact form to Formspree
3. Share the live link with recruiters

### Optional Enhancements
- Add more projects as you build them
- Write detailed project descriptions
- Add screenshots/GIFs to projects
- Create blog section if interested
- Add testimonials from mentees
- Integrate analytics (Google Analytics free)

---

## 🚨 Common Issues & Fixes

### "Portfolio looks broken on mobile"
- **Fix:** Clear browser cache (Ctrl+Shift+Del) then reload
- The CSS is fully responsive; may be cached old version

### "Contact form not working"
- **Fix:** Formspree setup is required (see above)
- Without it, it only shows an alert

### "Links not opening"
- **Fix:** Make sure you replaced `#` with real URLs
- Test in incognito mode (avoid extension interference)

### "Page takes too long to load"
- **Fix:** Usually cached in browser
- Try hard refresh: `Ctrl+Shift+R` (Windows) or `Cmd+Shift+R` (Mac)

### "Want dark/light mode toggle"
- Contact me and I can add that! It requires a bit of JavaScript logic

---

## 📊 SEO Tips

Your portfolio already has:
- ✅ Proper meta tags
- ✅ Clear headings hierarchy
- ✅ Mobile-responsive design
- ✅ Fast loading speed
- ✅ Alt text on images (add for yours)

**To improve further:**
1. Add alt text to any images
2. Submit to Google Search Console (free)
3. Ensure all external links have title attributes
4. Update meta description if you change tagline

---

## 💡 Pro Tips for Recruiters

Your portfolio will stand out if you:

1. **Keep it updated** — Add new projects/certifications within 1 month
2. **Add project details** — Include GitHub links and live demos
3. **Show personality** — Let your writing voice shine through
4. **Use real examples** — Don't be vague; be specific about impact
5. **Optimise for mobile** — Recruiters often review on phones

---

## 📞 Need Help?

If you run into issues:
1. Check the "Common Issues" section above
2. Try clearing browser cache
3. Test in a different browser
4. Check browser console for errors (F12)

---

**Your portfolio is production-ready!** 🎉

Deploy it today, share with recruiters, and start getting opportunities.

Good luck! 🚀

---

*Portfolio built with ❤️ — Dark Neural Theme, AI-Optimized Design, Recruiter-Ready*
