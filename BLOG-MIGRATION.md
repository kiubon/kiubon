# Kiubon Kokko — GitHub blog migration

Prepared 2026-12-07.

- `_posts/` — 301 Markdown posts: 248 from caiussalt.wordpress.com (2020-04-29 to 2022-01-19, rebranded to Kiubon Kokko), 48 published Gmail/WordPress post-by-email posts (2023-01-06 to 2025-12-09), and 5 draft posts with titles prefixed `DRAFT:` (4 Gmail drafts plus “Grow up blog”). Draft posts are in `_posts/` so they appear on the blog page, clearly labeled.
- `_drafts/` — 5 held-back files not shown on the blog page: 4 test messages and a draft Contact page. No About page was made.
- `blog.html` — one blog page listing all posts newest first, revealing more as you scroll.
- `_layouts/post.html`, `_layouts/page.html`, `_config.yml` — minimal Jekyll integration matching the existing kiubon/kiubon site style.

The old WordPress Home/Blog pages were dynamic listing pages, so they were not migrated as posts; `blog.html` replaces that listing. No post on the old site had a featured image or attachment; 3 posts keep their YouTube embeds. The “young men” image asset was omitted at Kiubon's direction.
