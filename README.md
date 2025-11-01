# Anchor Studios Website

A minimal, professional single-page website for Anchor Studios consulting business.

## Features

- Modern dark theme with bold accent colors
- Clean, minimal design inspired by leading SaaS sites
- Smooth scrolling navigation
- Card-based layouts with hover effects
- Fully responsive design for all devices
- Optimized for GitHub Pages hosting

## Structure

```
anchor/
├── index.html          # Main HTML file
├── styles.css          # Stylesheet with minimal design
├── script.js           # JavaScript for smooth scrolling
├── CNAME              # Custom domain configuration
└── README.md          # This file
```

## Deployment to GitHub Pages

### Step 1: Create a GitHub Repository

1. Go to [GitHub](https://github.com) and create a new repository
2. Name it whatever you like (e.g., `anchor-website`)
3. Keep it public
4. Don't initialize with README (we already have one)

### Step 2: Push Your Code

From the `anchor` directory, run:

```bash
git init
git add .
git commit -m "Initial commit: Anchor Studios website"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
git push -u origin main
```

### Step 3: Enable GitHub Pages

1. Go to your repository on GitHub
2. Click **Settings**
3. Scroll down to **Pages** in the left sidebar
4. Under **Source**, select `main` branch
5. Click **Save**
6. GitHub will provide a URL (initially `your-username.github.io/your-repo-name`)

### Step 4: Configure Custom Domain

1. In your domain registrar (where you bought anchorstudios.ca), add DNS records:
   - **A Records** pointing to GitHub Pages IPs:
     - 185.199.108.153
     - 185.199.109.153
     - 185.199.110.153
     - 185.199.111.153
   - **CNAME Record** (optional, for www subdomain):
     - Host: `www`
     - Points to: `YOUR_USERNAME.github.io`

2. Wait for DNS propagation (can take up to 48 hours, usually much faster)

3. In GitHub repository settings → Pages:
   - The custom domain field should show `anchorstudios.ca`
   - Enable **Enforce HTTPS** once available

### Step 5: Verify

Visit `https://anchorstudios.ca` to see your live website!

## Customization

### Update Content

Edit `index.html` to change:
- Company tagline and descriptions
- Services offered
- Contact email

### Modify Styling

Edit `styles.css` to adjust:
- Colors (check `:root` variables at the top)
- Spacing and layout
- Typography
- Effects and transitions

### Change Domain

Edit `CNAME` file and update with your domain name.

## Local Development

Simply open `index.html` in a web browser to preview locally.

For a local server:
```bash
python3 -m http.server 8000
```
Then visit `http://localhost:8000`

## License

All rights reserved © 2025 Anchor Studios
