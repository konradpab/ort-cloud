# 🚀 Quick Start Guide - Publish in 5 Minutes

Want to publish your ORT Cloud visualization immediately? Follow these steps!

## ⚡ Fastest Path: Netlify Drop (2 minutes)

This is the absolute fastest way to get your site online.

### Steps:

1. **Download all files** from this package
2. **Open** [app.netlify.com/drop](https://app.netlify.com/drop) in your browser
3. **Drag the entire folder** onto the Netlify Drop zone
4. **Done!** Your site is live

You'll get a URL like: `https://amazing-name-123456.netlify.app`

### Optional: Custom Name

1. Click on the site name in Netlify
2. Go to "Site settings" → "Site details"
3. Click "Change site name"
4. Enter: `ort-cloud-yourname`
5. Your new URL: `https://ort-cloud-yourname.netlify.app`

---

## 🐙 Recommended Path: GitHub Pages (5 minutes)

Best for long-term hosting and version control.

### Prerequisites:
- GitHub account ([sign up here](https://github.com/join))
- Git installed ([download here](https://git-scm.com/downloads))

### Automated Setup:

```bash
# Navigate to the project folder
cd /path/to/ort-cloud

# Run the deployment script
./deploy.sh
```

The script will:
- ✅ Update files with your information
- ✅ Initialize git repository
- ✅ Guide you through GitHub setup
- ✅ Push your code
- ✅ Provide next steps

Your site will be live at:
```
https://YOUR-USERNAME.github.io/ort-cloud/
```

### Manual Setup:

If you prefer manual control:

```bash
# 1. Update your information in files
# Edit README.md, index.html, LICENSE with your details

# 2. Initialize git
git init
git add .
git commit -m "Initial commit: ORT Cloud"

# 3. Create repository on GitHub
# Go to: https://github.com/new
# Name it: ort-cloud
# Make it public

# 4. Push to GitHub
git remote add origin https://github.com/YOUR-USERNAME/ort-cloud.git
git branch -M main
git push -u origin main

# 5. Enable GitHub Pages
# Go to: Settings → Pages
# Source: main branch
# Save
```

Wait 2-5 minutes and visit:
```
https://YOUR-USERNAME.github.io/ort-cloud/
```

---

## 🎨 What to Customize Before Publishing

### Essential Updates:

1. **README.md**
   - Replace `[Your Name]` with your name
   - Replace `yourusername` with your GitHub username
   - Replace `your.email@example.com` with your email

2. **index.html**
   - Update GitHub link: `https://github.com/yourusername/ort-cloud`
   - Update email: `mailto:your.email@example.com`

3. **LICENSE**
   - Replace `[Your Name]` with your name

### Optional Enhancements:

4. **Add Social Preview Image**
   - Take a screenshot of your visualization (1200x630px)
   - Save as `preview.png` in root directory
   - Add to `<head>` in HTML files:
     ```html
     <meta property="og:image" content="https://your-site.com/preview.png">
     ```

5. **Add Analytics** (see DEPLOYMENT.md for details)

6. **Custom Domain** (see DEPLOYMENT.md for instructions)

---

## 📋 Post-Deployment Checklist

After your site is live:

- [ ] Test main page loads: `index.html`
- [ ] Test ORT Cloud visualization: `ort-cloud-systems.html`
- [ ] Test emotion wheel: `affective-ontology-explorer.html`
- [ ] Check all interactive features work
- [ ] Test on mobile device
- [ ] Test language switching
- [ ] Test pan/zoom/drag in graph

---

## 🌐 Share Your Work

Once live, share on:

### Twitter/X:
```
🌐 Just launched ORT Cloud - an interactive systems thinking 
visualization of emotions, values, and cognition across 6 languages!

✨ 37 nodes, 120+ relationships, force-directed physics

Check it out: [YOUR-URL]

#DataViz #SystemsThinking #OpenSource
```

### LinkedIn:
```
Excited to share my latest project: ORT Cloud

An interactive ontological visualization mapping emotions, values, 
cognitive frameworks, and linguistic variations across multiple 
system scales.

Perfect for researchers in psychology, linguistics, and systems science.

Try it: [YOUR-URL]
```

### Reddit:
- r/dataisbeautiful
- r/psychology  
- r/visualization
- r/webdev

---

## 🆘 Troubleshooting

### "Site not loading"
- Wait 5 minutes for DNS propagation
- Check if GitHub Pages is enabled
- Verify repository is public

### "Links broken"
- Make sure all HTML files are in root directory
- Check relative paths in links

### "Features not working"
- Open browser console (F12)
- Check for JavaScript errors
- Try different browser (Chrome recommended)

### "Need more help?"
- Read DEPLOYMENT.md for detailed guides
- Read ARCHITECTURE.md for technical details
- Open issue on GitHub

---

## 📚 Documentation Index

- **README.md** - Project overview and features
- **DEPLOYMENT.md** - Comprehensive deployment guide (7 methods)
- **ARCHITECTURE.md** - Technical architecture details
- **LICENSE** - MIT license
- **deploy.sh** - Automated deployment script

---

## ✨ Success Stories

After publishing, your visualization will be:

- 🌐 Accessible worldwide via HTTPS
- 📱 Mobile-friendly and responsive
- ⚡ Fast (served via CDN)
- 🔍 Indexed by search engines
- 🎯 Shareable with a clean URL

---

## 🎯 What's Next?

After publishing:

1. **Iterate**: Make improvements based on feedback
2. **Share**: Tell people about your work
3. **Extend**: Add new features (see ARCHITECTURE.md)
4. **Contribute**: Share your enhancements
5. **Research**: Use it in your academic work

---

## 💡 Pro Tips

1. **Test locally first**
   ```bash
   # Simple Python server
   python -m http.server 8000
   # Visit: http://localhost:8000
   ```

2. **Use git branches** for experimentation
   ```bash
   git checkout -b new-feature
   # Make changes
   git checkout main
   ```

3. **Monitor performance**
   - Use [PageSpeed Insights](https://pagespeed.web.dev)
   - Check [GTmetrix](https://gtmetrix.com)

4. **Collect feedback**
   - Add GitHub Issues for bug reports
   - Create Discussion board for ideas

---

## 🎉 You're Ready!

Choose your deployment method:
- **Fastest**: Netlify Drop (2 min)
- **Best**: GitHub Pages (5 min)
- **Professional**: Vercel/Cloudflare (5 min)

Then share your work and celebrate! 🎊

---

**Questions?** Check the full DEPLOYMENT.md or open an issue on GitHub.

**Good luck!** 🚀✨
