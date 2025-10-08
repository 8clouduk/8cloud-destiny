# 8cloud Destiny Analysis — GitHub Pages Deployment

This repository hosts the **Zi Wei Dou Shu Initial Reading for Jade Clarke (Evening Birth)**.

## 🪶 Instructions to Publish on GitHub Pages

1. **Create a new GitHub repository** named `8cloud-destiny` (or any name you prefer).
2. Upload these files (`index.html`, `README.md`, `CNAME`) to the root of your repository.
3. Go to `Settings → Pages → Build and Deployment`:
   - Source: `Deploy from a branch`
   - Branch: `main` / folder `/ (root)`
4. Save and refresh — the site will be live at:
   **https://www.destiny.8cloud.uk** (after DNS is configured)

## 🌐 Custom Domain Setup (www.destiny.8cloud.uk)

Add the following **DNS records** at your domain registrar (8cloud.uk):

| Type | Name | Value | TTL |
|------|------|--------|-----|
| CNAME | www | `<your-github-username>.github.io.` | Default |
| A | @ | 185.199.108.153 / 185.199.109.153 / 185.199.110.153 / 185.199.111.153 | Default |

> It may take several hours for DNS propagation to complete.

## ✅ Done!
Once complete, your site will automatically appear at:
**https://www.destiny.8cloud.uk**

---
Prepared by **8cloud** • 2025
