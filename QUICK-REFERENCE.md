# Quick Reference - Assets Needed

## 📸 Images to Create

### Portfolio Screenshots (600x400px, JPG format)
Place all in: `assets/images/`

- [ ] plumbing-website.jpg
- [ ] salon-website.jpg
- [ ] coaching-website.jpg
- [ ] restaurant-website.jpg
- [ ] electrician-website.jpg
- [ ] fitness-website.jpg
- [ ] realestate-website.jpg
- [ ] bakery-website.jpg

**Tip**: Use browser screenshots of actual websites or create mockups in Figma/Canva

---

### Brand Assets
Place all in: `assets/images/`

- [ ] logo.png (200x60px recommended, transparent background)
- [ ] favicon.ico (32x32px)
- [ ] apple-touch-icon.png (180x180px)

**Tip**: Use Canva, Figma, or hire on Fiverr for logo design

---

### Social Media Images - Homepage (1200x630px for OG, 1200x600px for Twitter)
Place all in: `assets/images/`

- [ ] og-image.jpg (1200x630px) - For Facebook, LinkedIn shares
- [ ] twitter-image.jpg (1200x600px) - For Twitter shares

---

### Social Media Images - Other Pages (1200x630px for OG, 1200x600px for Twitter)
Place all in: `assets/images/`

- [ ] og-pricing.jpg + twitter-pricing.jpg
- [ ] og-portfolio.jpg + twitter-portfolio.jpg
- [ ] og-faq.jpg + twitter-faq.jpg
- [ ] og-small-businesses.jpg + twitter-small-businesses.jpg
- [ ] og-unlimited-updates.jpg + twitter-unlimited-updates.jpg

**Tip**: Create one template design and duplicate with different text for each page

---

## 🔧 Configuration Updates Needed

### Google Analytics
**What to update**: Replace `G-XXXXXXXXXX` with your actual GA4 tracking ID

**Files to update**:
- index.html (line ~5)
- pricing.html (line ~5)
- portfolio.html (line ~5)
- faq.html (line ~5)
- small-businesses.html (line ~5)
- unlimited-updates.html (line ~5)

**How to get it**: 
1. Go to https://analytics.google.com
2. Create property → Get tracking ID
3. Copy the ID (format: G-XXXXXXXXXX)

---

### Form Backend
**What to update**: script.js line 62

**Current code**:
```javascript
// TODO: Replace with actual form endpoint
// Example: await fetch('YOUR_FORM_ENDPOINT', { method: 'POST', body: formData });
```

**Options**:
1. **FormSpree** (easiest): https://formspree.io
   ```javascript
   await fetch('https://formspree.io/f/YOUR_FORM_ID', {
     method: 'POST',
     body: formData,
     headers: { 'Accept': 'application/json' }
   });
   ```

2. **Netlify Forms** (if hosting on Netlify): Add `netlify` attribute to form
   
3. **EmailJS** (free tier available): https://www.emailjs.com

---

### Contact Information
**What to update**: Replace `hello@websitebase.com` and `websitebase.com`

**Files to update**: All HTML files

**Find & Replace**:
- Find: `hello@websitebase.com` → Replace with: `your@email.com`
- Find: `websitebase.com` → Replace with: `yourdomain.com`
- Find: `https://websitebase.com` → Replace with: `https://yourdomain.com`

---

## ✅ Already Completed

✅ Mobile navigation (fully functional)  
✅ Accessibility improvements (ARIA labels, skip links, focus states)  
✅ Performance optimizations (lazy loading, defer scripts)  
✅ Responsive design fixes  
✅ Image paths updated to use assets folder  
✅ Error handling in JavaScript  
✅ Structured data for SEO  
✅ Form submission with loading state  
✅ Assets folder created  

---

## 🚀 Ready to Launch Checklist

- [ ] All portfolio images created and saved
- [ ] Logo, favicon, and social images created
- [ ] Google Analytics ID updated
- [ ] Form backend configured and tested
- [ ] Contact email and domain updated
- [ ] Test on mobile devices (iOS + Android)
- [ ] Test on desktop browsers (Chrome, Firefox, Safari, Edge)
- [ ] Run Lighthouse audit (aim for 90+ scores)
- [ ] Deploy to hosting (Netlify, Vercel, GitHub Pages)
- [ ] Configure custom domain
- [ ] Test contact form submission
- [ ] Submit sitemap to Google Search Console

---

## 📞 Need Help?

**Free Image Tools**:
- Canva.com - Create graphics/mockups
- TinyPNG.com - Compress images
- Squoosh.app - Image optimization

**Free Hosting**:
- Netlify.com (recommended)
- Vercel.com
- GitHub Pages

**Free Form Services**:
- FormSpree.io
- Web3Forms.com
- Formsubmit.co
