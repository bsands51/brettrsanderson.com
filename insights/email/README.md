# Insights email templates

Source files for the Kit article-notification newsletter.

- `kit-template.html`: reusable Kit HTML shell, imported into the Kit template editor. Kit substitutes `{{ message_content }}` and `{{ unsubscribe_url }}`.
- `article-content.html`: source HTML fragment for the future RSS-to-Kit broadcast renderer. Replace the bracketed placeholders with escaped RSS data. The RSS description is the approved newsletter teaser, not the SEO description.
- `../assets/email/ruri-diamond-on-dark.png`: transparent raster logo derived from the site's existing favicon, with the on-dark outline. The existing Ruri hero artwork is reused from `/assets/images/brand/glass-hero.png`.

Only the image assets are included in the production site output by the existing Insights build. This directory contains source, not published web pages. There is no automation, API key, subscriber data or draft article in this directory.

Kit's free-plan attribution must remain enabled; confirm its placement and the physical address in Kit's actual preview before sending. The address in the template is Kit's published newsletter-only address, not the author's personal address. Review headline wrapping, dark masthead fallback, logo, unsubscribe and CTA in actual email clients. Keep every test broadcast unsent until explicitly authorized.

The future renderer should use the RSS title, category, publication date, approved teaser and canonical URL; add the agreed UTM tags only to the email CTA link. Validate the HTTPS host/path, prevent duplicate broadcasts by GUID and keep the sending workflow separate from read-only analytics.
