# FashionStylist AI — 360° Realistic Bitmoji & ML Compatibility Studio

**Capstone Project — Web Technology and Internet Programming**  
**Name:** V. Viveka Vardhini | **PRN:** 250200497 | **Section:** Section-7

---

## Overview
**FashionStylist AI** is a self-contained web application designed in a light pink, purple, lavender, and light blue cold glassmorphism UI. It lets users select their skin tone and undertone first, style a realistic 360° rotatable Bitmoji avatar top-to-bottom using 60+ outfits and accessories inspired by **Myntra** and **AJIO**, apply sheer canvas-blended makeup shades from **Nykaa** and **Purplle**, save favorites to a **Wardrobe/Wishlist**, and inspect live outfit compatibility scores from an in-browser machine learning engine.

## Quick Start
1. Extract `fashionstylist_ai_capstone.zip`.
2. Double-click `index.html` to open it in any modern browser (Chrome, Edge, Safari, or Firefox).
   - All 36 multi-angle Bitmoji 360° studio images are embedded directly inside `index.html` (no local server or build step required).
   - Internet connection loads Tailwind CSS, Chart.js, and Lucide Icons from public CDNs for styling and live ML charts.

## Key Features
- **360° Outfit-Consistent Bitmoji Turntable**: Dedicated Front (`0°`), Left (`90°`), Back (`180°`), and Right (`270°`) studio views for every outfit—supporting drag-to-rotate, angle slider, preset buttons, **Auto-Spin**, **Studio Lighting** presets (`Frost`, `Daylight`, `Evening`), **Full Body / Face Zoom**, and **Undo/Redo**.
- **Two Bitmoji Personas & 15-Tone Personal Appearance DNA**: Switch between **Bitmoji 1 (Side-Ponytail)** and **Bitmoji 2 (Hazel Waves)** and select from a 15-tile square skin tone grid with Cool/Neutral/Warm undertone matching and Nykaa/Purplle foundation shade recommendations.
- **60+ Myntra & AJIO Outfits & Separates**: Browse Complete Outfits (22), Tops (10), Bottoms (10), Footwear (6), Handbags (6), and Eyewear/Jewelry (6) with store filters (`Myntra`, `AJIO`, `Wishlisted`) and live ML Match / Price sorting.
- **Nykaa & Purplle Virtual Makeup**: Square Blush and Eyeshadow swatch grids plus a circular Lipstick swatch grid featuring shades from Maybelline New York, SUGAR Cosmetics, Kay Beauty, Swiss Beauty, Lakmé, NYX, and FACES CANADA, blended softly on the Bitmoji face with automatic Face Zoom.
- **In-Browser ML Compatibility Engine (v3.5)**:
  - **12-D Cosine Similarity** against blended Occasion + Season target vectors.
  - **Skin Undertone Personal Color Scoring** evaluating garment and lip coolness against Cool, Neutral, or Warm undertones.
  - **Hypergraph Pairwise Compatibility Matrix** across apparel, footwear, bags, jewelry, and makeup nodes.
  - **HSL Color Wheel Harmony Classifier** (`Monochromatic`, `Analogous`, `Complementary`, `Neutral-Anchored`).
  - Live **Chart.js 7-Axis Radar** and **Weighted Contribution Bar** diagnostics in the **ML Model** tab.

## Online References & Benchmarks
- **Myntra AI Ecosystem (Maya, MyFashionGPT, My Stylist)**: [ELLE India](https://elle.in/trending/myntra-wants-ai-to-be-your-stylist-12256041) · [Myntra Blog](https://blog.myntra.com/get-the-perfect-look-with-my-stylist-the-newly-launched-ai-powered-styling-assistant-by-myntra-right-ahead-of-eors-18/)
- **AJIO Apparel Brands (DNMX, Azorte, Outryt)**: [AJIO DNMX](https://www.ajio.com/b/dnmx) · [Azorte on AJIO](https://azorte.ajio.com/)
- **Nykaa Virtual Try-On**: [Nykaa Virtual Try-Ons](https://www.nykaa.com/virtual-try-ons/c/69728) · [Maybelline Virtual Try-On](https://www.maybelline.co.in/virtual-try-on)
- **Purplle Virtual Try-On**: [Purplle Try-On](https://www.purplle.com/promo/try-on1)
- **Polyvore Outfits Dataset & GNN Compatibility**: [arXiv GNN Paper (2024)](https://arxiv.org/html/2404.18040v1) · [Polyvore Dataset GitHub](https://github.com/xthan/polyvore-dataset)
- **AI Styling & Virtual Try-On Industry Benchmarks**: [Vue.ai AI Outfits](https://www.vue.ai/blog/vuestyle-fashion-automation-ai-styling/) · [Stitch Fix Vision](https://www.stitchfix.com/women/blog/inside-stitchfix/introducing-vision-stitch-fixs-new-style-visualization-tool/) · [Style DNA](https://styledna.ai/) · [FASHN AI](https://fashn.ai/) · [StyTrix 2026 Report](https://www.stytrix.com/blog/ai-virtual-try-on-reshaping-fashion-ecommerce-2026) · [The Rundown AI (2026)](https://www.therundown.ai/best-ai-tools/best-ai-virtual-try-on-tools)
