# Personal Website: documentation

This repository is a static export of a WordPress practice site, hosted on GitHub Pages at
<https://evanexanes.github.io/personal-website/>. It holds generated HTML, CSS and JavaScript only: there is no
PHP, database or `wp-config.php`. See the [README](../README.md) for the overview and licence.

## Stack

| Part | Tool |
|---|---|
| CMS | WordPress |
| Page builder | Elementor |
| Theme | OceanWP |
| Popup and forms | Popup Maker, Contact Form 7 |

## Theme and plugins in the export

- Theme: `oceanwp`
- Plugin folders under `wp-content/plugins/`: `all-in-one-wp-migration`, `contact-form-7`, `elementor`, `ocean-extra`, `popup-maker`, `pro-elements`, `simply-static`

These are third-party WordPress files under their own GPL licences and are not edited by hand.

## Pages

Every page below opens with a documentation header: program name, description, author and a
history table. 1 page.

| File | Page title |
|---|---|
| `index.html` | Evan Exanes |

## Changing the site

1. Edit the page in WordPress.
2. Export the site again with Simply Static and replace the generated files.
3. A re-export overwrites the pages and removes their headers. Put the header back and add a history
   row with the date, a description of 32 characters or fewer, and `EPPE`.

## Images

The pictures under `wp-content/uploads/` are WebP files named after the original, for example `New-Project.jpg.webp`, and every page points at them. This cut the uploaded images from 1.0 MB to 0.5 MB. Files inside `wp-content/plugins/` and the theme are third-party and were left as they were. A re-export from WordPress brings the original PNG and JPEG files back, so convert them again after exporting.

## Change history

| Date | Description | Programmer name |
|---|---|---|
| 09/28/2026 | Initial Implementation | EPPE |
| 11/10/2026 | Added file headers and docs | EPPE |
| 11/10/2026 | Converted images to WebP | EPPE |
| 12/04/2026 | Removed phone and address | EPPE |
| 12/04/2026 | Practice site content clean-up | EPPE |
| 12/04/2026 | Updated Lighthouse numbers | EPPE |
| 12/08/2026 | Author text states the title | EPPE |
