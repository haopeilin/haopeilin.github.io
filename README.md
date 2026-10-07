# Peilin Hao — personal website

Static GitHub Pages site for professional experience, contact information, and a resume.

- `index.html`: professional profile with accessible HTML and Person structured data.
- `profile.css`: responsive homepage styles; no external dependencies.
- `peilin-hao-resume.pdf`: published resume, available to preview and download.
- `learning.html`: Learning Library, collecting the existing coding, system design, writing, documentation, news, search, and study progress resources.
- `learning.css`: library styles built on the shared homepage typography and colors.
- `profile.md` and `llms.txt`: readable professional profile and a directory for agents.
- `robots.txt` and `sitemap.xml`: public crawl policy and page discovery.
- `favicon.svg` and `social-preview.png`: browser icon and social sharing image.

Run `python3 -m http.server 8000` and open http://localhost:8000.
Existing learning pages keep their URLs. Former homepage learning bookmarks redirect to the library.

To update the resume, replace `peilin-hao-resume.pdf` and keep the homepage, `profile.md`, and structured data in sync. The PDF remains the original supplied document; the website and Markdown profile include the subsequently clarified pipeline standards and review responsibilities.

Keep `sitemap.xml` current when adding or removing public pages. The crawl policy allows all crawlers, including search and training crawlers; `llms.txt` is a convenience, not a guarantee of indexing or AI recommendations.

Publish through the branch configured in GitHub Settings → Pages (the current local branch is `master`). After publishing, verify the live resume and social image URLs and submit `sitemap.xml` in Google Search Console. Search Console verification requires access to the owner's account.
