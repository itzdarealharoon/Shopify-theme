
# Aroma Dark Pack (Drop-in for Shopify)
Gives your store a dark, modern, luxurious look using your bottle photo as the hero.

## Files
- `assets/dark.css` – the dark theme styles
- `assets/aroma-hero.jpg` – your hero background (from your uploaded image)
- `sections/hero-dark.liquid` – the hero section you can add on the home page
- `layout/theme.liquid.example` – an example file showing the required includes
- `theme_liquid_patch.txt` – copy/paste snippet for your existing theme.liquid

## Install (GitHub → Shopify)
1. Add these files to your theme repo keeping the same paths.
2. Edit `layout/theme.liquid`:
   - Insert the **Google Fonts + dark.css** link tags right before `{{ content_for_header }}`.
   - Add `class="theme-dark"` to your `<body>` tag.
3. In **Customize** → Home page, **Add section → Hero — Dark (Aroma Flow)**.
4. If needed, upload a new hero image as the section's background. The pack already includes `assets/aroma-hero.jpg` using your uploaded image.

Optional: update `templates/index.json` to put the hero first:
```json
{
  "sections": {
    "hero": { "type": "hero-dark", "settings": {} }
  },
  "order": ["hero"]
}
```
