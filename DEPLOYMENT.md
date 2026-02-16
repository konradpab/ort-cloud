# ORT Cloud Deployment Guide

Complete step-by-step instructions for publishing your ORT Cloud visualization.

## 📋 Pre-Deployment Checklist

- [ ] Test all HTML files locally
- [ ] Verify all links work
- [ ] Update personal information (GitHub username, email)
- [ ] Review README.md content
- [ ] Ensure all images/assets are included
- [ ] Test on multiple browsers
- [ ] Test on mobile devices

## 🚀 Deployment Options

### Option 1: GitHub Pages (Recommended for Personal Projects)

**Advantages**: Free, automatic SSL, custom domain support, version control

#### Step 1: Create GitHub Repository

```bash
# Navigate to your project folder
cd /path/to/ort-cloud

# Initialize git repository
git init

# Create .gitignore
echo "node_modules/
.DS_Store
*.log" > .gitignore

# Add all files
git add .

# Initial commit
git commit -m "Initial commit: ORT Cloud System"
```

#### Step 2: Push to GitHub

```bash
# Create new repository on GitHub.com first, then:
git remote add origin https://github.com/YOUR-USERNAME/ort-cloud.git
git branch -M main
git push -u origin main
```

#### Step 3: Enable GitHub Pages

1. Go to repository Settings
2. Click "Pages" in left sidebar
3. Under "Source", select "main" branch
4. Click "Save"
5. Site will be live at: `https://YOUR-USERNAME.github.io/ort-cloud/`

#### Step 4: Custom Domain (Optional)

1. Buy domain (e.g., from Namecheap, Google Domains)
2. Add CNAME file to repository:
   ```bash
   echo "ort-cloud.yourdomain.com" > CNAME
   git add CNAME
   git commit -m "Add custom domain"
   git push
   ```
3. Configure DNS:
   - Add CNAME record: `ort-cloud` → `YOUR-USERNAME.github.io`
4. In GitHub Pages settings, add custom domain
5. Enable "Enforce HTTPS"

**Time to Deploy**: 5-10 minutes  
**Cost**: Free (domain optional ~$10/year)

---

### Option 2: Netlify (Best for Fast Deployment)

**Advantages**: Drag-and-drop deployment, instant preview, automatic builds

#### Method A: Drag and Drop

1. Go to [app.netlify.com/drop](https://app.netlify.com/drop)
2. Drag your project folder onto the page
3. Site deploys instantly!
4. Get URL like: `https://random-name-123456.netlify.app`
5. Rename in Site Settings → Site details → Change site name

#### Method B: Git Integration

1. Push code to GitHub (see Option 1, Steps 1-2)
2. Go to [app.netlify.com](https://app.netlify.com)
3. Click "Add new site" → "Import an existing project"
4. Connect to GitHub
5. Select your repository
6. Build settings:
   - Build command: (leave empty)
   - Publish directory: `/`
7. Click "Deploy site"

#### Custom Domain on Netlify

1. Go to Site settings → Domain management
2. Click "Add custom domain"
3. Follow DNS configuration instructions
4. Netlify provides automatic SSL

**Time to Deploy**: 2-5 minutes  
**Cost**: Free tier includes SSL and CDN

---

### Option 3: Vercel (Best for Professional Projects)

**Advantages**: Lightning fast, excellent DX, preview deployments

#### Installation

```bash
# Install Vercel CLI
npm install -g vercel

# Or using yarn
yarn global add vercel
```

#### Deploy

```bash
# Navigate to project
cd /path/to/ort-cloud

# Deploy
vercel

# Follow prompts:
# - Set up and deploy? Y
# - Which scope? Your account
# - Link to existing project? N
# - Project name? ort-cloud
# - Directory? ./
# - Override settings? N
```

#### Production Deployment

```bash
vercel --prod
```

#### Custom Domain

1. Go to [vercel.com/dashboard](https://vercel.com/dashboard)
2. Select your project
3. Go to Settings → Domains
4. Add your domain
5. Configure DNS as instructed
6. Vercel handles SSL automatically

**Time to Deploy**: 2-3 minutes  
**Cost**: Free for personal projects

---

### Option 4: Cloudflare Pages (Best for Performance)

**Advantages**: Free unlimited bandwidth, global CDN, DDoS protection

#### Via Dashboard

1. Push code to GitHub
2. Go to [dash.cloudflare.com](https://dash.cloudflare.com)
3. Pages → Create a project
4. Connect GitHub account
5. Select repository
6. Build settings:
   - Framework preset: None
   - Build command: (leave empty)
   - Build output directory: `/`
7. Click "Save and Deploy"

#### Via Wrangler CLI

```bash
# Install Wrangler
npm install -g wrangler

# Login
wrangler login

# Deploy
wrangler pages publish . --project-name=ort-cloud
```

#### Custom Domain

1. In Cloudflare Pages, go to Custom domains
2. Click "Set up a custom domain"
3. Enter your domain
4. Follow DNS instructions
5. SSL is automatic

**Time to Deploy**: 3-5 minutes  
**Cost**: Free with unlimited bandwidth

---

### Option 5: Firebase Hosting (Best for Google Ecosystem)

**Advantages**: Integration with Firebase services, global CDN

#### Setup

```bash
# Install Firebase CLI
npm install -g firebase-tools

# Login
firebase login

# Initialize
firebase init hosting

# Select options:
# - Use existing project or create new
# - Public directory: .
# - Single-page app: No
# - Set up automatic builds: No
```

#### Deploy

```bash
firebase deploy --only hosting
```

#### Custom Domain

1. Go to Firebase Console → Hosting
2. Click "Add custom domain"
3. Follow DNS verification steps
4. SSL certificate issued automatically

**Time to Deploy**: 5-10 minutes  
**Cost**: Free tier includes 10GB storage, 360MB/day transfer

---

### Option 6: AWS S3 + CloudFront (Enterprise Grade)

**Advantages**: Highly scalable, full AWS integration

#### Setup S3 Bucket

```bash
# Install AWS CLI
pip install awscli

# Configure
aws configure

# Create bucket
aws s3 mb s3://ort-cloud-yourname

# Enable static website hosting
aws s3 website s3://ort-cloud-yourname --index-document index.html
```

#### Upload Files

```bash
# Upload
aws s3 sync . s3://ort-cloud-yourname --acl public-read

# Set cache control
aws s3 sync . s3://ort-cloud-yourname --acl public-read \
  --cache-control max-age=31536000
```

#### Configure CloudFront (Optional but Recommended)

1. Go to CloudFront console
2. Create distribution
3. Origin: Your S3 bucket
4. Default root object: `index.html`
5. SSL certificate: Request from ACM
6. Deploy

**Time to Deploy**: 15-30 minutes  
**Cost**: ~$0.50/month for small traffic

---

### Option 7: Self-Hosted (VPS)

**Advantages**: Full control, no platform limits

#### Using Nginx on Ubuntu

```bash
# SSH into your server
ssh user@your-server.com

# Install Nginx
sudo apt update
sudo apt install nginx

# Create directory
sudo mkdir -p /var/www/ort-cloud

# Upload files (from local machine)
scp -r ./* user@your-server.com:/var/www/ort-cloud/

# Configure Nginx
sudo nano /etc/nginx/sites-available/ort-cloud

# Add configuration:
server {
    listen 80;
    server_name ort-cloud.yourdomain.com;
    root /var/www/ort-cloud;
    index index.html;
    
    location / {
        try_files $uri $uri/ =404;
    }
}

# Enable site
sudo ln -s /etc/nginx/sites-available/ort-cloud /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx

# Install SSL with Let's Encrypt
sudo apt install certbot python3-certbot-nginx
sudo certbot --nginx -d ort-cloud.yourdomain.com
```

**Time to Deploy**: 20-40 minutes  
**Cost**: $5-20/month for VPS

---

## 🔧 Post-Deployment Tasks

### 1. Test Your Site

```bash
# Check all pages load
curl -I https://your-site.com
curl -I https://your-site.com/ort-cloud-systems.html

# Test mobile
# Use Chrome DevTools or BrowserStack

# Check performance
# Use Google PageSpeed Insights
```

### 2. Setup Analytics (Optional)

#### Google Analytics

Add to `<head>` in all HTML files:

```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>
```

#### Plausible (Privacy-Friendly)

```html
<script defer data-domain="your-site.com" 
  src="https://plausible.io/js/script.js"></script>
```

### 3. SEO Optimization

Add to `<head>`:

```html
<!-- Open Graph -->
<meta property="og:title" content="ORT Cloud: Ontological Relational Taxonomy">
<meta property="og:description" content="Interactive visualization of cross-lingual affective ontology">
<meta property="og:image" content="https://your-site.com/preview.png">
<meta property="og:url" content="https://your-site.com">
<meta property="og:type" content="website">

<!-- Twitter Card -->
<meta name="twitter:card" content="summary_large_image">
<meta name="twitter:title" content="ORT Cloud: Ontological Relational Taxonomy">
<meta name="twitter:description" content="Interactive visualization of cross-lingual affective ontology">
<meta name="twitter:image" content="https://your-site.com/preview.png">

<!-- Favicon -->
<link rel="icon" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><text y='.9em' font-size='90'>🌐</text></svg>">
```

### 4. Create Preview Image

Generate a screenshot of your visualization for social sharing:
- Resolution: 1200x630px
- Format: PNG or JPG
- Save as `preview.png` in root directory

### 5. Submit to Search Engines

```bash
# Create sitemap.xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://your-site.com/</loc>
    <lastmod>2025-02-16</lastmod>
    <priority>1.0</priority>
  </url>
  <url>
    <loc>https://your-site.com/ort-cloud-systems.html</loc>
    <lastmod>2025-02-16</lastmod>
    <priority>0.9</priority>
  </url>
  <url>
    <loc>https://your-site.com/affective-ontology-explorer.html</loc>
    <lastmod>2025-02-16</lastmod>
    <priority>0.9</priority>
  </url>
</urlset>
```

Submit sitemap:
- [Google Search Console](https://search.google.com/search-console)
- [Bing Webmaster Tools](https://www.bing.com/webmasters)

---

## 📢 Promotion

### 1. Social Media

**Twitter/X**:
```
🌐 Just launched ORT Cloud - an interactive visualization of cross-lingual affective ontology with systems thinking overlay!

✨ Features:
• 37 concept nodes across 5 layers
• 120+ relationships
• 6 languages
• Force-directed physics

Try it: [your-link]

#DataViz #SystemsThinking #AffectiveScience
```

**LinkedIn**:
```
Excited to share ORT Cloud - a comprehensive ontological visualization tool I've been working on.

It maps emotions, values, cognitive frameworks, and linguistic variations across multiple system scales, perfect for researchers in psychology, linguistics, and systems science.

Key features:
- Interactive force-directed graph
- Multi-layer ontology (emotions, values, cognition, systems, linguistics)
- Cross-lingual support for 6 languages
- 120+ relationship mappings

Perfect for: emotion research, semantic analysis, systems thinking education

Check it out: [your-link]
```

### 2. Academic Communities

Post to:
- [r/dataisbeautiful](https://reddit.com/r/dataisbeautiful)
- [r/psychology](https://reddit.com/r/psychology)
- [r/linguistics](https://reddit.com/r/linguistics)
- [r/systemsthinking](https://reddit.com/r/systemsthinking)

### 3. Show HN (Hacker News)

Title: "ORT Cloud: Interactive ontology for emotions, values, and cognition"
URL: Your deployed site

### 4. Product Hunt (Optional)

Create listing with:
- Screenshots
- Video demo
- Clear description
- Link to GitHub

---

## 🔄 Continuous Deployment

### GitHub Actions (Auto-deploy on push)

Create `.github/workflows/deploy.yml`:

```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches: [ main ]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      
      - name: Deploy to GitHub Pages
        uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./
```

Now every push to `main` automatically deploys!

---

## 📊 Monitoring

### Uptime Monitoring

Free services:
- [UptimeRobot](https://uptimerobot.com) - Free, checks every 5 min
- [Pingdom](https://pingdom.com) - 1 free site
- [StatusCake](https://statuscake.com) - Free tier

### Performance Monitoring

- [Google PageSpeed Insights](https://pagespeed.web.dev)
- [WebPageTest](https://webpagetest.org)
- [GTmetrix](https://gtmetrix.com)

---

## 🆘 Troubleshooting

### Site Not Loading
- Check DNS propagation: https://whatsmydns.net
- Verify HTTPS certificate
- Check browser console for errors

### Slow Performance
- Enable CDN (Cloudflare)
- Compress images
- Minimize CSS/JS
- Enable browser caching

### Mobile Issues
- Test on real devices
- Use Chrome DevTools device emulation
- Check viewport meta tag

---

## ✅ Success Checklist

- [ ] Site accessible via HTTPS
- [ ] All pages load correctly
- [ ] Mobile responsive
- [ ] SEO meta tags added
- [ ] Analytics configured
- [ ] Sitemap submitted
- [ ] Shared on social media
- [ ] README updated with live URL

---

**Need Help?** Open an issue on GitHub or contact [your-email]

**Live Examples**:
- GitHub Pages: `https://username.github.io/ort-cloud/`
- Netlify: `https://ort-cloud.netlify.app`
- Vercel: `https://ort-cloud.vercel.app`
