# Ultimate Responsive Image Slider (WordPress Plugin)

<p align="center">
  <strong>Fast, Modern Drag &amp; Drop Responsive Image Slider, Thumbnail Carousel &amp; Photo Gallery Builder for WordPress.</strong>
</p>

<p align="center">
  <a href="https://wordpress.org/plugins/ultimate-responsive-image-slider/"><img src="https://img.shields.io/badge/WordPress.org-Plugin-0073aa?logo=wordpress&logoColor=white" alt="WordPress Plugin" /></a>
  <a href="https://github.com/FARAZFRANK/ultimate-responsive-image-slider/releases/tag/v4.0.3"><img src="https://img.shields.io/badge/Release-v4.0.3-blue.svg?logo=github" alt="Latest Release" /></a>
  <a href="https://wordpress.org/"><img src="https://img.shields.io/badge/WordPress-5.6%20to%207.1-21759b.svg?logo=wordpress" alt="WordPress Compatibility" /></a>
  <a href="https://www.php.net/"><img src="https://img.shields.io/badge/PHP-7.4%2B-777bb4.svg?logo=php&logoColor=white" alt="PHP Compatibility" /></a>
  <a href="https://www.gnu.org/licenses/gpl-2.0.html"><img src="https://img.shields.io/badge/License-GPL%20v2%2B-green.svg" alt="License" /></a>
  <a href="https://github.com/FARAZFRANK/ultimate-responsive-image-slider/pulls"><img src="https://img.shields.io/badge/PRs-Welcome-brightgreen.svg" alt="PRs Welcome" /></a>
</p>

<p align="center">
  <a href="#-overview">Overview</a> •
  <a href="#-key-features">Key Features</a> •
  <a href="#-screenshots--previews">Screenshots</a> •
  <a href="#-quick-start">Quick Start</a> •
  <a href="#-free-vs-pro-comparison">Free vs Pro</a> •
  <a href="#-file-structure">File Structure</a> •
  <a href="#-changelog">Changelog</a> •
  <a href="#-contributing">Contributing</a>
</p>

---

## 🌟 Overview

**Ultimate Responsive Image Slider (URIS)** is a lightweight, fast, and modern drag-and-drop image slider and thumbnail carousel plugin for WordPress.

Whether you need a **full-width hero banner**, an **e-commerce product showcase**, a **photography portfolio**, a **real estate listing gallery**, or an **automotive showcase**, URIS delivers smooth, retina-ready, and touch-friendly sliders in minutes — without writing code.

- **1.5+ Million Downloads**
- **100,000+ Active WordPress Sites**
- **4.5-Star Community Rating**

---

## 🚀 Key Features

### 🎨 Visual Drag & Drop Slide Builder
* **Instant Slide Management:** Upload photos in bulk from the WordPress Media Library, reorder slides via drag-and-drop, sort ascending/descending, or bulk delete in one click.
* **1-Click Slider Cloning (Duplicate):** Duplicate any slider (along with all slides and settings) into Draft status directly from the **All Image Sliders** Actions column or row actions.
* **Live Preview Modal:** Test slider animations, captions, arrows, and thumbnails in real time inside the editor before publishing.
* **Built-In Searchable Documentation:** Quick-start guides, embed references, and troubleshooting right inside the WordPress admin.

### 📐 Responsive Sizing & Layout Engine
* **3 Sizing Modes:** **Boxed (Custom)**, **Full Width**, and **Full Screen Window** (`100vw × 100vh`).
* **3 Height Modes + Variable Widths:** **Responsive Aspect Ratio**, **Auto Height Dynamic**, **Fixed Height**, and **Variable Slide Widths** (`autoSlideSize`).
* **1-Click Canvas Quick Presets:** Apply `1920×1080` (16:9), `1280×720` (16:9), `1024×768` (4:3), `1920×600` (Ultrawide), or `800×800` (Square) with a live aspect ratio badge.
* **Image Scale Modes:** Choose `cover`, `contain`, `exact`, or `none` with optional scale-up control.

### 🔤 Typography, Captions & Styling
* **Unified Slide Caption Card:** Display per-slide titles, descriptions, and Read More links in a compact, responsive overlay card (`max-width: min(640px, 85%)`, `height: fit-content`).
* **9-Point Alignment:** Position captions at `Top`, `Middle`, or `Bottom` × `Left`, `Center`, or `Right`.
* **Full Color & Font Controls:** Customize font families, font sizes, text colors, background colors, and background opacity.

### 🎬 Navigation, Fullscreen & Video
* **Bottom Thumbnail Carousel (Layout 3):** Customizable thumbnail dimensions and active border highlight color.
* **Navigation Controls:** Toggle `Chevron` or `Caret` sliding arrows (`Circle`, `Curved`, or `Sharp` radius), pagination bullet dots, and fullscreen toggle button.
* **Vimeo Video Integration:** Add Vimeo URLs with automatic oEmbed thumbnail import and inline playback.
* **WCAG 2.1 Accessibility:** Keyboard arrow navigation (`ArrowLeft` / `ArrowRight`), `Enter`/`Space` control activation, and screen-reader announcements.

### 🧩 Embedding & Migration
* **Native Gutenberg Block:** `urisp/slider-select` block with live server-side preview.
* **Elementor Widget & Shortcodes:** Dedicated Elementor widget plus `[URIS id="1"]` / `[URISP id="1"]` shortcodes and PHP `do_shortcode()`.
* **Selective & Bulk JSON Import/Export:** Back up and migrate sliders cleanly between WordPress sites.

---

## 📸 Screenshots & Previews

| 1. 16:9 Classic Fashion Showcase | 2. Full-Width E-Commerce Product Slider |
| :---: | :---: |
| ![16:9 Classic Fashion Showcase](screenshots/screenshot-1.jpg)<br>*Boxed slider with bottom-center caption card, circular chevron arrows, blue-bordered thumbnails & bullets.* | ![Full-Width E-Commerce Product Slider](screenshots/screenshot-2.jpg)<br>*Edge-to-edge full-width showcase with centered caption overlay, caret arrows & borderless thumbnails.* |

| 3. Wide Architectural Skyline Slider | 4. Title-Only Overlay & Fullscreen Slider |
| :---: | :---: |
| ![Wide Architectural Skyline Slider](screenshots/screenshot-3.jpg)<br>*Panoramic cityscape with bottom-left dark caption card, sharp square arrows & active-bordered thumbnails.* | ![Title-Only Overlay & Fullscreen Slider](screenshots/screenshot-4.jpg)<br>*Compact title-only badge overlay, top-right fullscreen toggle, circular arrows & bottom thumbnails.* |

| 5. Top-Left Caption & Fullscreen Slider | 6. Compact Portrait & Fullscreen Slider |
| :---: | :---: |
| ![Top-Left Caption & Fullscreen Slider](screenshots/screenshot-5.jpg)<br>*Top-left teal caption card, top-right fullscreen button & teal-bordered bottom thumbnails.* | ![Compact Portrait & Fullscreen Slider](screenshots/screenshot-6.jpg)<br>*Portrait showcase with bottom-center dark caption card, circular arrows & bold black-bordered thumbnails.* |

| 7. All Image Sliders Admin Dashboard | 8. Slide Content Source & Drag-and-Drop Manager |
| :---: | :---: |
| ![All Image Sliders Admin Dashboard](screenshots/screenshot-7.jpg)<br>*Admin list table with live previews, one-click shortcode copy, layout badges, slide counts & Duplicate action.* | ![Slide Content Source & Drag-and-Drop Manager](screenshots/screenshot-8.jpg)<br>*Bulk image uploader, ascending/descending sort controls, slide cards & Live Preview trigger.* |

| 9. General & Layout Configuration Panel | 10. Live Slider Preview Modal |
| :---: | :---: |
| ![General & Layout Configuration Panel](screenshots/screenshot-9.jpg)<br>*Visual Layout 3 Thumbnails selector, Skin Preset cards & Auto Play Slide Show controls.* | ![Live Slider Preview Modal](screenshots/screenshot-10.jpg)<br>*Real-time interactive preview modal inside the editor with top-right caption card & thumbnail strip.* |

| 11. Built-in Plugin Documentation Center | 12. Automotive Showcase with Minimal Title Badge |
| :---: | :---: |
| ![Built-in Plugin Documentation Center](screenshots/screenshot-11.jpg)<br>*Searchable in-plugin Documentation (v4.0.1) with Quick Start Guide & builder embed instructions.* | ![Automotive Showcase with Minimal Title Badge](screenshots/screenshot-12.jpg)<br>*Clean automotive gallery with minimal bottom-center title badge, bottom thumbnails & bullets.* |

| 13. Classic Muscle Cars Fullscreen Slider |
| :---: |
| ![Classic Muscle Cars Fullscreen Slider](screenshots/screenshot-13.jpg)<br>*Automotive highway showcase with bottom-center dark title badge, circular chevron arrows, fullscreen toggle & wide-format thumbnails.* |

---

## ⚡ Quick Start

### Requirements
* WordPress **5.6** or higher (tested up to **WordPress 7.1**)
* PHP **7.4** or higher
* MySQL **5.6+** or MariaDB **10.1+**

### Installation via WordPress Admin Dashboard
1. Log in to your WordPress Admin panel (`wp-admin`).
2. Navigate to **Plugins** > **Add New**.
3. Search for `Ultimate Responsive Image Slider`.
4. Click **Install Now** and then **Activate**.
5. Navigate to **UR Image Slider** > **Add New Image Slider** to create your first slider.

### Manual Installation via Git
```bash
# Navigate to WordPress plugins folder
cd wp-content/plugins/

# Clone this repository
git clone https://github.com/FARAZFRANK/ultimate-responsive-image-slider.git ultimate-responsive-image-slider

# Activate the plugin in WordPress
wp plugin activate ultimate-responsive-image-slider
```

---

## 📖 Usage Guide

### Embedding with Shortcode
Place the shortcode anywhere on your pages, posts, or widgets:
```html
[URIS id="123"]
```
*(Aliases `[URISP id="123"]` and `[ultimate-responsive-image-slider id="123"]` are also supported.)*

### Embedding with Gutenberg Block
1. In the Block Editor, press `/` and search for `Ultimate Responsive Image Slider` (block `urisp/slider-select`).
2. Select your slider from the inspector dropdown on the right.

### Embedding with PHP in Theme Templates
```php
<?php echo do_shortcode( '[URIS id="123"]' ); ?>
```

---

## 🎨 Supported Themes

Ultimate Responsive Image Slider is rigorously tested and seamlessly compatible with popular WordPress themes, delivering clean styling and responsive layouts out of the box across Gutenberg, Elementor, and WooCommerce pages:

* [Blog Over](https://wordpress.org/themes/blog-over/) – by A WP Life
* [Business Formula](https://wordpress.org/themes/business-formula/) – by A WP Life
* [Avantex](https://wordpress.org/themes/avantex/) – by WP Frank
* [Blog Over News](https://wordpress.org/themes/blog-over-news/) – by A WP Life
* [Neom Blog](https://wordpress.org/themes/neom-blog/) – by A WP Life
* [Paws and Care](https://wordpress.org/themes/paws-and-care/) – by WP Frank
* [Medical Health](https://wordpress.org/themes/medical-health/) – by WP Frank
* [BusinessExpo](https://wordpress.org/themes/businessexpo/) – by WP Frank
* [Formula](https://wordpress.org/themes/formula/) – by A WP Life
* [AwpBusinessPress](https://wordpress.org/themes/awpbusinesspress/) – by A WP Life
* [MediHealth](https://wordpress.org/themes/medihealth/) – by A WP Life
* [Marin](https://wordpress.org/themes/marin/) – by WP Frank
* [Leather House](https://wordpress.org/themes/leather-house/) – by WP Frank
* [Astra](https://wordpress.org/themes/astra/) – by Brainstorm Force
* [Hello Elementor](https://wordpress.org/themes/hello-elementor/) – by Elementor
* [OceanWP](https://wordpress.org/themes/oceanwp/) – by oceanwp
* [GeneratePress](https://wordpress.org/themes/generatepress/) – by Tom
* [Kadence](https://wordpress.org/themes/kadence/) – by Kadence WP
* [Neve](https://wordpress.org/themes/neve/) – by Themeisle
* [Blocksy](https://wordpress.org/themes/blocksy/) – by creativethemeshq
* [PopularFX](https://wordpress.org/themes/popularfx/) – by Pagelayer
* [Storefront](https://wordpress.org/themes/storefront/) – by Automattic
* [Hestia](https://wordpress.org/themes/hestia/) – by Themeisle
* [Go](https://wordpress.org/themes/go/) – by GoDaddy
* [Colibri WP](https://wordpress.org/themes/colibri-wp/) – by Extend Themes
* [Zakra](https://wordpress.org/themes/zakra/) – by ThemeGrill
* [OnePress](https://wordpress.org/themes/onepress/) – by FameThemes
* [Sydney](https://wordpress.org/themes/sydney/) – by aThemes

---

## ⚖️ Free vs Pro Comparison

| Feature | Free Edition | Pro Edition |
|:---|:---:|:---:|
| **Unlimited Sliders & Slides** | ✅ Full Access | ✅ Full Access |
| **1-Click Slider Duplication (Clone)** | ✅ Included | ✅ Included |
| **Live Preview Modal in Editor** | ✅ Included | ✅ Included |
| **Responsive Sizing & Height Modes** | ✅ Boxed, Full Width, Full Window | ✅ Boxed, Full Width, Full Window |
| **Gutenberg Block & Elementor Widget** | ✅ Included | ✅ Included |
| **Selective & Bulk JSON Import/Export** | ✅ Included | ✅ Included |
| **Slider Layouts** | ✅ Layout 3 (Thumbnails) | ✅ 5 Layouts (Standard, Grid, Thumbs, Filmstrip, Carousel) |
| **Visual Skin Presets** | ✅ Default | ✅ 5 Skins (Default, Glassmorphism, Minimalist, Vibrant, Neumorphic) |
| **Thumbnail Position** | ✅ Bottom (Default) | ✅ Top, Bottom, Left, Right |
| **Thumbnail Active Style** | ✅ Border / None | ✅ Border, Pointer, Glow, Zoom |
| **Video Slide Support** | ✅ Vimeo | ✅ Vimeo, YouTube, Dailymotion, MP4/WebM |
| **Lightbox Gallery Preview** | ❌ Pro Only | ✅ Included |
| **Dynamic Posts & WooCommerce Source** | ❌ Pro Only | ✅ Included |
| **Ken Burns Motion & CTA Buttons** | ❌ Pro Only | ✅ Included |
| **Watermark Protection** | ❌ Pro Only | ✅ Text & Image Watermarks |
| **Slider Analytics Dashboard** | ❌ Pro Only | ✅ Included |

---

## 📂 File Structure

```text
ultimate-responsive-image-slider/
├── admin/                               # Admin configuration & Pro upgrade views
│   ├── settings.php                     # Tabbed slider configuration panel
│   └── upgrade-to-pro.php               # Free vs Pro feature comparison page
├── assets/                              # Bundled CSS, JS, Fonts & Images
│   ├── css/                             # SliderPro, frontend, modern & admin styles
│   ├── fonts/                           # Bundled OpenSans font assets
│   ├── img/                             # Layout preview icons & loader graphics
│   └── js/                              # SliderPro, AJAX clone/preview, modal & block JS
├── includes/                            # Core engine, blocks & migration helpers
│   ├── class-urisp-fonts.php            # Font catalog & typography helpers
│   ├── class-urisp-watermark.php        # Watermark structure helper
│   ├── defaults.php                     # Unified settings schema & legacy key map
│   ├── docs.php                         # Built-in searchable documentation page
│   ├── dynamic-source.php               # Dynamic source helpers
│   ├── elementor-widget.php             # Elementor widget integration
│   ├── global-settings.php              # Global settings & JSON Import/Export
│   ├── gutenberg-block.php              # Native urisp/slider-select Gutenberg block
│   ├── migration.php                    # Legacy v3.5.x to v4.x settings migration
│   └── slide-loader.php                 # Slide & Vimeo oEmbed data loader
├── languages/                           # 15+ .po/.mo translations & master .pot
├── layouts/                             # Frontend slider layout templates
│   └── layout-3.php                     # Responsive Thumbnail Carousel renderer
├── screenshots/                         # 13 official plugin screenshots
├── init.php                             # CPT registration, admin table, clone & AJAX
├── README.md                            # GitHub documentation
├── readme.txt                           # WordPress.org plugin directory readme
├── shortcode.php                        # [URIS] / [URISP] shortcode handler
└── ultimate-responsive-image-slider.php # Main plugin bootstrap & version tracker
```

---

## 🔒 Security & Privacy

Ultimate Responsive Image Slider follows WordPress security best practices:
- **Direct Access Prevention:** Every PHP file includes `if ( ! defined( 'ABSPATH' ) ) exit;` guards.
- **CSRF & Nonce Verification:** All admin AJAX actions (clone, preview, save settings, upload, video fetch) verify `wp_create_nonce` / `check_ajax_referer`.
- **Strict Capability Checks:** Administrative actions enforce `urisp_current_user_can( 'manage_urisp_sliders' )`.
- **Sanitization & Escaping:** Inputs are sanitized via `sanitize_text_field`, `absint`, `esc_url_raw`, and outputs are escaped with `esc_html`, `esc_attr`, `esc_url`, and `wp_kses_post`.

---

## 📋 Changelog

Refer to [readme.txt](readme.txt) for the complete version history.

### Version 4.0.3 (03 Dec 2026)
* **Fix (Block Theme Compatibility):** Resolved `Uncaught SyntaxError: Invalid or unexpected token` (`&#038;&#038;`) on WordPress Block Themes (e.g., Twenty Twenty-Five) by registering frontend assets in `uris_shortcode()` and outputting slider initialization via `wp_add_inline_script()` in the footer, bypassing `wptexturize()` and `wpautop()`.
* **WordPress Plugin Check (PCP) Compliance:** Aligned `Requires at least: 5.6` and `Requires PHP: 7.4` in `readme.txt` and `README.md` with `ultimate-responsive-image-slider.php`, and resolved constant prefix warnings on legacy compatibility aliases (`RIS_PLUGIN_URL`, `RIS_PLUGIN_DIR_PATH`).

### Version 4.0.2 (03 Dec 2026)
* **Feature:** Added **Tablet (`≤ 1000px`)** and **Mobile & Sidebar (`≤ 500px`) Caption Box** visibility toggles and custom Title/Description font size controls in **Typography & Buttons**.
* **Fix:** Resolved caption box overflow and clipping inside narrow sidebar and footer widgets via dynamic container-width `.sp-small-size` / `.sp-medium-size` class syncing, `max-height` scroll containment, and safe edge offsets.
* **Fix:** Fixed duplicate slider DOM ID collisions (`$GLOBALS['urisp_l3_instance_counts']`) when the same slider is embedded in both page content and sidebar/footer widgets.
* **i18n & Hindi Translation:** Regenerated clean `ultimate-responsive-image-slider.pot` (`919` strings), removed legacy `.po`/`.mo` files with empty `""` entries that caused blank labels on non-English WordPress 6.5+/7.x sites, wrapped video type dropdown options in `esc_html_e()`, and added complete **Hindi (`hi_IN`)** translation.

### Version 4.0.1 (02 Dec 2026)
* **Feature:** Added 1-click **Duplicate** (Clone Slider) functionality in the All Image Sliders **Actions** column and row actions, cloning slides, settings, and custom meta into Draft status with confirmation modal and admin notice.
* **Fix:** Resolved `.urisp-slide-caption-card` stretching to 100% slider height on middle/center text alignments (`centerLeft`, `centerCenter`, `centerRight`) via `height: fit-content !important`.
* **Fix:** Refined caption card maximum width (`max-width: min(640px, 85%) !important`) for clean, compact overlays on wide and full-width sliders.
* **Improvement:** Marked `Thumbnail Position` as a Pro feature (`PRO` badge + disabled control in settings) and enforced `bottom` as the default thumbnail position in Free.
* **Documentation & Screenshots:** Added 13 official plugin screenshots and modernized `readme.txt` and `README.md`.

### Version 4.0.0 (13 Nov 2026)
* **Slider Dimensions & Responsive Engine:** Added Boxed, Full Width, and Full Screen Window sizing modes, Responsive Aspect Ratio / Auto Height / Fixed Height modes, Variable Slide Widths, and 1-click Canvas Quick Presets.
* **Unlocked JSON Import & Export:** Restored selective and bulk JSON migration tools in Global Settings.
* **Fixes & UI/UX:** Eliminated Full Width thumbnail gap, fixed caption font scaling, resolved Slide Animation override, added sticky settings tabs, and modernized admin dialogs.

### Version 3.5.20 (28 Oct 2026)
* Added DB version tracking, fixed title/description overlap, refined bullet pagination, and resolved theme container conflicts.

---

## 🤝 Contributing

Contributions, feature requests, and bug reports are welcome!
To contribute:
1. **Fork** this repository.
2. Create a descriptive feature branch (`git checkout -b feature/amazing-feature`).
3. Commit your changes (`git commit -m 'Add amazing feature'`).
4. Push to the branch (`git push origin feature/amazing-feature`).
5. Open a **Pull Request**.

Please follow the [WordPress PHP Coding Standards (WPCS)](https://developer.wordpress.org/coding-standards/wordpress-coding-standards/php/) for all code submissions.

---

## 📞 Support & Community

* **WordPress Support Forum:** [wordpress.org/support/plugin/ultimate-responsive-image-slider](https://wordpress.org/support/plugin/ultimate-responsive-image-slider/)
* **Live Demos & Pro:** [wpfrank.com/demo/ultimate-responsive-image-slider-pro](https://wpfrank.com/demo/ultimate-responsive-image-slider-pro/)
* **Official Website:** [wpfrank.com](https://wpfrank.com/)
* **GitHub Issues:** [github.com/FARAZFRANK/ultimate-responsive-image-slider/issues](https://github.com/FARAZFRANK/ultimate-responsive-image-slider/issues)

---

## 📜 License

Ultimate Responsive Image Slider is open-source software licensed under the [GNU General Public License v2.0 or later](https://www.gnu.org/licenses/gpl-2.0.html).
