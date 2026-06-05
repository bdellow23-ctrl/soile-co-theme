# Soile Co. — Shopify Horizon Theme Files
## Installation Guide

---

### Files in this package

```
assets/
  soile-brand.css          ← Brand colours, fonts, global styles

sections/
  soile-hero.liquid        ← Homepage hero with image + overlay
  soile-trust-bar.liquid   ← 4-item icon trust bar (forest green)
  soile-brand-story.liquid ← Split image/text brand story
  soile-collection.liquid  ← Product grid with hover effects
  soile-featured-kit.liquid ← Split feature section with item list
  soile-values.liquid      ← 3-column values/icons section
  soile-reviews.liquid     ← 3-up review cards
  soile-email-signup.liquid← Email capture with Shopify form
  soile-product-main.liquid← Product page hero (gallery + ATC)
  soile-product-tabs.liquid← Product details/certs/shipping tabs

templates/
  index.soile.json         ← Homepage template (all sections pre-wired)
  product.soile.json       ← Product page template
```

---

### Step-by-step installation

#### 1. Add the CSS file

1. Shopify Admin → Online Store → Themes → your Horizon theme → **Edit code**
2. Open `Assets` folder → Click **Add a new asset** → **Create a blank file**
3. Name it `soile-brand.css` → Paste contents of `assets/soile-brand.css`
4. Open `layout/theme.liquid`
5. Find `</head>` and add this line just before it:
   ```liquid
   {{ 'soile-brand.css' | asset_url | stylesheet_tag }}
   ```

---

#### 2. Add section files (repeat for each)

1. In the code editor, open `Sections` folder
2. Click **Add a new section** → choose **liquid**
3. Name it exactly as listed (e.g. `soile-hero`) → paste the file contents
4. Repeat for all 10 section files

---

#### 3. Add the homepage template

1. Open `Templates` folder
2. Click **Add a new template** → choose **index** → choose **JSON**
3. Name it `soile` → paste contents of `templates/index.soile.json`
4. In Shopify Admin → Online Store → Themes → **Customize**
5. At the top, click the page selector → Homepage → choose **index.soile**

---

#### 4. Add the product page template

1. Open `Templates` folder
2. Click **Add a new template** → choose **product** → choose **JSON**
3. Name it `soile` → paste contents of `templates/product.soile.json`
4. Go to each product: Admin → Products → select product → scroll to **Theme template** → choose **soile**

---

#### 5. Connect your collection

1. In the theme editor (Customize), click on the **Collection grid** section
2. In the sidebar, set **Collection** to your main product collection
3. Repeat for the **Upsell** section on the product page template

---

#### 6. Add your images

Upload to each section via the theme editor:
- **Hero**: A lifestyle flat-lay or kitchen scene (min 1800px wide, 3:2 ratio)
- **Brand story**: Portrait-orientation lifestyle image (min 900px wide, 4:5 ratio)
- **Featured kit**: Square product shot of the kitchen kit (min 900×900px)

**Image style guide for Soile:**
- Natural light, warm tones
- Props: linen, kraft paper, wooden surfaces, plants
- No harsh shadows, no white studio backgrounds
- Colour palette: cream, forest green, clay, natural textures

---

#### 7. Add product metafields (optional but recommended)

For the `tagline` shown under product titles, add a metafield:
- Admin → Settings → Custom data → Products
- Add field: namespace `soile`, key `tagline`, type `single_line_text`
- Fill in on each product: e.g. "Everything you need to go plastic-free in the kitchen."

---

### Brand settings to configure in theme editor

Go to **Customize** → **Theme settings**:

| Setting | Value |
|---|---|
| Primary colour | `#2C3B2D` (Forest) |
| Secondary colour | `#A0876A` (Clay) |
| Background | `#FDFAF6` (Warm white) |
| Body font | DM Sans |
| Heading font | Playfair Display |
| Button style | Square (radius 2px) |
| Button colour | `#2C3B2D` |

---

### Troubleshooting

**Fonts not loading:** The CSS imports Google Fonts. If your store has a strict Content Security Policy, add `fonts.googleapis.com` and `fonts.gstatic.com` to your allowlist, or download and host the fonts as assets.

**Sections not appearing in editor:** Make sure the file names in `/sections/` match exactly: `soile-hero.liquid`, `soile-trust-bar.liquid`, etc. Horizon is case-sensitive.

**Product template not showing:** Make sure you assigned the `soile` template to the product in Admin → Products → [product] → Theme template.

**Collection grid empty:** Connect a collection in the section settings. If you haven't created your collection yet, create it first in Admin → Products → Collections.

---

### Recommended Shopify apps to install alongside

| App | Purpose | Cost |
|---|---|---|
| Judge.me | Reviews + UGC | Free / $15/mo |
| Klaviyo | Email flows | Free to $20/mo |
| DSers | CJ Dropshipping sync | Free / $20/mo |
| ReConvert | Post-purchase upsell | From $7.99/mo |
| Loox | Photo reviews | From $9.99/mo |

---

*Soile Co. theme files — built for Shopify Horizon 2025/2026*
